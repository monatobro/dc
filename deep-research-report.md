# 块存储快照批量创盘场景下的分布式只读 Cache 调研与初步方案

## 执行摘要

我的核心判断是：这个问题不应被建模成通用分布式键值缓存，而应被建模成**面向不可变快照块的分布式只读共享缓存**。Ceph RBD、AWS EBS、Alluxio、CacheLib/Navy 与 TinyLFU/W‑TinyLFU 代表的业界实践共同说明：对这类场景，真正有效的抓手是**只读共享、请求合并、层级缓存、热点复制与扫描抗扰**。citeturn8view0turn9view0turn9view2turn11view5turn9view4turn9view5turn9view6turn14view1

在我的场景里，最昂贵的不是“第一次读一个块”本身，而是**同一个 `(snapshot_id, block_index)` 被多个 SnapshotServer 重复从对象存储拉取**。如果把同一快照的数据看作集群内共享的只读块集合，那么对象存储回源次数就有机会从“多机重复拉取”收缩到“集群内尽量只回源一次，再通过对等节点复用”。这与 Ceph 的共享只读父镜像缓存目标、Alluxio 的本地命中/远程命中/底层存储 miss 三段式读路径，以及 AWS EBS 对“快照创卷首读惩罚”的官方描述高度一致。citeturn8view0turn2search4turn9view0turn9view2

因此，我建议的初版方案是：**L1 本地快照块缓存 + L2 基于最高随机权重哈希的 owner 缓存 + 集群级重复请求合并 + 前后台分级调度**。其中，L2 不是一个抽象的“大而全 cache 集群”，而是由现有 SnapshotServer 直接承担 peer cache 角色；这既贴近 Ceph 的“本地只读父缓存”思路，也吸收了 Alluxio 的远程命中与复制策略，并使用 HRW/Rendezvous Hashing 与 `singleflight` 这两类成熟原语来降低实现复杂度。citeturn8view0turn2search4turn9view7turn9view8

从工程落地顺序看，如果我只能优先做一件事，我会先做**owner 映射 + singleflight 去重 + demand miss 高优先级调度**；如果还能再做一件事，我会补上**TinyLFU 类准入**来抵御后台顺序加载造成的缓存污染。TinyLFU 的原始论文与 Caffeine 的公开工程说明都表明，频率型准入对于偏斜流量、突发热点和扫描干扰更稳健。citeturn9view6turn14view1turn14view3

## 背景与问题陈述

我面对的业务场景是：块存储从快照批量创盘时，前台很快返回“创盘成功”，而实际块数据仍在后台从对象存储逐步加载；如果用户读请求命中尚未落到本地的块，系统就需要在读路径上同步、优先地把该块从对象存储拉回并尽快响应。这个流程与 AWS EBS 官方文档描述的“从 snapshot 创建卷后，数据块仍需从 Amazon S3 下载到新卷，初始化期间会出现更高延迟与更低性能”非常相似；AWS 之所以单独提供 Fast Snapshot Restore，恰恰是在承认这类“首读惩罚”是结构性问题。citeturn9view0turn9view2turn9view3

真正让我的场景变得“值得做分布式只读 cache”的，不是单一卷的懒加载，而是**大量创盘都来自同一份快照**。在这种情况下，前端调度可能把这些创盘请求打散到不同的 SnapshotServer，但从数据语义上看，这些服务器最终都在读取同一份不可变快照的块集合。Ceph RBD 的 layering 设计也明确采用了类似语义：clone 只能从只读 snapshot 创建；当子镜像里对象不存在时，读取会回退到 parent snapshot；执行写入前则需要进行 copy‑up，并通过原子创建来避免并发竞态。这个业界模型与我当前的“只读父数据 + 子卷本地化落盘 + 用户写优先”的问题描述是同构的。citeturn8view1

因此，我认为这个问题最重要的抽象不是“某台机器 miss 了一个块”，而是：**同一份只读快照的热点块，是否可以在多个 SnapshotServer 之间共享，而不必让每台机器都单独回源对象存储**。Ceph 已经证明“共享只读父镜像缓存（shared read-only parent image cache）”这一方向是成立的，只不过它主要停留在本机范围；Alluxio 则进一步证明了“本地命中优先、远程命中次之、底层存储兜底”的三级缓存路径在分布式系统里是可行的。我的任务，本质上是在块存储快照懒加载语义下，把这两种思想拼接起来。citeturn8view0turn2search4turn11view5

我也因此把本报告的研究问题收敛为一句话：**如何利用“同一快照 + 只读不可变”这两个特征，在多个 SnapshotServer 之间构建一个低耦合、低元数据成本、可回退到对象存储、且不破坏用户写语义的分布式只读块缓存层。**

## SOTA 参考与差距分析

我在调研时，优先参考了官方文档、原始论文和维护者公开资料，因为这些资料更能反映系统设计时的真实目标，而不是二手解读。总体上看，现有材料给我的启示非常一致：**对只读共享场景，最重要的不是“强一致缓存协议”，而是“如何在不引入巨大目录系统的前提下，让同一对象在集群内聚合到较少的拥有者，再把热点复制和负载均衡增量叠上去”**。Ceph、AWS EBS、Alluxio、CacheLib/Navy、TinyLFU/W‑TinyLFU、HRW、singleflight 和 DistCache 正好分别覆盖了只读父缓存、首读惩罚、分布式缓冲缓存、分层介质、准入策略、确定性映射、请求合并和热点负载均衡这些维度。citeturn8view0turn9view0turn9view2turn11view5turn11view2turn9view4turn9view5turn9view6turn14view1turn9view7turn9view8turn9view9

| 参考对象 | 官方/原始定位 | 与我场景的相似点 | 我吸收的能力 | 我认为的局限 |
|---|---|---|---|---|
| Ceph RBD 持久化只读缓存 | 本地“共享只读父镜像缓存”，由 `ceph-immutable-object-cache` 在本地磁盘缓存父镜像内容；守护进程通过 Unix 域套接字与 `librbd` 协同，采用 LRU 统计与文件式缓存存储，并支持 IOPS/BPS 节流。citeturn8view0 | 大量 clone 从同一只读 parent/snapshot 派生，启动或冷读阶段重复读取同一批父数据。 | 只读父数据可单独缓存；缓存可以是**文件式、本地磁盘、按对象提升**；前台/后台可做 QoS。 | 重点是**单机本地缓存**，并不天然解决“多台 SnapshotServer 反复回源同一块”的问题。 |
| Ceph RBD Layering | clone 只能从只读 snapshot 创建；子对象不存在时读取回退到 parent；写入前 copy‑up，并使用原子手段避免竞态。citeturn8view1 | 与“快照只读共享、子卷可写、未落本地时回到父快照”的语义高度一致。 | 写路径与只读父缓存必须严格分离；需要块级状态和并发保护。 | 重点讨论的是父子读写语义，不直接提供跨节点共享 cache。 |
| AWS EBS 快照创卷与 FSR | 从快照建卷时，块需要从 S3 下载到新卷；初始化期间延迟升高、性能下降；FSR 可让卷在创建时即完成初始化并消除首块访问延迟。并且 AWS 提供初始化速率控制以获得可预测完成时间。citeturn9view0turn9view2 | 与我场景中“创盘成功先返回、实际数据后台加载、首读可能触发同步加载”几乎同构。 | 明确承认首读惩罚是系统级问题；初始化速率控制对“批量并发创盘”很重要。 | FSR 更像“预热到位”的商业能力，成本高，且不等价于跨 SnapshotServer 共享。 |
| Alluxio | 以本地内存/SSD/HDD 作为分布式缓冲缓存（distributed buffer cache）；从底层存储首读时自动读入 cache；支持本地热数据复制、跨 worker 远程读、以及用户 I/O 活跃时后台任务回退；并使用一致性哈希定位 worker。citeturn11view5turn11view2turn11view3turn2search4 | 与我需要的“本地命中、远程命中、对象存储兜底”读路径最接近。 | 读路径层级、remote hit 后本地复制、tiered storage、管理任务 backoff。 | 它是通用数据访问层，不自带块存储卷语义与用户写栅栏。 |
| CacheLib / Navy | CacheLib 提供线程安全并发 cache API 与 DRAM+NVM 混合缓存；Navy 是 SSD 优化的 cache 引擎，强调读优化、低 DRAM 开销、可插拔准入策略，并明确表示为达成 cache 目标会牺牲数据耐久性。citeturn9view4turn9view5 | 与我未来可能采用的“DRAM 元数据 + NVMe 块缓存”非常贴近。 | 层级介质、NVM/SSD 写放大控制、准入策略、cache 非持久语义。 | 可以作为引擎借鉴，但不是现成的分布式只读 snapshot cache 方案。 |
| TinyLFU / W‑TinyLFU | TinyLFU 通过近似频率估计做准入；W‑TinyLFU 结合小窗口 LRU 与主体空间，兼顾突发性和稳定频率。Caffeine 公开表示选择 W‑TinyLFU 是因为高命中率和低内存占用。citeturn9view6turn14view1turn14view3 | 我的后台懒加载很像长扫描流，天然容易污染 cache；因此我需要“准入”能力，而不是只做简单淘汰。 | 扫描抗扰、频率近似、低内存占用、适合当 demand miss 的主准入闸门。 | 主要解决“是否放入 cache”，不解决“放到哪台节点”和“如何请求合并”。 |
| HRW / Rendezvous Hashing 与 `singleflight` | HRW 可让同一对象名稳定映射到同一服务器集合；`singleflight` 提供重复函数调用抑制。citeturn9view7turn9view8 | 我需要在没有中心化逐块目录的情况下，让集群对 `(snapshot, block)` 的 owner 达成共识，并合并并发 miss。 | 低元数据成本 owner 选取、集群级请求合并、实现简单。 | 还需要叠加热点复制与负载均衡策略。 |
| DistCache | 强调分布式缓存中，热点对象分片、拓扑和查询路由需要联合设计，并用多候选路由改进负载均衡。citeturn9view9 | 我担心极热快照块把单 owner 打爆。 | 热点副本、双候选/多候选路由、避免 owner 出口成为瓶颈。 | 属于更高阶的扩展手段，不适合第一版一开始就做满。 |

基于这张表，我给自己的结论非常明确：**第一版不应该追求“最复杂、最完美”的分布式缓存协议，而应优先把 Ceph 的只读父缓存思路、Alluxio 的三段式读路径、HRW 的确定性 owner、singleflight 的请求合并、TinyLFU 的准入思想揉成一个最小可用系统**。这一组合既足够贴合现有语义，也能在不构建超重控制面的前提下，尽快把对象存储重复回源压下来。citeturn8view0turn2search4turn9view7turn9view8turn9view6

## 场景建模与设计目标

从建模角度看，我把数据访问对象统一定义为**不可变快照块**，也就是 `(snapshot_id, snapshot_generation, block_index)`。这里我故意把“卷”从 key 里拿掉，因为在这个场景里，卷只是消费方；真正可共享的是**同一份快照的块内容**。一旦我承认“快照块是共享的”，那么整个系统的优化目标就会自然改写成：**让同一快照块在集群内尽量只回源一次，并让后续请求优先复用已经在某个 SnapshotServer 上出现过的那份只读数据。**

我把成本拆成三层。第一层是**对象存储回源成本**，包括 GET 请求数、跨网络带宽与对象存储尾延迟；第二层是**SnapshotServer 本地成本**，包括本地磁盘写入、peer 网络发送与本地 cache 元数据维护；第三层是**用户可见读延迟**，尤其是 demand miss 的 p95/p99。Ceph 的官方文档已经直接指出，本地只读父缓存的价值在于减少“client-to-cluster network traffic”；AWS 也明确指出快照卷初始化期间会带来更高延迟和更低性能。因此，在我的场景里，最关键的目标函数不是单一命中率，而是**对象存储去重率 + 用户首读尾延迟 + owner 侧负载均衡**的综合体。citeturn8view0turn9view0

如果只看批量创盘窗口内的同一份快照，记 `U` 为该窗口内真正被读到的唯一块数，`M` 为触达这份快照的 SnapshotServer 数量，`R` 为热点块副本数。那我可以把问题粗略写成：

```text
无跨机共享时：
  对象存储块 GET ≈ U × 平均重复拉取倍数（最差可逼近 M）

有 owner + peer 共享时：
  对象存储块 GET ≈ U × R
```

只要 `R` 显著小于 `M`，对象存储压力就会下降；而当 `R = 1` 且 owner 没被热点打爆时，理论上对象存储 GET 就最接近“每个唯一块只回源一次”。

在设计目标上，我给自己列出的优先级如下：

| 设计目标 | 说明 |
|---|---|
| 降低对象存储重复读取 | 同一 `(snapshot_id, block_index)` 在集群内尽量只回源一次，至少要显著少于“每机各拉一次”。 |
| 降低 demand miss 尾延迟 | 用户读未落盘块时，优先走本地 cache、对等节点 cache，再回源对象存储。 |
| 不改变卷的写语义 | 用户写必须赢过异步快照加载；任何 snapshot lazy load 都不能覆盖用户写。 |
| 控制元数据复杂度 | 不做“全局逐块目录”，尽量依赖确定性 owner 映射。 |
| 把 cache 明确成优化层 | cache 失效、丢失或节点故障时，必须能无损回退到对象存储。 |
| 兼顾热与冷 | 对热点块做共享和复制，对后台顺序扫描做限流与降权。 |

相对地，我也主动把一些“看起来诱人、但第一版不该碰”的东西列为非目标：

| 非目标 | 原因 |
|---|---|
| 做一个通用分布式 KV cache | 这个问题的数据模型不是随机 KV，而是只读 snapshot block。 |
| 共享卷写入后的可变数据 | 一旦跨机共享可写数据，就会引入复杂的一致性和失效问题。 |
| 让 cache 参与快照可靠性与生命周期承诺 | Alluxio 与 Navy 都把 cache 明确定位为非长久持久层；我也应坚持这个边界。citeturn11view5turn9view5 |
| 一开始就做全局逐块位置目录 | 元数据量太大，控制面复杂度和一致性成本不成比例。 |
| 一开始就做复杂多层全局负载均衡 | 热点打散可以作为第二阶段能力叠加，不必阻塞首版落地。 |

## 总体架构与关键机制

我的总体架构是一个非常克制的三层读路径：**卷本地块 → 本机 L1 快照缓存 → 集群 L2 owner/peer 缓存 → 对象存储回源**。这里的关键不是“层级”本身，而是 L2 的路由方式：我不想为海量块维护中心目录，而是让每个 SnapshotServer 都能通过同样的哈希算法，对同一个块独立算出相同的 owner 列表。HRW/最高随机权重哈希特别适合这件事，因为它允许客户端仅基于对象名和服务器集合，就对对象—服务器映射达成一致；微软研究院对 HRW 的总结也正是这个核心性质。citeturn9view7

```mermaid
flowchart LR
    U[用户读请求] --> SA

    subgraph CP[控制面]
        MV[成员视图 / Membership]
        HS[热点快照注册表]
    end

    subgraph A[SnapshotServer A]
        VDA[卷本地块数据]
        L1A[L1 本地快照块缓存]
        PA[Peer Cache 服务]
    end

    subgraph B[SnapshotServer B]
        VDB[卷本地块数据]
        L1B[L1 本地快照块缓存]
        PB[Peer Cache 服务]
    end

    subgraph C[SnapshotServer C]
        VDC[卷本地块数据]
        L1C[L1 本地快照块缓存]
        PC[Peer Cache 服务]
    end

    OS[(对象存储集群)]

    U --> VDA
    VDA -->|块未加载| L1A
    L1A -->|本地 miss| PA
    PA <-->|owner / peer read| PB
    PA <-->|secondary / peer read| PC
    PA -->|owner miss 回源| OS
    PB -->|可选回填| L1B
    PC -->|可选回填| L1C

    PA --- MV
    PB --- MV
    PC --- MV
    PA --- HS
    PB --- HS
    PC --- HS
```

在这套架构里，我建议直接让 SnapshotServer 自己承担 peer cache 服务，而不是额外起一套全新的 cache 集群。Ceph 的经验证明，只读父数据的缓存可以由一个相对独立的本地守护进程完成；Alluxio 的经验证明，worker 节点直接承担数据服务和远程命中是可行的；而我的场景里，SnapshotServer 本来就在数据路径上，因此复用它做 peer cache，部署和链路都会更短。citeturn8view0turn2search4

我对 L1 与 L2 的职责划分如下：

| 层级 | 介质与作用域 | 我建议承载的内容 | 我不建议承载的内容 |
|---|---|---|---|
| L1 本地快照缓存 | 本机 DRAM 索引 + 本机 NVMe/SSD 数据；作用域仅限单台 SnapshotServer | 近期 demand miss 命中的快照块、peer 命中过来的热点块、少量高价值预热块 | 大规模后台顺序加载的全量块 |
| L2 owner/peer 缓存 | 多台 SnapshotServer 组成的分布式只读共享层 | 同一快照在多机之间复用的热点块；对象存储回源后的 owner 持有块 | 所有后台落盘块都入 L2；跨租户明文共享的敏感数据 |
| 对象存储 | 最终来源与可靠数据层 | 快照源数据 | 任何运行期写路径状态 |

关于 owner 选择，我的建议是**优先使用 HRW/Rendezvous Hashing，保留 Jump Consistent Hash 作为备选**。原因在于：Jump Hash 虽然速度快、内存占用低，但原论文也明确指出它更适合 bucket 编号连续且偏数据存储用途的场景；而我的方案需要不止 top‑1 owner，还需要 top‑K 备份 owner、节点权重和热点副本提升，因此 HRW 的表达力更合适。citeturn9view7turn3academia44

热点与副本策略上，我不建议第一版就“所有块多副本”；我建议只对**确认为热点的 key**做 top‑K owner 扩散。DistCache 的论文强调，分布式缓存的缓存分配与查询路由应联合设计，并可以借助多候选路由改善吞吐与均衡；Alluxio 也明确采用“远程命中后可在本地复制”的方式，把热数据逐渐拉近消费者。因此，我的策略是：默认每个 key 只有一个 primary owner；当同一 key 的 peer QPS、等待队列深度、owner 出口带宽或 p99 延迟超过阈值时，把它提升为 hot key，并复制到 secondary/tertiary owner，再让请求在这些候选 owner 之间按轻量负载均衡路由。citeturn9view9turn2search4

前台/后台调度是我认为**和缓存本身同等重要**的部分。Alluxio 明确提出管理任务在用户 I/O 活跃时应 back off；Ceph 的只读父缓存守护进程也暴露了 IOPS/BPS 节流项；AWS 则用初始化速率把批量建卷的后台初始化变成“可预测的受控过程”。这些经验都说明，懒加载系统里最怕的不是“后台慢”，而是“后台把前台拖慢”。因此，我建议把调度优先级明确分成四层：P0 用户 demand miss，P1 owner 回源与 peer 返回，P2 热点快照预热，P3 普通后台全量懒加载。P3 必须限速、可中断、可退让。citeturn11view3turn8view0turn9view0

| 优先级 | 任务类型 | 我建议的调度原则 |
|---|---|---|
| P0 | 用户读命中的未加载块 | 绝对高优先级；允许抢占后台队列；优先走 peer 命中；必要时直接回源。 |
| P1 | owner 回源、peer 响应、本地落盘 | 紧随 P0；与 P0 共享较高对象存储配额。 |
| P2 | 热快照预热 | 仅对热点快照开启；受配额控制；不得挤占 P0/P1。 |
| P3 | 普通后台 lazy load | 强限速、可暂停、可取消；默认不进入 L2 主缓存池。 |

在淘汰与准入上，我的结论是：**这个问题里“准入”比“淘汰”更重要**。原因很简单：后台全盘懒加载天然像长顺序扫描，如果我把所有后台读过的块都塞进分布式主缓存，那么再好的淘汰策略也会被脏数据淹没。TinyLFU 的原始论文把它定义为频率型准入策略；Caffeine 对 W‑TinyLFU 的工程总结则明确指出，LRU 在 full scans 等场景下并不稳健，而 W‑TinyLFU 之所以被采用，正是因为它在命中率和内存占用之间更均衡。基于这一点，我建议 demand miss 进入 L2 主池时使用 TinyLFU 类准入；而普通后台顺序加载要么不入 L2，要么只进入一个受限的预热池。citeturn9view6turn14view1turn14view3

| 数据来源 | L1 准入 | L2 准入 | 我的建议 |
|---|---|---|---|
| 用户 demand miss | 强准入 | 强准入 | 这是最真实的热点信号。 |
| peer 命中回填 | 条件准入 | 维持已有副本 | 若该 snapshot 已是热点，建议回填。 |
| 热快照预热 | 小池准入 | 小池准入 | 容量受限、与主池隔离。 |
| 普通后台全量 lazy load | 弱准入或不准入 | 默认不准入 | 防止扫描污染。 |

## 数据结构、读路径与接口草案

因为我把系统建模成“共享不可变快照块”，所以数据结构设计要同时服务两个目标：一是**块内容复用**，二是**卷本地语义安全**。前者要求 key 中只保留决定“块内容唯一性”的字段；后者要求卷侧必须有独立的块状态机，尤其要显式表示“用户已经写过，后续 snapshot lazy load 不能再覆盖”。Ceph layering 的 copy‑up 逻辑在写前检查对象存在并用原子手段避免竞态，这给了我一个很明确的提醒：这里最关键的正确性问题不是 cache 一致性，而是**写入与异步加载的竞争关系**。citeturn8view1

**CacheKey 字段表**

| 字段 | 类型 | 说明 | 设计意图 |
|---|---|---|---|
| `snapshot_id` | string / uint64 | 快照逻辑标识 | 共享范围的主标识 |
| `snapshot_generation` | uint64 | 快照代次、版本或内容纪元 | 防止 key 与旧快照版本碰撞 |
| `block_index` | uint64 | 在快照中的块号 | 对应只读块位置 |
| `block_size` | uint32 | 块大小 | 避免多规格块混淆 |
| `source_checksum` | string | 可选；对象存储 ETag、CRC32C、SHA256 等 | 用于校验与反污染 |
| `key_hash` | uint64 / 128 | 运行期计算值 | owner 选择与索引 |

我建议把 **卷 ID 不放入 CacheKey**。因为同一快照的块内容应该跨卷复用；如果把卷 ID 也放进 key，我就会主动把“共享对象”又切回“每卷独立对象”，这会直接抵消绝大多数收益。

**BlockState 字段表**

| 状态 | 语义 | 允许读 | 允许被 snapshot 覆盖写入本地卷 | 备注 |
|---|---|---|---|---|
| `UNLOADED` | 尚未落到卷本地 | 否，需触发快照读路径 | 是 | 初始状态 |
| `LOADING` | 正在拉取或回填 | 视实现而定 | 条件允许 | 需要并发去重 |
| `LOADED` | 已从 snapshot 落盘到本地卷 | 是 | 否 | 本地直读 |
| `OVERWRITTEN` | 用户已写入 | 是 | 严禁 | 用户写必须赢 |
| `ZERO` | 稀疏/空洞/零块 | 是 | 否 | 可直接返回零页 |
| `ERROR` | 拉取失败 | 可重试或回退 | 否 | 需要重试策略 |

我建议每个卷块状态再带一个 `epoch` 或 `version`。读 miss 触发 snapshot 拉取时，先记下当前 epoch；真正准备把块落回本地卷前，再检查一次 epoch 和状态是否仍然允许。如果这期间用户已经写入，那么状态会变成 `OVERWRITTEN` 或 epoch 变化，此次 snapshot 写回必须放弃。

**CacheEntry 字段表**

| 字段 | 类型 | 说明 |
|---|---|---|
| `key` | CacheKey | 唯一标识只读快照块 |
| `length` | uint32 | 块长度 |
| `checksum` | string | 返回前校验 |
| `storage_path` | string | 本地 cache 文件或块设备偏移 |
| `source` | enum | `OBJECT_STORE` / `PEER` / `PREFETCH` |
| `admission_class` | enum | `DEMAND` / `HOT_REPLICA` / `PREFETCH` / `BACKGROUND` |
| `create_time` | timestamp | 创建时间 |
| `last_access_time` | timestamp | 最近访问时间 |
| `hit_count` / `freq_hint` | uint64 | 访问频率近似值 |
| `owner_rank` | uint8 | 当前是 primary/secondary/tertiary owner |
| `tenant_scope` | string | 多租户隔离标签 |
| `encryption_context_id` | string | 可选；加密上下文标识 |

详细读路径上，我采用的是**本地卷语义优先，本地 L1 次之，远程 owner 再次之，对象存储兜底**。这个排序并不是拍脑袋，而是综合了 Alluxio 的本地命中/远程命中/底层存储 miss 设计、HRW 的确定性 owner 映射和 `singleflight` 的重复调用抑制原语。citeturn2search4turn11view5turn9view7turn9view8

```mermaid
sequenceDiagram
    participant User as 用户
    participant SSA as SnapshotServer A
    participant SSB as Owner SnapshotServer B
    participant OSS as 对象存储

    User->>SSA: 读取 volume:block
    SSA->>SSA: 检查 BlockState 与 epoch

    alt 已 LOADED / OVERWRITTEN / ZERO
        SSA-->>User: 直接本地返回
    else 未加载
        SSA->>SSA: 查询 L1 本地快照缓存
        alt L1 命中
            SSA->>SSA: 校验并尝试落盘到本地卷
            SSA-->>User: 返回数据
        else L1 未命中
            SSA->>SSA: 计算 HRW owner 列表
            SSA->>SSB: GetBlock(key)

            alt Owner 命中
                SSB-->>SSA: 返回块数据
            else Owner 未命中
                SSB->>SSB: singleflight(key)
                SSB->>OSS: GET snapshot block
                OSS-->>SSB: 块数据 + 校验信息
                SSB->>SSB: 写入 owner cache
                SSB-->>SSA: 返回块数据
            end

            SSA->>SSA: 校验 / L1 准入 / 按 epoch 尝试落盘
            SSA-->>User: 返回数据
        end
    end
```

我建议的伪代码如下。这里我特意把“返回用户”和“落盘本地卷”分成两步，以便后续按语义要求选择“先落盘再返回”或“先返回再异步落盘”的策略。

```python
def read_block(volume_id, block_index):
    state, epoch = volume_block_state_get(volume_id, block_index)

    # 卷本地语义优先
    if state == "LOADED":
        return local_volume_read(volume_id, block_index)
    if state == "OVERWRITTEN":
        return local_volume_read(volume_id, block_index)
    if state == "ZERO":
        return zero_page()

    # 只读快照块 key
    key = make_cache_key(
        snapshot_id=get_snapshot_id(volume_id),
        snapshot_generation=get_snapshot_generation(volume_id),
        block_index=block_index,
        block_size=get_block_size(volume_id),
        source_checksum=get_snapshot_checksum_hint(volume_id, block_index),
    )

    # L1 本地缓存
    data = l1_cache_get(key)
    if data is None:
        owners = hrw_top_k(key, membership_view(), k=3)
        data = fetch_from_owners_or_fallback(key, owners)

    # 校验
    verify_checksum(data, key.source_checksum)

    # 可选：先返回用户，再做异步落盘
    # 这里展示更保守的“先检查再落盘”逻辑
    current_state, current_epoch = volume_block_state_get(volume_id, block_index)
    if current_state in ("UNLOADED", "LOADING") and current_epoch == epoch:
        local_volume_write_if_epoch_match(volume_id, block_index, data, epoch)
        volume_block_state_set(volume_id, block_index, "LOADED")
    elif current_state == "OVERWRITTEN":
        # 用户写已经赢了，禁止 snapshot 覆盖本地卷
        pass

    maybe_admit_l1(key, data, source="demand_or_peer")
    return data


def fetch_from_owners_or_fallback(key, owners):
    # 先尝试 primary / secondary / tertiary owner
    for owner in owners:
        try:
            resp = peer_get_block(owner, key, timeout_ms=owner_timeout(key))
            if resp.hit:
                return resp.data
        except TimeoutError:
            continue
        except PeerError:
            continue

    # 所有 owner 都失败时，本机兜底回源
    return local_singleflight_do(key, lambda: object_store_fill(key))


def object_store_fill(key):
    data = object_store_get(key)
    verify_checksum(data, key.source_checksum)
    if tiny_lfu_admit(key, source="demand"):
        l2_owner_cache_put(key, data)
    return data
```

在接口草案上，我建议至少拆成两类：**peer 数据面接口**和**控制面接口**。peer 数据面只负责“给我这块”；控制面负责成员视图、热点快照信息和策略下发。由于 HRW 的目标正是减少全局目录依赖，所以控制面不应该承担“逐块位置查询”的职责，只需要提供足够稳定的成员视图与热点提示即可。Alluxio 在其一致性哈希架构说明中也强调，客户端可基于一致性哈希直接定位 worker，而不必依赖中心化元数据定位服务。citeturn11view2

```protobuf
syntax = "proto3";

package snapshotcache;

enum Priority {
  PRIORITY_UNSPECIFIED = 0;
  PRIORITY_DEMAND_READ = 1;
  PRIORITY_OWNER_FILL  = 2;
  PRIORITY_PREFETCH    = 3;
  PRIORITY_BACKGROUND  = 4;
}

message CacheKey {
  string snapshot_id = 1;
  uint64 snapshot_generation = 2;
  uint64 block_index = 3;
  uint32 block_size = 4;
  string checksum_hint = 5;
}

message GetBlockRequest {
  CacheKey key = 1;
  string requester_server_id = 2;
  string volume_id = 3;          // 仅审计用途，不参与 cache key
  Priority priority = 4;
}

message GetBlockResponse {
  bool hit = 1;
  bytes data = 2;
  string checksum = 3;
  string source = 4;             // LOCAL_L1 / OWNER_FILL / PEER_REPLICA
  bool admitted_to_cache = 5;
}

service SnapshotCachePeer {
  rpc GetBlock(GetBlockRequest) returns (GetBlockResponse);
}

message NodeInfo {
  string server_id = 1;
  string address = 2;
  string zone = 3;
  uint64 free_cache_bytes = 4;
  uint64 egress_quota_bps = 5;
  uint64 object_store_quota_bps = 6;
  bool healthy = 7;
}

message ClusterViewRequest {}
message ClusterViewResponse {
  repeated NodeInfo nodes = 1;
  uint64 version = 2;
}

message ReportSnapshotHeatRequest {
  string snapshot_id = 1;
  uint64 create_volume_count = 2;
  uint64 active_read_qps = 3;
}

message ReportSnapshotHeatResponse {
  bool hot_snapshot = 1;
  uint32 recommended_replica_factor = 2;
}

service SnapshotCacheControl {
  rpc GetClusterView(ClusterViewRequest) returns (ClusterViewResponse);
  rpc ReportSnapshotHeat(ReportSnapshotHeatRequest)
      returns (ReportSnapshotHeatResponse);
}
```

## 落地计划、指标、风险与安全

在落地顺序上，我不建议一上来就做“分布式 cache 全家桶”。更稳妥的路径是：先把**本机去重 + 本机只读缓存 + 块级写保护**做扎实，再把 peer cache 和 owner 路由加进来，最后再做热点复制、准入优化和调度精细化。CacheLib/Navy 对“cache 是优化层、不是耐久层”的边界非常清晰；Alluxio 也强调在 worker 不可用时可回退到底层存储。因此，我会把每一阶段都设计成**失败可直接回退对象存储**，而不是把新 cache 层变成新的单点依赖。citeturn9view5turn11view2

| 阶段 | 目标能力 | 我预期的主要收益 | 上线前必须回答的问题 |
|---|---|---|---|
| 阶段一 | 本机 L1 快照块缓存 + 本机 singleflight + 块级 epoch 防覆盖 | 同一 SnapshotServer 上多个卷不再重复回源同块；正确性边界清晰 | 用户写与 lazy load 竞态是否被完全挡住？ |
| 阶段二 | HRW owner + peer `GetBlock` + owner 回源 + follower 本地回填 | 多机共享同一快照热点块；对象存储 GET 明显下降 | owner 失败回退是否可靠？ |
| 阶段三 | 热点块 top‑K owner、副本提升、轻量负载均衡 | 避免极热 key 打爆单 owner | 热点判定阈值是否稳健？ |
| 阶段四 | TinyLFU 类准入、预热池、前后台多池隔离、对象存储配额治理 | 抗扫描污染；前台尾延迟更稳 | admission 是否过度保守或过于宽松？ |

观测指标上，我建议把“命中率”拆解，不要只看一个总 hit ratio。因为对我的场景而言，**peer hit、owner fill、对象存储回源、卷本地命中**的含义完全不同。如果只看一个总命中率，我很容易误把“本地卷已加载命中”当成“分布式共享 cache 生效”。Caffeine 维护者也特别强调统计指标对 cache 调优是关键输入。citeturn13search6

| 指标 | 定义 | 我最关注的方向 | 用途 |
|---|---|---|---|
| 卷本地命中率 | 直接从本地卷数据返回的比例 | 越高越好 | 反映懒加载完成度 |
| L1 命中率 | 本机快照缓存命中比例 | 越高越好 | 反映本机局部性 |
| Peer 命中率 | 从其他 SnapshotServer 取回的比例 | 越高越好 | 反映跨机共享是否生效 |
| Owner 回源率 | owner 需要访问对象存储的比例 | 越低越好 | 反映唯一块是否被重复拉取 |
| 对象存储去重比 | `逻辑快照块读取次数 / 对象存储块 GET 次数` | 越高越好 | 最能衡量方案价值 |
| demand miss p95 / p99 | 用户读未加载块的尾延迟 | 越低越好 | 反映用户体验 |
| owner 负载偏斜 | 最忙 owner / 平均 owner 负载 | 越接近 1 越好 | 反映哈希与热点策略是否平衡 |
| singleflight 等待深度 | 同 key 同时等待者数量 | 适中 | 说明热点聚合效果与潜在爆点 |
| 后台抢占失败率 | 后台任务未按优先级退让的比例 | 越低越好 | 反映调度是否正确 |
| 覆盖保护丢弃次数 | 因 `OVERWRITTEN`/epoch 变化而放弃 lazy load 本地写入的次数 | 可观测即可 | 反映写竞争是否被正确拦截 |

我建议风险治理重点盯以下几类问题：

| 风险 | 触发条件 | 影响 | 缓解措施 |
|---|---|---|---|
| 单 owner 热点过载 | 极热块集中到 primary owner | peer 延迟升高，甚至退化回对象存储 | top‑K owner、副本提升、轻量多候选路由 |
| 后台顺序加载污染主缓存 | 普通 lazy load 全量进入 L2 | 真热点被挤掉，peer 命中率下降 | TinyLFU 准入、后台 no‑admit、预热池隔离 |
| 用户写覆盖竞态 | lazy load 完成时用户已改写块 | 数据错误，属于高优先级 correctness bug | 块状态机 + epoch/CAS 栅栏 |
| 节点抖动导致 owner 频繁变化 | membership 过度敏感 | 命中率下降、peer 路由不稳定 | membership 去抖、版本化视图、短时保留旧 owner |
| peer 返回坏数据 | 本地磁盘损坏或网络错误 | 脏数据传播 | checksum/ETag 校验、失败即回源 |
| 控制面元数据膨胀 | 试图维护全局逐块目录 | 控制面复杂度过高 | 只维护成员视图与热点快照元数据，不维护逐块目录 |
| 跨可用区流量过高 | owner 不考虑拓扑 | 网络成本与尾延迟上升 | HRW 加权，把 zone/rack 作为路由偏好 |
| SSD/NVMe 写放大 | 背景块频繁进入本地缓存 | 介质寿命下降 | 借鉴 Navy 的 admission 思想，控制低价值写入与大块写放大。citeturn9view5 |

安全与多租户方面，我的建议是：**只读共享不等于绕过权限**。peer 访问必须使用 mTLS；请求必须由受信任的 SnapshotServer 发起；CacheKey 不能直接暴露给用户侧；返回的数据必须经过校验。若现网存在不同卷使用不同加密上下文的情况，我更倾向于在 L2 中缓存“快照原始对象数据或统一加密格式的数据”，而把与卷绑定的最终解密/落盘动作留在本地卷路径上。这样能最大限度保留共享性，同时避免明文跨租户暴露。

## 结论与参考资料

我的最终结论是：**这个问题最适合落地成“基于不可变快照块的分布式只读共享 cache”，而不是通用写回式分布式缓存**。只要我牢牢抓住“同一快照”和“只读不可变”这两个事实，系统复杂度就会明显低于普通分布式 cache：我不需要处理写入失效、不需要维护跨节点脏数据一致性，也不应该让 cache 承担可靠存储责任。Ceph、Alluxio、AWS EBS 与 CacheLib/Navy 的公开资料都在不同层面支持这个判断。citeturn8view0turn8view1turn11view5turn9view0turn9view2turn9view5

如果我把推荐收敛成一句可执行的话，那就是：**先做 owner 化、再做去重、最后做复制与准入。** 也就是说，第一阶段先落地“HRW owner + singleflight + demand miss 高优先级”；第二阶段再补“peer 回填与热点副本”；第三阶段把“TinyLFU 类准入、预热池隔离、调度 backoff 和对象存储配额”做细。这个顺序的原因在于：owner 和请求合并决定了我能不能真正减少对象存储重复 GET；而准入与热点复制决定了我能不能在复杂流量下把收益稳定住。citeturn9view7turn9view8turn9view6turn14view1turn9view9

如果只从“性价比最高的一步”来选，我会优先立项下面这组最小可用能力：

1. `CacheKey = snapshot_id + generation + block_index` 的只读块模型。  
2. SnapshotServer 本机 L1 快照块缓存。  
3. 基于 HRW 的 top‑1 owner 选择与 peer `GetBlock`。  
4. owner 侧 `singleflight`，确保同块只回源一次。  
5. 块级状态机与 epoch 栅栏，保证用户写不会被 lazy load 覆盖。  
6. 前台 demand miss 与后台 lazy load 的分级调度。  

我认为，只要这六点落地，系统就已经从“多机重复下载同一只读快照块”升级为“集群内共享只读块，并把对象存储当作最终兜底层”，这会是一个非常实在、也非常容易通过指标验证的架构升级。

主要参考资料如下，我在正文中均已按段落引用：

Ceph 官方文档《RBD Persistent Read-only Cache》：说明了共享只读父镜像缓存、`ceph-immutable-object-cache` 守护进程、本地文件式缓存、LRU 统计与 QoS 节流。citeturn8view0

Ceph 官方文档《RBD Layering》：说明了 clone 基于只读 snapshot、读回退 parent、写前 copy‑up 与原子竞态保护。citeturn8view1

AWS 官方文档《Initialize Amazon EBS volumes》与《Amazon EBS fast snapshot restore》：说明了快照创卷时块需从 S3 下载、初始化期间性能下降，以及 FSR 如何消除首块访问延迟。citeturn9view0turn9view2

Alluxio 官方文档《Caching》《Core Concepts》以及架构说明：说明了其作为 distributed buffer cache 的定位、读穿缓存、本地/远程/底层存储命中层级、一致性哈希与管理任务 backoff。citeturn11view5turn11view2turn11view3turn2search4

CacheLib 官方文档《About CacheLib》《Navy Overview》：说明了线程安全并发缓存、DRAM+NVM 混合缓存、读优化、低 DRAM 开销、NVM 准入与“cache 非耐久层”边界。citeturn9view4turn9view5

TinyLFU 原始论文与 Caffeine 维护者 wiki《Efficiency》：说明了频率型准入、W‑TinyLFU 的窗口 + 主体设计，以及其高命中率、低内存开销和对 LRU 的改进。citeturn9view6turn14view1turn14view3

微软研究院《Using Name-Based Mappings to Increase Hit Rates》：给出了 HRW/Rendezvous Hashing 的原始思想，即在给定对象名和服务器集合时，让客户端对对象—服务器映射达成一致。citeturn9view7

Go 官方包文档 `golang.org/x/sync/singleflight`：给出了“重复函数调用抑制（duplicate function call suppression）”这一成熟原语。citeturn9view8

DistCache 论文：说明了分布式缓存中的热点对象分配、拓扑和查询路由需要联合设计，并可使用多候选路由改进扩展性与负载均衡。citeturn9view9
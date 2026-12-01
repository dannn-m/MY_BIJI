# 04 · IS-IS 高级特性

## 1. I-SPF、PRC 与快速扩散

| 技术 | 优化对象 | 核心行为 |
|---|---|---|
| I-SPF | 拓扑节点变化 | 只重算受影响的节点/子树，而非所有节点 |
| PRC | 前缀等叶子变化 | 只更新变化的路由信息 |
| 智能定时器 | LSP/SPF 触发频率 | 低频快响应，高频指数退避 |
| LSP 快速扩散 | 信息传播 | 加快重要 LSP 的泛洪，缩短全网一致时间 |
| BFD/Auto FRR | 故障检测与切换 | 快速感知并使用预算备份路径 |

I-SPF/PRC 是“少算”，BFD/FRR 是“快发现、快切换”，不要混为同一机制。

## 2. Narrow 与 Wide Metric

### 2.1 为什么需要 Wide

Narrow 模式下接口 Cost 范围较小（常见最大 63），难以满足大型网络精细选路和 TE 扩展。Wide Metric 扩展了度量范围，并支持 Sub-TLV。

| 模式 | 邻居信息 TLV | IP 可达信息 TLV | 特点 |
|---|---|---|---|
| Narrow | 2 | 128（内部）、130（外部） | 传统、小范围 |
| Wide | 22 | 135 | 扩展度量，可携带 Sub-TLV，支持 TE 等 |

Wide 接口 Metric 可远大于 Narrow，官方文档常见上限为 16777215。

### 2.2 收发兼容模式

| 配置模式 | 接收 | 发送 |
|---|---|---|
| narrow | narrow | narrow |
| narrow-compatible | narrow + wide | narrow |
| compatible | narrow + wide | narrow + wide |
| wide-compatible | narrow + wide | wide |
| wide | wide | wide |

纯 Narrow 与纯 Wide 设备无法仅靠“Cost 数值调小”实现完整路由互通，因为彼此可能不识别对方使用的 TLV。

迁移时常用 compatible 思路：

1. 先让设备能接收两种 TLV；
2. 再逐步切换发送类型；
3. 全网一致后收敛到目标模式。

修改 Cost Style 可能导致 IS-IS 进程/邻居重启，应在维护窗口实施。

## 3. Level-1 默认路由与路由渗透

### 3.1 默认行为

- L1 路由器主要维护本区域拓扑；
- L1/L2 路由器同时连接 L1 与 L2；
- L1/L2 向 L1 发布 ATT（Attached）信息，L1 可据此形成到最近 L1/L2 的默认路径；
- L2 明细默认不全量泄露到 L1，减少 L1 LSDB。

问题：有多个 L1/L2 出口时，L1 只按默认路径选最近出口，不一定知道到目的前缀的全局最优出口，可能次优。

### 3.2 路由渗透（Route Leaking）

把部分 L2 前缀有选择地下发到 L1：

- L1 获得目的前缀级信息；
- 可比较不同 L1/L2 出口的 Cost，选择全局更优路径；
- 代价是 L1 LSDB/路由表增大，需要策略控制范围。

渗透还需防止路由从 L1 再次被不当发布回 L2 形成环路，相关 Down 位/标记用于标识向下泄露的信息。

## 4. LSP 分片与大规模扩展

单条 LSP 的报文大小有限，前缀和邻居信息过多时需要分片：

- System ID + Pseudo-node/Fragment 标识区分分片；
- 大网络可通过分片扩展、虚拟系统等机制增加可发布信息量；
- 排障时不能只看“有 LSP”，还要检查所需 Fragment 是否完整、是否超过能力。

这类题通常考“为什么路由很多时单个 LSP 不够”，不要求死记所有模式细节，但要理解分片扩展的目的。

## 5. Wide Metric 与 IS-IS TE

Wide TLV 22/135 可携带 Sub-TLV，为 TE 提供：

- 链路管理组/亲和属性；
- 最大带宽、可预留带宽、未预留带宽；
- TE Metric 等约束信息。

IS-IS 负责把这些链路状态信息泛洪，CSPF/TE 再利用它计算满足约束的路径。**IS-IS TE 扩展不是 RSVP-TE 信令本身**：一个负责信息分发，一个负责隧道建立与资源预留。

## 6. 进阶自测

### 题 1【多选】关于 I-SPF 与 PRC，正确的是？

A. I-SPF 主要优化拓扑节点变化  
B. PRC 主要优化前缀等叶子变化  
C. 二者都表示发生任何变化都不计算  
D. 可与快速扩散、FRR 配合改善收敛

> **答案：ABD。**它们减少计算量，不是完全取消计算。

### 题 2【单选】Wide Metric 使用的典型 TLV 组合是？

A. 2 + 128/130  
B. 22 + 135  
C. 232 + 236 只能用于所有 Metric  
D. 646 + 179

> **答案：B。**22 为扩展邻居，135 为扩展 IP 可达。

### 题 3【多选】关于 Metric 兼容模式，正确的是？

A. compatible 可接收 narrow 与 wide  
B. compatible 可同时发送 narrow 与 wide  
C. 纯 narrow 与纯 wide 可不看 TLV 直接完整互通  
D. wide-compatible 通常接收两类但发送 wide

> **答案：ABD。**纯模式 TLV 不同，不能假定互通。

### 题 4【单选】L1 通过最近 L1/L2 的默认路径访问其他区域，可能出现次优，常用优化是？

A. 有选择地把 L2 前缀渗透到 L1  
B. 把所有 NET 的 SEL 改为 1  
C. 删除 ATT  
D. 改为 UDP 646

> **答案：A。**明细信息使 L1 能比较多个出口。

### 题 5【多选】路由渗透的代价或注意事项包括？

A. L1 LSDB/路由表增大  
B. 需要过滤控制范围  
C. 需要考虑防环标记  
D. 一定比默认路由节省所有资源

> **答案：ABC。**渗透用更细路由换更优选路，并非无成本。

### 题 6【单选】IS-IS TE 与 RSVP-TE 的关系是？

A. IS-IS 扩散 TE 链路约束信息，RSVP-TE 可用于建立/预留隧道资源  
B. 两者都是 VLAN 配置  
C. IS-IS TE 只负责分配 VPN RT  
D. RSVP-TE 负责选举 DIS

> **答案：A。**信息平面与信令平面分工不同。

## 参考资料

- [华为：IS-IS Wide Metric](https://support.huawei.com/enterprise/zh/doc/EDOC1100218666/9089c7dc)

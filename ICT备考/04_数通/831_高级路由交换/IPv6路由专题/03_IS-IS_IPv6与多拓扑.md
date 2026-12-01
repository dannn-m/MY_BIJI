# 03 · IS-IS for IPv6 与多拓扑（MT）

> 核心问题：IS-IS 靠 TLV 很容易扩展 IPv6，但“能携带 IPv6 前缀”不等于“IPv4/IPv6 可以走不同拓扑”。831 的重点在单拓扑风险与 MT。

## 1. IS-IS 为什么适合扩展新地址族

IS-IS 使用 TLV（Type-Length-Value）编码，很多能力可以通过新增 TLV 扩展，而不必重做整个协议：

| TLV | 常见作用 |
|---:|---|
| 232 | IPv6 Interface Address，通告接口 IPv6 地址 |
| 236 | IPv6 Reachability，通告 IPv6 可达前缀 |
| 229 | Multi-Topology ID，标识拓扑 |
| 222 | MT IS Reachability，描述指定拓扑中的 IS 可达性 |
| 237 | MT IPv6 Reachability，描述指定 MT 中的 IPv6 前缀 |

LSP 泛洪、Level-1/Level-2、DIS、NET、邻居状态机等基本机制仍可复用。

## 2. 普通集成双栈：共享拓扑意味着什么

在未部署独立 IPv6 拓扑的模式下，IPv4 与 IPv6 可达信息可依附于同一 IS-IS 拓扑和 SPF 结果。

如果全网所有节点、链路都同时支持 IPv4/IPv6，且两种协议希望走相同路径，这种模式简单有效。

但双栈现实网络常不满足这个条件。

### 2.1 典型黑洞拓扑

```text
R1（双栈） — R2（仅IPv4） — R3（双栈）
```

若共享拓扑算出的最短路径为 R1→R2→R3：

- IPv4 正常，因为 R2 能转发 IPv4；
- IPv6 控制面可能仍按同一路径生成路由；
- 实际 IPv6 报文到 R2 后无法被转发，形成黑洞。

问题不是 IPv6 前缀没被 TLV 携带，而是**计算路径时没有把“节点是否支持 IPv6”作为独立拓扑约束。**

## 3. 多拓扑 MT：为不同地址族建立独立逻辑拓扑

MT（Multi-Topology）允许：

- IPv4 使用一套拓扑与 SPF；
- IPv6 使用另一套拓扑与 SPF；
- 不支持 IPv6 的节点/链路不进入 IPv6 拓扑；
- IPv6 路由可绕开纯 IPv4 节点，避免黑洞。

```text
物理拓扑相同
├─ IPv4 拓扑：可经过 R2
└─ IPv6 拓扑：排除 R2，改走其他双栈链路
```

“一个 IS-IS 进程支持双栈”与“两个地址族共享同一 SPF”不是矛盾：

- 进程/协议可以复用；
- 是否分别计算取决于拓扑模式；
- MT 下是在同一协议体系内区分逻辑拓扑，而不是必须再启动一套完全独立 IS-IS。

## 4. 常见拓扑模式的理解

不同产品命令略有差异，常见模式包括：

| 模式 | 含义 | 使用注意 |
|---|---|---|
| standard | 标准/集成拓扑，IPv4/IPv6 共享拓扑 | 要求双栈能力一致，否则可能黑洞 |
| ipv6 | 使用独立 IPv6 多拓扑 | 两端 MT 能力/模式需匹配 |
| compatible | 兼容模式，用于与不支持 MT 的设备共存/平滑迁移 | 行为依产品文档，不能把兼容当成永久最优设计 |

配置示意：

```text
isis 1
 is-level level-2
 network-entity 49.0001.0000.0000.0001.00
 ipv6 enable topology ipv6

interface GigabitEthernet0/0/0
 isis enable 1
 isis ipv6 enable 1
```

验证：

```text
display isis peer verbose
display isis lsdb verbose
display isis routing-table ipv6
display ipv6 routing-table protocol isis
```

重点看邻居支持的 MT ID、接口是否启用 IS-IS IPv6、LSP 是否有 IPv6/MT TLV，以及 IPv6 路由是否按预期拓扑计算。

## 5. MT 排障与迁移风险

| 现象 | 可能原因 |
|---|---|
| IPv4 通、IPv6 不通且路径经过纯 IPv4 节点 | 使用共享拓扑，未启用 MT |
| MT 邻居无法形成 | 两端 topology 模式/MT 能力不一致 |
| 邻居 Up 但无 IPv6 路由 | 接口未 `isis ipv6 enable`，LSP 无 IPv6 TLV，过滤策略 |
| 迁移时部分路径异常 | 标准模式与 MT 混用，拓扑认知不一致 |
| 开启快速收敛后出现瞬时环路 | 各节点收敛顺序不一致，应结合全网设计与官方建议 |

MT 不是“开了就万事大吉”：需要所有相关节点统一规划，否则同一物理网络中不同设备对 IPv6 拓扑的理解可能不同。

## 6. IS-IS 高级扩展：与 IPv6 相关的收敛点

- I-SPF：拓扑变化时只重算受影响节点；
- PRC：前缀等叶子变化时只更新变化路由；
- 智能定时器：低频事件快速响应，频繁震荡时退避；
- Prefix Priority：可为重要前缀配置更高收敛优先级；
- BFD/Auto FRR：快速检测与备份路径切换。

这些机制与 MT 解决不同问题：

- MT 解决“按哪张拓扑算”；
- I-SPF/PRC/FRR 解决“变化后算多快、如何少算、如何快速切换”。

## 7. 进阶自测

### 题 1【多选】关于 IS-IS 支持 IPv6，正确的是？

A. 可通过新增 TLV 携带 IPv6 信息  
B. TLV 236 与 IPv6 Reachability 相关  
C. 支持 IPv6 就必须废弃 LSP 泛洪  
D. 基本 IS-IS 邻居和 Level 机制仍可复用

> **答案：ABD。**TLV 扩展不重做整个协议。

### 题 2【单选】共享拓扑中，IPv6 最短路径经过一台纯 IPv4 路由器，最可能结果是？

A. IPv6 自动改用 MPLS VPN  
B. IPv6 报文在该节点形成黑洞  
C. 纯 IPv4 节点自动生成 OSPFv3 路由  
D. IPv4 也不通

> **答案：B。**共享 SPF 不会自动排除不支持 IPv6 的节点。

### 题 3【多选】部署 IS-IS MT 后，合理的是？

A. IPv4/IPv6 可分别维护逻辑拓扑  
B. IPv6 SPF 可绕开纯 IPv4 节点  
C. MT 与 TLV 229 等相关  
D. MT 的作用是把所有路由器改成单栈

> **答案：ABC。**MT 是双栈/多地址族拓扑分离机制。

### 题 4【单选】“IS-IS 单进程双栈，所以任何模式下 IPv4/IPv6 都分别做 SPF”这一说法？

A. 正确  
B. 错误，普通集成模式可共享拓扑，MT 才提供独立拓扑计算  
C. 正确，因为 TLV 不同  
D. 只在 BGP 中正确

> **答案：B。**进程复用与拓扑分离是两个维度。

### 题 5【多选】MT 邻居 Up 但没有 IPv6 路由，应检查？

A. 接口是否启用 IS-IS IPv6  
B. LSP 是否包含相关 IPv6/MT TLV  
C. 路由过滤与 Level 传播  
D. 把 NET 的 SEL 改成非 00

> **答案：ABC。**NET 的 SEL 应为 00，与缺路由修复无关。

### 题 6【单选】I-SPF/PRC 与 MT 的关系是？

A. 都用于解决同一问题  
B. MT 决定拓扑分离，I-SPF/PRC 优化变化后的计算量  
C. MT 负责分配 IP 地址  
D. PRC 用于建立 TCP 会话

> **答案：B。**拓扑正确性与收敛效率是不同层面。

## 参考资料

- [华为：IS-IS（IPv6）配置指南](https://support.huawei.cn/enterprise/zh/doc/EDOC1100410510/16119b7a)

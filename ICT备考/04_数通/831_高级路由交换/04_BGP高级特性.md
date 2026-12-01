# BGP 高级特性 · 831 专题总纲

> H12-831 占比 **10%**。官方范围：BGP 路由控制、BGP 特性、RR 组网。
> 前置：[[04_BGP核心知识]]。

| 笔记 | 内容 |
|---|---|
| [[01_BGP_RR与联盟]] | 全互联规模、三条反射规则、Originator_ID/Cluster_List、备份/分级 RR、联盟 |
| [[02_BGP路由控制与聚合]] | 选路顺序、Preferred-Value/Local_Pref/MED/AS_Path、Next-Hop、Community、聚合参数 |
| [[03_BGP可靠性与安全特性]] | BFD、GR、Dampening、ADD-PATH、GTSM、认证与排障 |

## 做题主线

- 邻居/路由是否可传播：先看 IBGP 水平分割、RR 角色和地址族；
- 路由是否成环：EBGP 看 AS_Path，RR 看 Originator_ID/Cluster_List，联盟看 AS_CONFED；
- 路由是否最优：按 BGP 选路顺序逐项比较，不要先比 Router ID；
- 路由是否可用：最优之外还要看 Next-Hop 可达和策略。

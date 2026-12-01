# IGP 高级特性 · 831 专题总纲

> H12-831 占比 **17%**。官方范围：OSPF 快速收敛、OSPF 路由控制、OSPF 其他特性、IS-IS 高级特性。
> 前置：[[02_OSPF核心知识]]、[[03_IS-IS核心知识]]。

| 笔记 | 核心能力 |
|---|---|
| [[01_OSPF快速收敛与FRR]] | 区分拓扑/叶子变化，理解 PRC、I-SPF、智能定时器、BFD/FRR、GR/NSF/NSR |
| [[02_OSPF路由控制与FA]] | ABR/ASBR 汇总、filter-policy 与 LSA 过滤、缺省路由、FA 非零条件与选路 |
| [[03_OSPF特殊区域与NSSA转换]] | Stub/Totally/NSSA 的 LSA 与默认路由、P-bit、7 转 5、转换器选举 |
| [[04_IS-IS高级特性]] | I-SPF/PRC、Wide Metric 与兼容模式、路由渗透、分片与 TE 基础 |

## 这一模块最容易做错的四件事

1. 把“路由过滤”当成“LSA 过滤”：前者可只影响本机路由表，后者才改变数据库传播。
2. 把“FA=0”当成故障：FA 是否非零取决于接口 OSPF、Silent、网络类型等条件。
3. 把“Type 7 都能 7 转 5”当成真理：还涉及 P-bit、FA 和转换器角色，ABR 的 Type 7 默认路由不转换。
4. 把 IS-IS narrow/wide 当成单纯 Cost 大小：它还决定使用哪些 TLV，以及不同设备能否理解彼此信息。

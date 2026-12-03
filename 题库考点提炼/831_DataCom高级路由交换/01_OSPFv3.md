# 831 · OSPFv3 题库考点

> 对应题量约 70，831 第一大主题。考"和 v2 有什么不同"以及新 LSA 类型。

## 1. 与 OSPFv2 的区别（高频）
| 对比 | OSPFv2 | OSPFv3 |
|---|---|---|
| 封装 | IPv4，协议号 89 | IPv6，**Next Header = 89** |
| 发送方式 | 单播、组播、广播 | 单播、组播，**无广播**（IPv6 没有广播） |
| 邻居标识 | IP 地址 | **Router ID + Interface ID**（广播/NBMA/P2MP 都不由 IP 标识） |
| 前缀位置 | Router-LSA/Network-LSA 含 IP | **Router-LSA/Network-LSA 不含前缀**，前缀放 Intra-Area-Prefix-LSA |
| LSA 头 | — | 新增 **Flooding Scope** 字段 |
| Hello 独有字段 | — | **Interface ID** |
| Router ID | 可不配（取接口） | **必须手工配** |
| 不同前缀/网段能否建邻居 | 不能 | **能**（接口多 IPv6 地址、前缀长度不同都行） |

- `display ospfv3 peer verbose` 看得到对端 Router ID、邻居状态，**看不到**对端接口全球单播地址

## 2. LSA 类型（必背）
| LSA | 谁产生 | 作用 | 泛洪范围 |
|---|---|---|---|
| Router-LSA | **每台** | 描述拓扑 | 区域 |
| Network-LSA | **DR** | 描述广播网拓扑 | 区域 |
| Inter-Area-Prefix-LSA | ABR | 描述**区域间前缀**（≈v2 的 3 类） | 区域外；区域 0 和目标区域都有 |
| Inter-Area-Router-LSA | ABR | 描述 **ASBR**（≈v2 的 4 类） | 区域外 |
| **Link-LSA** | 每台**每条链路** | 描述 link-local 地址、IPv6 前缀、接口 ID | **仅本链路**，不出现在别的路由器 LSDB |
| **Intra-Area-Prefix-LSA** | **每台** | 描述区域内前缀 | 区域 |
| AS-External-LSA | ASBR | 外部路由 | 全 AS |
| NSSA LSA | NSSA 的 ASBR | 外部路由 | 仅 NSSA 区域内 |

- **一定会产生**：Router-LSA + Link-LSA（每台）；配了全球单播地址就有 Intra-Area-Prefix-LSA
- **Network-LSA 只有 DR 产生**，每条以太网链路一个 DR（n 条链路 n 个）
- Intra-Area-Prefix-LSA **DR 和非 DR 都产生**
- Link-LSA 数量 = 使能 OSPFv3 的接口数；其中全球单播地址数 = 接口前缀数
- Link-LSA 作用**不包括**"向链路上其他路由器通告本路由器的接口 ID"（它描述的是自己的 link-local 和前缀）

## 3. 区域类型与 LSA
| 区域 | 有 | 没有 |
|---|---|---|
| 普通 | 全部（含 AS-External） | — |
| Stub | 1、2、Link、Intra、Inter-Area-Prefix 缺省 | **Inter-Area-Router、AS-External、NSSA** |
| Totally Stub | 1、2、Link、Intra、缺省 | 明细 Inter-Area-Prefix、4、5、7 |
| NSSA | 1、2、Link、Intra、Inter-Area-Prefix、**NSSA** | Inter-Area-Router、AS-External |
| Totally NSSA | 上 + 缺省 | 同上 |

- **AS-External-LSA 只出现在普通区域**
- Stub 区域**不会**出现 Type4（Inter-Area-Router）
- 哪台路由器产 Inter-Area-Router-LSA：区域 0 的 **ABR**
- ABR 在区域 0 和区域 1 都会生成 Inter-Area-Prefix-LSA

## 4. 引入与转发
- IS-IS 引入 OSPFv3 → ASBR 产 **AS-External-LSA**，FA 字段 **0.0.0.0**；其他路由器下一跳 = **引入者的接口地址**
- 不同区域的两台同 Area 路由器 LSDB 不一定相同（区域不连续时）
- Router-LSA 推断：B 位=1 是 ABR；E 位=1 是 ASBR；可看出是否 DR、是否 Stub 区域

## 5. 常见计算题套路
- 问"R2 的 LSDB 有几条 Router-LSA" → 数区域内路由器数
- 问"几条 Link-LSA" → 数本路由器使能 OSPFv3 的接口数
- 问"接口配了几个全球单播地址" → 看 Link-LSA 的前缀数
- 问"角色" → ABR：Router-LSA 有 B 位且跨区域；ASBR：产 AS-External

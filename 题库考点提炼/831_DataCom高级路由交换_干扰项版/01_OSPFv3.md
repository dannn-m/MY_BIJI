# 831 · OSPFv3（含干扰项版）

> 与原版的区别：每个考点同时给出 ✅ 正确说法 和 ❌ 出题人在这批题里**实际用过**的干扰说法。适合多选题和"选出错误项"。
> 原版：[[831_DataCom高级路由交换/01_OSPFv3]]

## 1. 数值题：干扰项怎么设

| 考点 | ✅ 正确 | ❌ 出题人用的干扰 | 识别技巧 |
|---|---|---|---|
| IPv6 Next Header | **89** | 6（TCP）/ 17（UDP）/ 189 | 89 是 OSPF 协议号，v2 v3 一样 |
| Stub 路由器 metric | **65535** | 1 / 10 / 100 | 让流量绕行，给最大值 |
| Link-LSA 里的前缀数 | = 接口配的全球单播地址数 | 多 1 / 少 1 / 少 2 | 数 Link-LSA 的 Prefix 字段 |
| LSDB 里 Router-LSA 数 | = 区域内路由器数 | 多算 ABR / 少算自己 | 每台一个 |
| LSDB 里 Link-LSA 数 | = 本机使能 OSPFv3 的接口数 | 多算 Loopback / 少算 | 每个接口一个 |
| DR 数量 | = 以太网链路数 | 少算（漏掉某条）/ 多算 | 每条广播链路一个 |

## 2. LSA 类型：干扰项怎么设

### "区域里不存在哪种 LSA"
| 场景 | ✅ 不存在 | ❌ 干扰（其实存在） | 规律 |
|---|---|---|---|
| **NSSA** 区域 | **AS-External-LSA** | NSSA LSA / Intra-Area-Prefix / Inter-Area-Prefix | NSSA 有 7 类没 5 类 |
| Stub / Totally Stub / NSSA **都不会有** | **Type4** | Type1 / Type2 / Type3 | 4 类描述 ASBR，特殊区域没有 ASBR 通告 |
| 只在**普通区域**才有 | **AS-External-LSA** | Router / Link / Intra-Area-Prefix | 5 类只进普通区域 |

### "哪些 LSA 一定会产生"
- ✅ **Link-LSA + Router-LSA**（每台必产）
- ❌ 干扰：Network-LSA（只有 DR 产）、Intra-Area-Prefix-LSA（配了全球单播地址才产）

### "哪种只有一台路由器产生"
- ✅ **Network-LSA**（DR 产）
- ❌ 干扰：Link-LSA、Inter-Area-Prefix、Intra-Area-Prefix（每台都可能产）

### "前缀可能出现在哪种 LSA 里"
- ✅ **Inter-Area-Prefix-LSA**（区域间）+ **AS-External-LSA**（引入时）
- ❌ 干扰：Inter-Area-Router-LSA（描述 ASBR 不是前缀）、Router-LSA（不含前缀）

### Link-LSA 的作用（选"不是"）
- ✅ 选"**向链路上通告本路由器的接口 ID**"——这不是它的作用
- ❌ 干扰（这些**是**它的作用）：通告 Network-LSA 的选项 / 通告本接口 IPv6 前缀 / 通告本接口 link-local

### Router-LSA 推断
- ✅ 可推出：是 **ABR**、至少一个接口在**区域 0**、是否 **DR**、是否 **Stub 区域**、其他路由器可否经过它
- ❌ 干扰：是 **ASBR**（看 E 位，不是看 B 位）

### Inter-Area-Router-LSA 谁产生
- ✅ **区域 0 的 ABR** 产生，描述 ASBR
- ❌ 干扰：给非 ABR 路由器也安上"生成了 Inter-Area-Router-LSA"

## 3. 场景题：区域里有什么、谁有路由

### 典型拓扑：区域1 Stub / 区域2 普通 / 区域3 NSSA
| 问题 | ✅ 答案 | ❌ 干扰 | 规律 |
|---|---|---|---|
| 哪台没有缺省路由 | **NSSA 区域里的普通路由器** | Stub/Totally Stub 里的路由器 | Stub 和 Totally Stub 自动有缺省，**NSSA 没有**（除非 Totally NSSA） |
| 引入外部路由后哪台没有明细路由 | **Stub / Totally Stub 区域里的** | 普通 / NSSA 里的 | 外部路由（5 类）进不了 Stub 区域 |
| 哪台有聚合后的路由 | NSSA 的 ABR 下游 | Stub 里的 | — |
| Type7→Type5 谁做 | NSSA 中 **Router ID 最大**的 ABR | 其他 ABR / ASBR | — |

### Totally NSSA + 普通区域 + ASBR 在 NSSA 里引入
- ✅ 区域2（普通）里**没有 Type7**，**有 Type5**（转换后）
- ❌ 干扰：说区域0没有 Type4 / 没有 Type5 / 区域1没有 Type7
- 规律：**Type7 只在 NSSA 区域内**；转成 Type5 后进区域0和普通区域；Type4 由 ABR 向其他区域通告

### NSSA 引入外部路由，缺省情况
- ✅ R1（ASBR）生成 **AS-External-LSA + NSSA LSA**；NSSA 区域内**没有缺省路由**；ASBR 自己也**没有缺省**
- ❌ 干扰：说 ABR 负责 Type7→Type5（要 NSSA 中 Router ID 最大的 ABR）；说有缺省路由

### 配了 `stub no-summary` 后
- ✅ 下游 LSDB 里仍有 **Inter-Area-Prefix-LSA**（明细可能被滤，但缺省的 3 类在）
- ❌ 干扰：说某路由器路由表没路由 / 路径走错

## 4. 与 v2 的区别：干扰项怎么设
| 考点 | ✅ 正确 | ❌ 干扰 |
|---|---|---|
| 发送方式 | 单播、组播 | **广播**（IPv6 无广播） |
| 邻居标识 | **Router ID + Interface ID** | 由 IP 地址标识 |
| Router-LSA / Network-LSA | **不含** IP 前缀 | 含 IP 地址 |
| LSA 头 | 新增**泛洪范围** | — |
| Hello 独有字段 | **Interface ID** | Hello Interval / Network Mask / DR ID（这些 v2 也有） |
| 一条链路多进程 | ❌ 不支持 | 说支持（干扰项） |
| display peer verbose | 看 Router ID、状态 | 说能看对端接口全球单播（❌ 看不到） |
| Type7 扩散范围 | **仅 NSSA 区域** | 说和 Type5 类似扩散到所有 NSSA 区域（❌ 不出本区域） |
| 不同前缀长度 | **能**建邻居 | 说不能 |
| 接口两个 IPv6 地址 | 能建邻居，DR 的 Intra-Area-Prefix 含**4 个**前缀 | — |

## 5. 排障题：干扰项怎么设
**R1 学不到 R2 环回口路由**（OSPFv3 邻居已建立）
- ✅ 可能原因：R2 把环回口**通告进了另一个进程**；R2 **没在环回口上使能** OSPFv3
- ❌ 干扰（不是原因）：进程没配 Router ID（邻居都起来了说明配了）；**"没在区域 0 用 network 命令通告"——OSPFv3 根本不用 network 命令**，在接口下使能

> [!tip] 排除法提示
> OSPFv3 题里看到"network 命令"基本是错的；看到"广播"基本是错的；看到"IP 地址标识邻居"基本是错的。这三个是固定干扰。

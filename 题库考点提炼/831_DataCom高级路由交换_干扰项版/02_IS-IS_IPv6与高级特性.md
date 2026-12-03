# 831 · IS-IS IPv6 与高级特性（含干扰项版）

> ✅ 正确说法 + ❌ 出题人实际用过的干扰。原版：[[831_DataCom高级路由交换/02_IS-IS_IPv6与高级特性]]

## 1. 数值题：干扰项怎么设
| 考点 | ✅ 正确 | ❌ 干扰 | 识别技巧 |
|---|---|---|---|
| LSP 刷新间隔 | **900s** | 1200s / 3600s / 10s | 3600 是 OSPF LSA 老化；1200 是 IS-IS LSP **老化**（不是刷新） |
| narrow 开销最大值 | **63** | 16777215 / 65535 / 1023 | 16777215 是 **wide** 模式；65535 是 OSPF Stub metric |
| IPv6 NLPID | **142** | 232 / 236 / 204 | 232、236 是 TLV 编号（拿来混） |
| 多拓扑新增 TLV | **229** | 236 / 129 / 232 | 129 是 IPv4 接口地址 TLV；232/236 是 IPv6 路由 TLV |
| set-overload 重启后退出 | **600s** | 900s / 500s / 1200s | 900 是 LSP 刷新 |
| LSP Number 字段 | **1 字节**（256 分片） | 说 4 bit（16 个） | — |

## 2. IPv6 支持：干扰项怎么设
**"哪项不是为 IPv6 新增的"**
- ✅ 选"**Hello 源 IP 改为链路本地地址**"——这不是
- ❌ 干扰（这些**是**新增的）：236 号 TLV（IPv6 路由可达）、232 号 TLV（IPv6 接口地址）、发布 IPv6 路由须携带 NLPID

**"哪项新增 TLV 用于多拓扑"**
- ✅ 229
- ❌ 236 / 129 / 232（都是 IPv6 相关但不是多拓扑）

## 3. 缺省路由：干扰项怎么设
**`default-route-advertise always level-1`**
| 问题 | ✅ 正确 | ❌ 干扰 | 规律 |
|---|---|---|---|
| 谁有缺省 | **Level-1 路由器有** | Level-2 路由器 / 两级都有 / 都没有 | 命令带 level-1 只给 L1 |
| 发命令的 L1-2 自己 | **没有缺省** | 说有 | always 不要求自身有缺省 |
| 下一跳指向谁 | **发命令的那台 L1-2** | 其他 L1-2 / L2 路由器 | — |
| Ping 能通哪些 | L1 内部互通、经缺省能到 L2 | 说 L1 能 ping 通所有（❌ 要看对端回程） | — |

**"哪条命令让 L1 不生成缺省"**
- ✅ `attached-bit advertise never`
- ❌ 干扰：`attached-bit advertise always`（反而强制发）/ `import-route isis level-2 into level-1`（渗透明细，不是缺省）/ `attached-bit avoid-learning`（本端不学，不是不发）

**`always level-1` 和 `always level-2` 同时配**
- ✅ R1（L1-2）、R2（L1-2）、R3、R4 都有缺省（L1 从 R1 收，L2 从 R2 收）
- ❌ 干扰：说某台没有

## 4. 场景题：谁有路由、谁没有
| 场景 | ✅ | ❌ 干扰 |
|---|---|---|
| R4 配 `ipv6 summary 2000::/64 level-1-2`，谁**没有** 2000::/64 | 只有聚合前的明细被抑制，区域内都有聚合 | 说 R1 有明细 2000::4/128（❌ 被聚合掉了） |
| R4 配 `default-route-advertise always level-1`，谁**无**缺省 | **R3**（L2 路由器） | R1 / R2 / R5（L1 都有） |
| R4 Loopback 2000::4/128 缺省谁**没有**这条路由 | **R5**（不同区域 L1，没渗透） | R1 / R2 / R3 |
| 配 `ipv6 import-route isis level-2 into level-1` 后谁有 2000::/64 | R2 / R3 / R4 / R5 **都有** | — |
| IS-IS 引入 OSPFv3，让 R4 ping 通 2000::6 | 配 `ipv6 default-route-advertise always level-1` **或** `attached-bit advertise always`（在 R2/R3 上） | — |

## 5. 路由引入场景：FA 地址和下一跳
**R2 把 IS-IS 引入 OSPF，R1 学 Type5**
| 场景 | FA 地址 | R1 看到的下一跳 |
|---|---|---|
| R2 的 **GE0/0/1 也使能了 OSPF** | **10.0.23.253**（R2 IS-IS 侧接口地址） | 10.0.23.253 |
| R2 只在面向 R1 的接口跑 OSPF | **0.0.0.0** | 10.0.23.3（R2 的接口地址） |

- ❌ 干扰：填 R3 的地址、填 R1 自己的地址
- 规律：引入者有使能 OSPF 的接口 → FA = 引入者接口地址；否则 FA = 0.0.0.0

## 6. 判断题：出题人怎么改一个词让它变错
| 正确说法 | 出题人改成 | 答案 |
|---|---|---|
| 不同 IPv6 前缀长度**能**建邻居 | "前缀长度不同，**无法**建立" | ❌ 错 |
| LSP Number 字段是 **1 字节** | "字段长度是 **4 bit**" | ❌ 错 |
| Ping 通就能在 `display ipv6 neighbors` 看到 MAC | "Ping 通但**看不到** MAC" | ❌ 错 |
| BFD 只在 DIS 和非 DIS 之间建会话 | 原句 | ✅ 对 |
| nexthop weight 值越小优先级越高 | 原句 | ✅ 对 |
| Auto FRR 备份路径按 cost 次优 | 给错备份路径 | ❌ 错 |
| LSDB 有伪节点 LSP → 该路由器是 DIS | 原句 | ✅ 对 |
| LSP 快速扩散在路由计算前先扩散 | 原句 | ✅ 对 |
| PRC 不算节点路径，按 I-SPF 的 SPT 更新 | 原句 | ✅ 对 |

> [!tip] 排除法提示
> IS-IS 缺省路由题：先看命令带 level-1 还是 level-2，**只有带的那一级才有**，发命令的 L1-2 自己永远没有。引入 OSPF 的 FA：引入者有 OSPF 接口就填那个接口地址，没有就 0.0.0.0。

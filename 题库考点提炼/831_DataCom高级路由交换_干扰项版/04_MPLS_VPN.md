# 831 · BGP/MPLS IP VPN（含干扰项版）

> ✅ 正确 + ❌ 干扰。原版：[[831_DataCom高级路由交换/04_MPLS_VPN]]

## 1. RD 与 RT：出题人最爱互换
| 问题 | ✅ 正确 | ❌ 干扰 |
|---|---|---|
| **RD** 由哪个属性携带 | **MP_REACH_NLRI** | Extended_Communities / AS_Path / Local_Preference |
| **Export RT** 由哪个属性携带 | **Extended_Community** | AS_Path / **MP_REACH_NLRI** / Local_Preference |
| **Domain ID** 由哪个属性携带 | Extended_Community | MP_REACH_NLRI |

> [!warning] RD 和 RT 的携带属性是**互换干扰**：看到题问 RD 选 MP_REACH，问 RT 选 Extended_Community。

**RD/RT 描述题**
- ✅ 正确：RD 不标识起源、不决定加入哪个实例；RD 加在 IPv4 前解决地址冲突；VPNv4 = 96 bit，RD 占 64 bit
- ❌ 干扰（错误说法）：RT 允许**对端 PE** 删除路由 / RT 允许**对端 CE** 决定导入 / 一条 VPNv4 路由**只能含一个** RT（可以多个）
- 修改 RD 必须先去使能地址族或删实例（✅）

## 2. PE 发布 VPNv4 路由带什么
- ✅ **IPv4 前缀 + RD + Export RT + 下一跳**
- ❌ 干扰：**Import Target**（不发 Import）/ **公网标签值**（不在 Update 里）

**对端 PE 哪些 VPN 接收**：Import RT 包含本端 Export RT 的那些
- ❌ 干扰：Import RT 不匹配的 VPN

## 3. 协议分工：干扰项怎么设
| 问题 | ✅ | ❌ 干扰 |
|---|---|---|
| CE-PE 用什么协议 PE **不需**重分发 | **BGP** | IS-IS / OSPF / 静态路由 |
| PE 间传递 VPNv4 | **MP-BGP** | BGP-4 |
| PE 与 P 间交换公网标签 | **LDP** | MP-BGP |
| 撤销不可达路由 | **MP_UNREACH_NLRI** | MP_REACH_NLRI |
| CE-PE 可用 | IGP / BGP / **静态** | 说"只能 IGP 或 BGP" |
| CE 间 | **不需**建 MP-EBGP | 说需要 |

**两层标签**
- ✅ 外层 **LDP**，启用 PHP 后 Egress PE 只看到 MP-BGP 的内层标签
- ❌ 干扰（错误说法）：内外层都 LDP / 外层 MP-BGP / 内层 MP-BGP 且 CE 间通过 Update 传

**MCE 与 PE 跑 OSPF**
- ❌ "缺省 MCE 不算 Type5 只算 Type3"——错（缺省**都算**）

**SAFI**：IPv4 单播 = 1，IPv6 单播 = **1**（AFI 不同），VPNv4 = 128

## 4. Hub-Spoke：干扰项怎么设
| 问题 | ✅ | ❌ 干扰 |
|---|---|---|
| Hub-PE 必配命令 | `[Hub-PE-bgp-**VPN_out**] peer allow-as-loop` | 配在 VPN_in 视图 / 用 `soo` 命令 |
| Hub-PE 与 Hub-CE 部署 | **EBGP** | 说 IGP（Spoke 侧才是干扰） |
| Hub-PE 转给 Spoke PE2 时 AS_Path | **为空**（AS 号替换） | 100 / 65001,100 / 65001,100,65002 |
| Hub-PE 允许本地 AS 重复 | ✅ 手工配置 | — |

**Hub-Spoke RT 规划**
- ✅ PE1/PE2（Spoke）VPN1：IRT=100:1, ERT=200:1；PE3（Hub）VPN_in：IRT=200:1 / VPN_out：ERT=100:1
- ❌ 干扰：全部设成一样 / Hub 的 in 和 out 反 / Hub 只用单实例

## 5. RT 规划场景题
**Site1、Site2 都能与 Site3 互访**
- ✅ 三种都对：① 三方全 100:1 ② PE1 100:1 / PE2 200:1 / PE3 同时含 100:1 和 200:1 ③ PE1 IRT 100:1 ERT 200:1 / PE2 IRT 100:1 ERT 200:1 / PE3 IRT 200:1 ERT 100:1
- ❌ 干扰：PE1 ERT 200:1 / PE2 IRT 200:1 ERT 100:1 / PE3 IRT 100:1 ERT 200:1（PE2 的 100:1 没人导）

**删多余 RT 不影响连通**
- ✅ 删 Import 3:1 / 删 Export 2:3 / 删 Export 1:3（没人用的）
- ❌ 干扰：删 Import 1:3（有人导，删了断）

**总部与分支研发区互访**：两 VPN 的 ERT 和 IRT 都设相同；**隔离**：RT 值不重叠
- ❌ 干扰：说"地址重叠无法隔离"（RD 就是解决这个的）/ 说"互访要把 RD 设相同"（RD 解决冲突，互通靠 RT）

## 6. Sham Link：干扰项怎么设
- ❌ 错误说法：在**普通 OSPF 进程**配（应在 **VPN 实例的 OSPF 进程**）/ 让流量优先走 Backdoor（是让 VPN 流量优先走 MPLS）/ LSA 转成 Type3（转成 **Type5**）
- ✅ 正确：配置时需指定链路**源/目 IP**

## 7. PE 转发与接口绑定
**PE1 收到 VPN 流量后**
- ✅ 接口绑了 VPN1 实例 / 查 VPN1 实例转发表获 Tunnel ID / 外层用 VPNv4 Next_Hop 对应的 **LDP** 标签 / 内层按 Tunnel ID 查私网标签压入
- ❌ 干扰：说外层用 MP-BGP 标签 / 不查 VRF 直接查全局表

**接口绑 VPN 实例且 IP 不变**
- ✅ `ip binding vpn-instance` 后**需重新配接口 IP**（绑实例会清掉 IP）
- ❌ 干扰：还需绑 RD / 还需绑 RT / 直接即可

## 8. CE 多归属防环
- ✅ PE 使能 AS 号替换 + `peer soo` 配置 SOO
- ✅ Type5 环路用 **route-tag**（PE3 收到 Tag 与本地相同则忽略）
- ❌ 干扰：用 dn-bit 防 Type5（那是防 Type3 的）

> [!tip] 排除法提示
> VPN 题固定干扰：**RD ↔ RT 携带属性互换**、**LDP ↔ MP-BGP 分工互换**、**MP_REACH ↔ MP_UNREACH 互换**、**Import RT 不会出现在发布报文里**、**CE-PE 还能跑静态**、**Hub-PE 配 allow-as-loop 在 VPN_out**。

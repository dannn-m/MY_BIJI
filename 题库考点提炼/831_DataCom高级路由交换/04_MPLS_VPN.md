# 831 · BGP/MPLS IP VPN 题库考点

> 对应题量约 30。RD/RT、Hub-Spoke、Sham Link、防环是重点。

## 1. RD 与 RT
| 项目 | RD | RT |
|---|---|---|
| 长度 | **64 bit** | — |
| 作用 | 加在 IPv4 前缀前，**解决地址重叠** | 控制 VPN 路由**导入/导出** |
| 携带属性 | **MP_REACH_NLRI** | **Extended_Community** |
| 谁决定 | 本端 PE 配 | **对端 PE** 按 Import RT 决定是否接收（不是 CE） |

- VPNv4 地址 = RD(64) + IPv4(32) = **96 bit**
- RD **不**标识路由起源，**不**决定路由加入哪个 VPN 表
- PE 发 VPNv4 路由带：**IPv4 前缀 + RD + Export RT + 下一跳**
- 修改 RD 必须先**去使能地址族或删除 VPN 实例**
- 接口绑 VPN 实例：`ip binding vpn-instance`（需先删接口 IP 再绑再配）

## 2. 协议分工
- PE ↔ PE：**MP-BGP**（MP_REACH_NLRI 通告、MP_UNREACH_NLRI 撤销）
- PE ↔ P：**LDP** 交换公网标签（不是 MP-BGP）
- 两层标签：**外层 LDP**（公网隧道），**内层 MP-BGP**（私网标签）
- CE ↔ PE：**IGP、BGP、静态**都可以；运行 **BGP** 时 PE **不需**重分发
- Domain ID 放在 **Extended Community**（不在 MP_REACH_NLRI）
- SAFI：IPv4 = 1，IPv6 = 2，**VPNv4 = 128**
- CE 之间**不需要**建 MP-EBGP
- MCE 与 PE 跑 OSPF：PE 把 BGP 引入 OSPF，同域产 **Type3**，跨域产 **Type5**

## 3. PE 转发流程
1. 收包的接口**绑定 VPN 实例**
2. 查 VPN 实例的 **VRF 路由表**，获取 **Tunnel ID**（私网下一跳）
3. 用 VPNv4 Next_Hop 对应的 **LDP LSP** 作外层隧道
4. 用 MP-BGP 学到的**私网标签**作内层

## 4. Hub-Spoke
- Hub-PE 上必须配 `peer x.x.x.x allow-as-loop`（Hub-PE 收到的路由带本地 AS，需允许重复）
- Hub-PE 的 **VRF_in 和 VRF_out 用不同 RT**（Hub 站点进和出分开）
- Hub-PE 与 Hub-CE 之间部署 **EBGP**（说"IGP"是错的）
- Spoke-PE 发给 Hub-PE 的路由，Hub-PE 转给其他 Spoke 时 **AS_Path 为空**（AS 号替换）
- 缺省：Spoke 之间流量经 Hub 中转（集中管控）

## 5. Sham Link（后门链路）
- 在两台 PE 的 **VPN 实例 OSPF 进程**中建一条**区域 0** 的虚拟链路（不是普通 OSPF 进程）
- 使后门链路变成备份
- 在 Sham Link 上泛洪的 LSA 转成 **Type5**（域外），防止后门 IGP 路由优于 MPLS 路径

## 6. CE 多归属防环
| 场景 | 机制 |
|---|---|
| PE 与 CE EBGP，CE 多归属 | **SOO（Site of Origin）**；PE 使能 **AS 号替换** |
| CE 双归属 OSPF，Type5 环路 | PE 配 **route-tag**，收到同 Tag 的 LSA 不计算 |
| Type3 环路 | `dn-bit-set disable`（**不能**防 Type5） |

- RT 规划：想互通的站点 Import RT 要包含对方的 Export RT；隔离则不重叠

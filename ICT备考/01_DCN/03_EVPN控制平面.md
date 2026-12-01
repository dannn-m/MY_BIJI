# EVPN 控制平面（⭐⭐⭐⭐）

> 📌 考纲位置：数据中心网络关键技术
> 考法：**EVPN 与 VXLAN 的分工判断、Type 2/3/5 路由配对（必背）、EVPN 为什么能减少泛洪、MP-BGP 承载、ARP 抑制/本地转发**。

---

## 1. 没有控制平面的 VXLAN 有什么毛病（先立问题）

早期 VXLAN（RFC 7348）**只定义数据平面封装，没有控制平面**。VTEP 要知道两件事只能靠泛洪：

| 要知道什么 | 只能怎么办 | 代价 |
|---|---|---|
| "我的 VNI 里还有哪些远端 VTEP？" | 静态配 / 组播泛洪 | 隧道信息人工维护 |
| "远端 VM 的 MAC 在哪台 VTEP？" | **数据平面洪泛学习（仿照交换机）** | BUM 泛洪全 Underlay；VM 一迁移全网重学 |

> 类比：没有 EVPN 的 VXLAN = 一栋楼只靠"挨家挨户敲门喊话"找人和传话（泛洪）；EVPN = 给楼里装了**物业广播电台**（BGP），谁是住户、住几号楼、新搬来/搬走，电台一播全知道。

## 2. EVPN 是什么、VXLAN 是什么（分工判断题）

- **EVPN = 控制平面**：基于 **MP-BGP（地址族 L2VPN EVPN）**，在 VTEP 之间**通告 MAC/IP 可达性、VTEP 成员关系、子网路由**；
- **VXLAN = 数据平面**：负责**封装转发**（MAC-in-UDP）。

> 判断题口径：**"EVPN 负责封装转发" ❌（那是 VXLAN）；"VXLAN 负责学习 MAC" 在 EVPN 场景下 ❌（控制平面学，数据平面只转发）**。二者合起来叫 EVPN VXLAN（华为 CloudFabric 标准方案）。

## 3. 三种核心路由类型（配对题之王，必须一眼认）

| Type | 名称 | 谁发 | 通告什么 | 解决什么问题 |
|---|---|---|---|---|
| **Type 2** | MAC/IP Advertisement Route | 各 VTEP | **MAC 地址（+可选 IP/MAC，即 ARP 信息）→ 我这** | 替代数据平面洪泛学习 MAC；**MAC/IP 通告双合一** |
| **Type 3** | Inclusive Multicast Ethernet Tag（IMET） | 各 VTEP | **我在 VNI X 里 + 我的 VTEP IP（源）** | 互相发现成员 → **自动建隧道 + 头端复制列表** |
| **Type 5** | IP Prefix Route | VTEP（多为 L3 VNI 网关） | **IP 前缀/子网路由 → 我这** | 三层子网路由（跨 VNI 路由、外部路由进 EVPN） |

记法（钩子）：
- **Type 2 = 人（MAC）在哪**；**Type 3 = 电台（VTEP）名单**；**Type 5 = 网段路牌**。
- 顺序有讲究：先 Type 3 互相认识（建隧道），再 Type 2 播 MAC，跨子网靠 Type 5。

补充（考纲边缘，见过就不怕）：
- Type 1（Ethernet Auto-Discovery，以太 A-D）：**多归属/全活场景**通告冗余接口（M-LAG/EVPN 多归属，华为 CE 常用于快速收敛）；
- Type 4（ES Route，Ethernet Segment）：多归属场景通告**同一 ES（链路冗余组）成员**，选 DF（指定转发者）。

## 4. EVPN 怎么减少泛洪（机制级答案，简答级必背）

| 传统 VXLAN 泛洪源 | EVPN 解法 |
|---|---|
| 首次通信 ARP：广播找网关/对端 MAC | **Type 2 已带 MAC+IP**，本地 VTEP 可**代答 ARP（ARP 抑制/代理）**，广播不出 Leaf |
| 未知单播：不知道 MAC 在哪 | Type 2 事先通告，MAC 可达性已知，**未知单播几乎消失** |
| BUM 兜底（真广播流量） | 隧道头端复制列表来自 Type 3（比组播/洪泛精确），且**只发到"该 VNI 有需要"的 VTEP** |
| VM 迁移 | 新 VTEP 立刻发 Type 2（MAC 撤销/重通告），**控制平面收敛**（BGP 秒级），不是靠流量重学 |

> 📌 高频单选："EVPN 减少泛洪的核心手段"→ **用 BGP 控制平面预先通告 MAC/IP（Type2）+ ARP 本地代答 + 头端复制精确列表（Type3）**。

## 5. 两类 VNI（进阶概念，考过一次就赚）

| | L2 VNI（二层） | L3 VNI（三层） |
|---|---|---|
| 对应 | 一个租户的二层域（同子网） | 一个租户的**三层路由域（VRF）** |
| 承载路由 | Type 2（MAC） | Type 5（前缀）+ Type 2（MAC/IP 主机路由） |
| VTEP 行为 | 同 VNI 二层互通 | 跨 L2 VNI 路由经 **L3 VNI（VRF）封装** |

> 分布式网关：同子网走 L2 VNI，跨子网在 Leaf 的 VBDIF/VRF 里查 Type 5 路由封装进**对端的 L3 VNI**——这就是 [[02_VXLAN原理]] 场景 B 的控制面细节。

## 6. MP-BGP 承载细节（判断题）

- EVPN 路由跑在 **BGP（MP-BGP，EVPN 地址族）**上：可 EBGP 直连、可 IBGP+RR；
- 数据中心常用 **IBGP + RR（路由反射器）**：Leaf 只与 RR 建 BGP，全互联需求消除——与 [[01_BGP_RR与联盟]] 同一套机制；
- **控制平面与转发平面分离**（SDN 三大特征之一）：BGP（知识）与 VXLAN（行动）分离，知识可用于集中控制器。

## 7. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| EVPN 负责封装转发 | ❌ | **VXLAN 封装转发**；EVPN 是控制平面（BGP 通告） |
| VXLAN 在 EVPN 场景仍靠洪泛学 MAC | ❌ | Type 2 控制面学，数据面只转发 |
| Type 3 用于通告 MAC | ❌ | **VTEP 成员/源发现（IMET）**；MAC 是 Type 2 |
| Type 5 通告主机 MAC | ❌ | **IP 前缀路由**；主机 MAC 是 Type 2 |
| Type 2 只带 MAC 不带 IP | ❌ | 可同时带 MAC+IP（ARP 信息，支撑代答） |
| EVPN 依赖 Underlay 组播 | ❌ | 头端复制（Type 3 列表）即可 |
| VM 迁移后靠流量洪泛重学 | ❌ | Type 2 通告撤销/重发布，控制面收敛 |
| EVPN 跑在 OSPF 上 | ❌ | **BGP（EVPN 地址族）** |

## 经典题目

**1.【单选】EVPN 与 VXLAN 的分工是？**
A. 都做控制面 B. EVPN 控制平面（BGP 通告），VXLAN 数据平面（封装转发）C. EVPN 封装，VXLAN 通告 D. 都做转发
> **B**。分工判断题的母题。

**2.【单选】EVPN Type 2 路由的作用是？**
A. 通告 VTEP 成员 B. 通告 MAC/IP 可达性 C. 通告子网前缀 D. 通告 ES
> **B**。MAC/IP Advertisement——洪泛学习的替代者。

**3.【单选】VTEP 间自动发现彼此并建立头端复制列表，依靠？**
A. Type 2 B. Type 3（IMET）C. Type 5 D. ARP
> **B**。"哪些 VTEP 在这个 VNI 里"→Type 3。

**4.【单选】EVPN 中承载三层子网路由的是？**
A. Type 2 B. Type 3 C. Type 5 D. Type 4
> **C**。IP Prefix Route，跨子网/外部路由。

**5.【单选】EVPN 减少数据中心 ARP 泛洪的核心机制是？**
A. 加大 ARP 超时 B. Type 2 携带 MAC+IP，本地 VTEP 代答 ARP C. 禁用 ARP D. 全网静态 ARP
> **B**。本地代答，广播不出 Leaf。

**6.【单选】VM 从 Leaf1 迁移到 Leaf2，EVPN 网络的收敛方式是？**
A. 等流量洪泛重学 B. Leaf2 发 Type 2 通告（撤销旧/发布新），BGP 控制面收敛 C. 重启 VTEP D. 手工改表
> **B**。控制平面路由更新，秒级全网知晓。

**7.【单选】Leaf 只与 RR 建立 BGP 会话即可学习全网 EVPN 路由，这利用了 BGP 的？**
A. 水平分割 B. 路由反射器机制 C. MED D. 团体属性
> **B**。RR 反射 IBGP 路由，消除全互联。

**8.【判断】Type 3 路由使 VTEP 摆脱了对 Underlay 组播的依赖。**
> **✅**。头端复制列表来自 Type 3 单播复制，不需要 PIM。

**9.【单选】EVPN 地址族运行于？**
A. OSPF 扩展 B. MP-BGP（L2VPN EVPN 地址族）C. IS-IS D. 静态
> **B**。MP-BGP 的 EVPN 地址族（AF 25/SAFI 70 级别了解即可）。

**10.【多选】以下哪些属于 EVPN 相对纯 VXLAN（无控制面）的优势？**
A. 消除数据面洪泛学习 B. 精确头端复制列表 C. VM 迁移控制面快速收敛 D. 取消 Underlay IP 路由
> **ABC**。Underlay 路由仍必须有（D 错）。

**11.【单选】Type 1 / Type 4 路由的主要用途是？**
A. 普通 MAC 通告 B. 多归属/全活（EVPN 多宿主、M-LAG 场景）C. 外部路由 D. MTU 协商
> **B**。ES/DF 选举、全活冗余接口通告——M-LAG 与 EVPN 结合场景。

**12.【单选】同子网（L2 VNI）与跨子网（L3 VNI）流量分别对应？**
A. 都封装 L2 VNI B. 同子网封装 L2 VNI；跨子网经 VRF 封装 L3 VNI（Type5 路由）C. 都 L3 D. 无 VNI
> **B**。分布式网关的两次封装选择。

---
> 关联：封装与网关模式见 [[02_VXLAN原理]]；BGP RR 机制见 [[01_BGP_RR与联盟]]；双活 Leaf 见 [[04_M-LAG与堆叠]]；Underlay 支撑见 [[06_Underlay网络设计]]。

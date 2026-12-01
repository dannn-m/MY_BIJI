# VXLAN 原理（DCN 核心中的核心，⭐⭐⭐⭐⭐）

> 📌 考纲位置：数据中心网络关键技术（最核心的一个）
> 考法：**VNI/VTEP 概念、封装字段计算（外层/内层长度、端口）、三类网关模式对比、BUM 报文头端复制流程、同 VNI/跨 VNI 转发判断、MTU**。

---

## 1. 是什么（先一句话）

VXLAN（Virtual eXtensible LAN）是 **Overlay 网络虚拟化技术**：用 **MAC-in-UDP 封装**，在三层 IP 网（Underlay）之上"架空"出一个虚拟大二层，使不同物理机房的 VM 如同在同一局域网。

> 类比：Underlay 是"城市道路网"（真实存在），VXLAN 是"同城快递体系"——不管你住哪个区，包裹（原始以太帧）装进统一快递箱（UDP 封装），按收发站点（VTEP）中转，收件人感觉和邻居寄件一样。

## 2. 为什么需要（四大痛点→四大解法，必背对应表）

| 痛点 | 传统网络的具体困境 | VXLAN 解法 |
|---|---|---|
| **VLAN 容量不够** | 12bit VLAN ID 只有 **4094** 个可用，云机房租户动辄上万 | **24bit VNI ≈ 1600 万** 个虚拟网络 |
| **虚拟机迁移受限** | 二层域被物理边界切碎，VM 迁移后 IP 不变但二层不通 | 大二层跨 DC 打通，VM 无感迁移（迁移前后 **MAC/IP 不变**） |
| **物理网络抖动影响虚拟网络** | TOR 上下行不对称链路（发夹流量）破坏哈希、产生环路风险 | Underlay 走 ECMP，**4/6 元组哈希**（外层）天然负载均衡 |
| **多租户隔离** | VLAN+MAC 全局唯一性难保证 | 租户 = VNI，不同 VNI 二层隔离 |

> 📌 "发夹流量（North-South hairpin）"：同 TOR 下两 VM 经网关绕行——VXLAN 的分布式网关直接在 TOR 解析，消除绕行。

## 3. 四个核心角色（概念配对题）

| 角色 | 是什么 | 关键细节 |
|---|---|---|
| **VTEP**（VXLAN Tunnel EndPoint） | 隧道端点，负责封装/解封装 | 用 **Loopback 地址**标识（32 位主机路由，稳定+ECMP）；Leaf/SW/vSwitch 都可当 |
| **VNI**（VXLAN Network Identifier） | 24bit 虚拟网络 ID | **一个 VNI=一个租户的虚拟二层域**；与 VLAN 映射（1:1 或 N:1） |
| **VXLAN 隧道** | VTEP 对之间的无状态隧道 | Underlay 可达即可建；不是逐流，只是封装路径 |
| **VXLAN 网关** | 跨 VNI / VXLAN↔非 VXLAN 的转换点 | 三类网关见 §5 |

## 4. 报文格式与封装（计算题来源）

```
外层 Ethernet | 外层 IP（源=发端 VTEP，目的=收端 VTEP）
  | 外层 UDP（目的端口 4789，标准）| VXLAN 头（8字节：Flags + VNI 24bit + 保留）
    | 原始二层帧（Inner Ethernet + Inner MAC frame + payload）
```

必算细节：
- VXLAN 头固定 **8 字节**，VNI 占 24bit；
- **UDP 目的端口 4789**（华为默认；早期间接标识）；UDP 源端口 = **内层流哈希**（让 Underlay ECMP 按流分担）——高频单选：源端口为何可变？**为了逐流哈希**；
- 整体开销 = 外层 14+20+8+8 = **50 字节**（不带 VLAN）→ **Underlay MTU 至少 1600**（普通 1500+50+余量）——MTU 计算必考；
- VTEP 解封装按"外层目的 IP=自己"截获，不查 MAC 表先查 VNI 映射。

## 5. 三类网关模式（最重对比题）

| | 二层网关（L2 Gateway） | 三层网关-集中式 | **三层网关-分布式（主流）** |
|---|---|---|---|
| 谁 负责跨 VNI 路由 | 只做同 VNI 洪泛转发，不路由 | **一个集中网关 VTEP** 处理所有跨子网流量 | **每个 VTEP 都有同一段 VBDIF/网关 MAC+IP**（任播网关） |
| 延迟 | — | 绕行集中点（发夹流量回来了） | 就近路由，无绕行 |
| 扩展性 | — | 集中点瓶颈/故障域 | 好 |
| VM 迁移 | — | 网关 MAC 不随迁，**南北向 ARP 重学** | **任播 MAC 全网一致，迁移零重学**（核心考点！） |
| 典型位置 | Hybrid/二层互通场景 | 小规模/过渡 | 云 DC 标配（所有 Leaf 都是网关） |

> 📌 分布式网关的 "Anycast Gateway"（同 MAC 同 IP 部署在每个 VTEP）：VM 迁移到任何一台 Leaf，网关跟着"无处不在"——**为什么分布式网关下迁移快**标准答案就是这个。

## 6. BUM 报文处理（头端复制，流程必考）

BUM = Broadcast / Unknown-unicast / Multicast（泛洪三部曲）。VXLAN 处理方式三种：

| 方式 | 机制 | 场景 |
|---|---|---|
| **头端复制（Head-End Replication）** | 入口 VTEP 查"该 VNI 的远端 VTEP 列表"（EVPN Type3 学的），**逐份复制封装、单播发给每个远端** | 无组播 Underlay，主流方案 |
| 组播复制 | Underlay 组播树一份复制 | 传统，需要 PIM，云上少用 |
| 静态复制 | 手工配置远端列表 | 无 EVPN 的小网络 |

头端复制流程（给步骤排序题）：
```
① VM 发广播/未知单播帧 → 本地 VTEP 收到
② 查 VNI 对应的远端 VTEP 列表（EVPN Type3 / 静态）
③ 复制 N 份，每份外层目的 IP = 一个远端 VTEP，源端口按内层流哈希
④ 远端 VTEP 解封装，在其 VNI 的本地洪泛（Access 口同 VLAN 洪泛）
⑤ 未知单播若有回包/ARP 应答，则各自学习 MAC（Type2 通告）
```

## 7. 转发场景判断（大题模板，两种必须会推）

### 场景 A：同 VNI、同子网（二层）
```
VM-A (Leaf1) → VM-B (Leaf2)，同一 VNI 10000
① Leaf1 查"VNI 10000 + 目的 MAC"表项 → 命中远端 VTEP Leaf2
② 封装：外层 IP Leaf1→Leaf2，VNI=10000，内层帧原封不动
③ Leaf2 解封装 → 查本地 VNI 10000 的 MAC 表 → 交付 VM-B
```

### 场景 B：跨 VNI / 跨子网（三层，分布式网关）
```
VM-A (VNI 10000, 10.1.1.10/24) → VM-C (VNI 20000, 10.2.2.20/24)
① VM-A 判断目的不在本网段 → ARP 网关（任播 MAC）
② Leaf1 网关（VBDIF10）收到 → 查路由表（EVPN Type5 学的 10.2.2.0/24 → Leaf2）
③ Leaf1 内层重写：源 MAC=网关 MAC（本 Leaf 的），目的 MAC=VM-C MAC；封装 VNI=20000 发给 Leaf2
④ Leaf2 解封装交付 VM-C
```
> ⚠️ 推断要点（单选陷阱）：跨子网时**内层源 MAC 已被网关改写**（每跳 Leaf 网关都重写），但**内层 IP 始终不变**（VM-A→VM-C 端到端）——"VXLAN 三层转发改的是 MAC 不改 IP"。

## 8. 与 VLAN 对比表（概念题收官）

| | VLAN | VXLAN |
|---|---|---|
| 标识 | 12bit（4094） | **24bit VNI（1600 万）** |
| 封装 | 802.1Q tag（4B） | MAC-in-UDP（50B 开销） |
| 二层范围 | 物理二层域 | 跨三层网的大二层 |
| 依赖 Underlay | 无 | IP 可达 + MTU ≥1600 |
| 学习方式 | 数据平面洪泛学习 | **EVPN 控制平面**（BGP 通告 MAC/IP） |

## 9. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| VNI 12bit | ❌ | 24bit（≈1600 万）；VLAN 才是 12bit |
| VXLAN 封装是 MAC-in-MPLS | ❌ | **MAC-in-UDP** |
| UDP 目的端口固定、源端口也固定 | ❌ | **源端口按流哈希**（为 ECMP），目的端口 4789 固定 |
| VXLAN 隧道是有状态的逐流隧道 | ❌ | 无状态封装路径，Underlay 可达即可 |
| 跨 VNI 三层转发时内层 IP 被改写 | ❌ | 改 MAC 不改 IP |
| 分布式网关下 VM 迁移需全网重学 ARP | ❌ | 任播网关 MAC/IP 全网一致，零重学 |
| 头端复制需要 Underlay 支持 PIM 组播 | ❌ | 组播复制才需要；头端复制是**单播**多份 |
| VXLAN 解决了 VLAN 数量不足并支持 VM 跨 DC 迁移 | ✅ | 两大根本动机 |
| VXLAN 网关只能集中部署 | ❌ | 分布式是主流 |

## 经典题目

**1.【单选】VXLAN 的 VNI 位宽与其约等于的可用数量是？**
A. 12bit / 4094 B. 16bit / 65534 C. **24bit / 约 1600 万** D. 32bit / 42 亿
> **C**。24bit = 16,777,216。

**2.【单选】VXLAN 报文外层 UDP 的目的端口与源端口设计是？**
A. 都固定 4789 B. 目的固定 4789，源按流哈希可变 C. 都可变 D. 源固定 4789
> **B**。源端口可变是为了 Underlay ECMP 逐流负载分担。

**3.【单选】不含 VLAN，VXLAN 每帧新增开销约多少字节？Underlay MTU 至少多少？**
A. 4B / 1504 B. 30B / 1550 C. 50B / 1600 D. 14B / 1520
> **C**。外层 Eth14 + IP20 + UDP8 + VXLAN头8 = 50；建议 1600。

**4.【单选】VM 跨子网通信（分布式网关），内层帧的地址变化是？**
A. IP 与 MAC 都不变 B. MAC 逐跳被网关改写，IP 不变 C. IP 逐跳改写，MAC 不变 D. 都变
> **B**。网关做三层转发重写 MAC；IP 端到端不变。

**5.【单选】头端复制中入口 VTEP 获取"远端 VTEP 列表"的典型来源是？**
A. ARP B. EVPN Type 3（IMET 路由）C. DHCP D. 静态 only
> **B**。EVPN Type 3 通告"我在哪些 VNI"（IMET），动态建隧道+复制列表。

**6.【单选】"虚拟机迁移前后 MAC/IP 不变"依赖的 VXLAN 特性是？**
A. 大二层互通 + 分布式任播网关 B. VLAN 聚合 C. MSTP 负载分担 D. NAT
> **A**。迁移的本质：新位置 VTEP 同 VNI 即可达，网关任播免重学。

**7.【单选】VTEP 通常用哪类地址标识，原因不包括？**
A. Loopback 主机地址（32 位稳定）B. 支持 ECMP 多路径 C. 与物理接口故障解耦 D. 为了节省 IP
> **D**。用 Loopback 是稳定性+ECMP，不是为了省地址。

**8.【单选】BUM 报文的三种含义是？**
A. Broadcast/Unicast/Multicast B. Broadcast/Unknown-unicast/Multicast C. Broadcast/UDP/Multicast D. Bridge/Unicast/MAC
> **B**。广播+未知单播+组播，泛洪三件套。

**9.【单选】同 VNI 内 VM-A→VM-B（不同 VTEP），VXLAN 报文的 VNI 与内层帧是？**
A. VNI=该租户 VNI，内层帧保持原样 B. VNI 变为 0 C. 内层帧剥 VLAN 后重打 VNI D. 内层 MAC 改写为 VTEP
> **A**。二层转发封装原样，VNI 标识租户域。

**10.【判断】VXLAN 用数据平面洪泛学习 MAC（同传统交换）。**
> **❌**。主流用 EVPN 控制平面通告 MAC/IP（Type2），洪泛只处理 BUM 兜底——这正是 EVPN 存在的意义（见 [[03_EVPN控制平面]]）。

**11.【单选】云数据中心选分布式网关而非集中式的最重要原因是？**
A. 配置少 B. 就近三层转发无绕行 + 迁移免重学 C. 兼容 STP D. 省 VNI
> **B**。发夹绕行与集中瓶颈是集中式两大死穴。

**12.【单选】VXLAN 对 Underlay 的核心要求不包括？**
A. IP 可达性（VTEP 间路由）B. MTU≥1600 C. ECMP（推荐）D. 支持 802.1Q
> **D**。Underlay 是纯三层，不关心 VLAN tag（那是 Overlay/接入侧的事）。

---
> 关联：VTEP 间路由与 MTU/BFD 见 [[06_Underlay网络设计]]；远端 VTEP/MAC 学习信令见 [[03_EVPN控制平面]]；跨设备双活网关见 [[04_M-LAG与堆叠]]。

# Underlay 网络设计（VXLAN 的地基）

> 📌 考纲位置：数据中心网络规划设计（HCIP-Datacom / 数据中心方向考点）
> 考法：Underlay 路由协议选择、VTEP Loopback/可达性、MTU 规划、ECMP 利用、Underlay vs Overlay 职责判断题。
> 前置：先学 [[01_数据中心架构演进]] 第 6 节的 Underlay/Overlay 概念，本篇把它展开成"怎么设计"。

---

## 1. 为什么单写一篇：Underlay 是 VXLAN 的地基

[[02_VXLAN原理]] 里反复强调"VXLAN 隧道依赖 Underlay 三层可达"。但 Underlay 到底怎么建、跑什么协议、要注意什么——这就是本篇要回答的。

一句话记住两者关系：
- **Underlay（底层）**：物理网络 + 三层路由，唯一职责是"让所有 VTEP 的 IP 能互通"
- **Overlay（叠加层）**：在 Underlay 之上用 VXLAN 画出来的虚拟二层/三层网络，跑租户业务

> 类比：Underlay 是城市的公路网（保证任意两个快递站之间能开车到达）；Overlay 是跑在公路上的快递专线（收发双方只关心专线两端，不关心走哪条路）。**公路修不好，专线再漂亮也跑不起来**。

## 2. Underlay 设计的核心目标（必背）

| 目标 | 为什么 | 怎么实现 |
|---|---|---|
| **VTEP 之间 IP 可达** | VXLAN 隧道的外层 IP 就是 VTEP 地址，必须三层通 | 路由协议打通 Loopback 地址 |
| **高可靠** | 底层断一条链路，隧道不能全断 | 双上行 + ECMP + 快速收敛 |
| **充分利用带宽** | 不能像 STP 那样阻塞链路 | 三层 ECMP，所有等价路径都用 |
| **足够大的 MTU** | VXLAN 封装多约 50 字节，MTU 小了要分片/丢包 | Underlay 链路 MTU ≥ 1600 |

## 3. 关键设计点逐个讲

### 3.1 VTEP 用 Loopback 地址（必考）

- VXLAN 隧道端点用设备的 **Loopback 口地址**（不是物理口地址）
- **为什么**：物理口 down 了隧道就断；Loopback 是逻辑口，只要设备活着就一直是 up 的，隧道更稳定
- 通常每台 Leaf 一个 Loopback 作为 VTEP 地址，通过 Underlay 路由让各 Leaf 的 Loopback 互相可达

> 📌 判断题："VTEP 地址建议使用物理接口地址以获得更好稳定性" → **❌**，应该用 Loopback。

### 3.2 路由协议怎么选（对比题）

Underlay 跑三层路由协议，常见选择：

| 协议 | 特点 | 适用 |
|---|---|---|
| **OSPF** | 配置简单、收敛快、中小规模够用 | 中小数据中心 |
| **IS-IS** | 扩展性好、大规模稳定 | 大型数据中心（运营商/大厂偏好） |
| **BGP** | 策略灵活、可扩展最强 | 超大规模 / 多 DC / 与 EVPN 统一 |

- 📌 考点：**Underlay 常用 OSPF/IS-IS/BGP 这类 IGP/EGP；Overlay 的控制面用 BGP EVPN**。别混：Underlay 路由是为了 VTEP 可达，EVPN 是传递租户主机信息。
- 呼应 [[03_EVPN控制平面]]：BGP EVPN 既做 Overlay 控制面，也可同时充当 Underlay 路由协议，实现"一张协议打通"。

### 3.3 ECMP：把 STP 浪费的链路用起来

- 三层 Underlay 里，到同一目的有多条等价路径时，用 **ECMP（等价多路径）** 同时转发
- 这正呼应 [[01_数据中心架构演进]] 里 Spine-Leaf  why：Spine-Leaf + ECMP = 所有上行走满、无阻塞
- 📌 判断题："VXLAN Overlay 依赖 Underlay ECMP 实现多路径负载" ✅

### 3.4 MTU 规划（高频陷阱）

- VXLAN 封装 = 外层以太头(14) + 外层 IP(20) + 外层 UDP(8) + VXLAN 头(8) + 内层帧 ≈ 多出约 **50 字节**
- 若 Underlay MTU 保持 1500，封装后超限 → 分片或丢弃
- **解决**：整条 Underlay 路径 MTU 统一调大到 **≥1600**（华为常配 1600/9000 巨型帧）

> 📌 单选："VXLAN 组网中 Underlay 链路 MTU 应如何设置？" → **调大到能容纳封装开销（≥1600）**。

### 3.5 快速收敛与高可靠

- Underlay 故障收敛要快，否则隧道长时间中断影响业务
- 手段：**BFD** 快速检测 + 路由快速重收敛 + 链路聚合
- （名词级：BFD 是毫秒级故障检测技术，常和路由/VRRP 联动加速切换）

## 4. Underlay vs Overlay 职责对比（背这张）

| 维度 | Underlay | Overlay |
|---|---|---|
| 承载 | 物理网络 + 三层路由 | VXLAN 隧道（虚拟网络） |
| 看点 | VTEP IP 是否可达、链路是否通 | VNI/BD、租户隔离、主机 MAC/IP |
| 协议 | OSPF/IS-IS/BGP + BFD | VXLAN(数据面) + EVPN(控制面) |
| 关注点 | MTU、ECMP、收敛速度 | 网关位置、BUM 处理、路由类型 |
| 服务对象 | 网络本身（地基） | 租户业务（房子） |

> 📌 最高频判断："EVPN 属于 Underlay 路由协议" → **❌**，EVPN 是 Overlay 的控制面。

## 5. 规划设计流程（可能以"选出正确步骤顺序"的单选出现）

1. 确定 **Underlay 拓扑**（Spine-Leaf）与 IP 地址规划
2. 配置 **Loopback 作为 VTEP**，跑 IGP/BGP 打通 Loopback 可达
3. 调整全网 **MTU ≥ 1600**，部署 ECMP 与 BFD
4. 部署 **BGP EVPN 控制面**，建立 VXLAN 隧道
5. 划分 **VNI/BD、部署分布式网关、配置租户业务**

## 经典题目

**1.【单选】VXLAN 网络中，VTEP 地址通常建议使用？**
A. 物理接口地址 B. Loopback 地址 C. 网关地址 D. 管理口地址
> **B**。Loopback 逻辑口更稳定，物理口 down 不影响。

**2.【单选】VXLAN 封装后报文变大，Underlay 链路 MTU 应？**
A. 保持 1500 B. 调小 C. 调大到 ≥1600 D. 无所谓
> **C**。封装多约 50 字节，MTU 需调大避免分片/丢弃。

**3.【判断】EVPN 是 Underlay 网络中使用的路由协议。**
> **❌**。EVPN 是 Overlay 的控制面协议；Underlay 用 OSPF/IS-IS/BGP 保证 VTEP 可达。

**4.【单选】要让所有 VTEP 的 Loopback 互相可达，Underlay 需要运行？**
A. 二层交换 B. 三层路由协议 C. STP D. VRRP
> **B**。Underlay 是三层网络，靠 IGP/EGP 打通 Loopback 路由。

**5.【判断】Underlay 使用 ECMP 可以像 STP 一样阻塞多余链路来防环。**
> **❌**。ECMP 是同时使用所有等价路径提升带宽，不是阻塞；三层路由本身无环。

**6.【单选】毫秒级故障检测、常与路由/VRRP 联动加速收敛的技术是？**
A. STP B. BFD C. ARP D. DHCP
> **B**。BFD（双向转发检测）提供快速故障感知。

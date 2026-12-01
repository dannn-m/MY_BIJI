# 05 · MPLS VPN 数据转发、配置与部署

> 控制面见 [[04_MPLS_VPN路由交互]]。本篇回答：一个 IP 报文怎样变成双层标签、每一跳标签栈是什么、RT 怎样组成不同业务，以及跨域 Option A/B/C 为什么不同。

## 1. 双层标签各自解决什么问题

| 层次 | 常见名称 | 谁分配/发布 | 谁使用 | 作用 |
|---|---|---|---|---|
| 外层 | 公网标签、隧道标签、Transport Label | LDP、RSVP-TE 等公网隧道协议 | P、Ingress/Egress PE | 把报文沿公网隧道送到正确的 Egress PE |
| 内层 | 私网标签、VPN 标签、Service Label | Egress PE 通过 MP-BGP 随 VPNv4 路由发布 | Egress PE | 识别 VPN 实例/私网下一跳等转发信息 |

P 设备只处理栈顶外层标签，不需要理解内层标签，更不需要客户 VRF。

## 2. 完整报文转发：逐跳看标签栈

拓扑：

```text
CE1 → PE1 → P1 → P2 → PE2 → CE2
```

已知：

- PE1 学到 CE2 网段的 VPNv4 路由：下一跳 PE2，私网标签 `30001`；
- PE1 到 PE2 的公网隧道：PE1 出标签 `100`；
- P1：入 100、出 200；
- P2：入 200、出 3（PE2 通告 implicit-null）。

### 2.1 CE1 → PE1：普通 IP

```text
[IP: src=CE1网段, dst=CE2网段][Data]
```

CE1 不需要 MPLS 标签，按普通路由发给 PE1。

### 2.2 PE1：查 VRF，依次压入两层标签

PE1 从绑定 VPN-A 的接口收到报文：

1. 查 VPN-A 的路由/转发表；
2. 命中到 CE2 网段的路由，取得私网标签 30001；
3. 取得该路由迭代到的公网 Tunnel ID 与外层标签 100；
4. 压入私网标签，再压入公网标签。

线上报文：

```text
[L2][Outer=100, S=0][Inner=30001, S=1][IP][Data]
```

### 2.3 P1：只交换外层

P1 按入标签 100 查 ILM/LFIB：

```text
[L2][Outer=200, S=0][Inner=30001, S=1][IP][Data]
```

内层标签数值、IP 目的地址和客户 VRF 均不被 P1 用于转发决策。

### 2.4 P2：PHP 只弹外层

P2 的出标签为 3，执行 Pop：

```text
[L2][Inner=30001, S=1][IP][Data]
```

注意：此时不是普通 IP 报文，仍带一层 VPN 标签。

### 2.5 PE2：弹内层并发给 CE2

PE2 按 30001 找到相应 VPN 转发信息，弹标签，从正确 PE-CE 接口发出：

```text
[L2][IP][Data]
```

### 2.6 总结表

| 位置 | 线上标签栈 | 关键动作 |
|---|---|---|
| CE1→PE1 | 无 | 普通 IP |
| PE1→P1 | 100 / 30001 | PE1 Push 两层 |
| P1→P2 | 200 / 30001 | P1 Swap 外层 |
| P2→PE2 | 30001 | P2 PHP 弹外层 |
| PE2→CE2 | 无 | PE2 Pop 内层，IP 转发 |

> 若公网不使用 PHP，则 P2→PE2 仍是 `外层普通标签 / 30001`，由 PE2 先处理外层再处理内层。不能见到双层标签就机械写“P2 后一定只剩内层”，必须看 Egress 通告值。

## 3. 为什么公网标签通常到“对端 PE”而不是“目的 CE 网段”

MP-BGP VPNv4 路由的下一跳通常是 Egress PE Loopback。公网隧道只需把报文送到这个下一跳：

- P 不需要学习数量庞大的客户前缀；
- 新增客户路由只改变 PE 间 VPNv4 控制信息；
- 公网 LSP 可复用于大量 VPN 路由。

这就是 MPLS VPN 扩展性的核心：**边缘维护业务状态，中间只维护公网转发状态。**

## 4. 基本配置逻辑：顺序比背命令更重要

下面用 VRP 风格示意，具体命令层级按产品版本调整。

### 4.1 第一步：公网 IGP + LDP

所有 PE/P：

- 发布互联链路和 Loopback；
- 配置唯一 LSR ID；
- 全局和公网接口使能 MPLS/LDP；
- 验证各 PE 到对端 PE Loopback 的公网 LSP。

### 4.2 第二步：PE 创建 VPN 实例

```text
ip vpn-instance VPN-A
 ipv4-family
  route-distinguisher 100:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
```

`both` 可表示同时作为 Export/Import，但复杂 Extranet/Hub-Spoke 不应机械把两边都写成同一个值。

### 4.3 第三步：绑定 PE-CE 接口

```text
interface GigabitEthernet0/0/1
 ip binding vpn-instance VPN-A
 ip address 192.168.12.1 255.255.255.0
```

某些设备绑定实例会清除接口已有三层配置，所以推荐先绑定再配 IP。

### 4.4 第四步：PE 间建立 MP-BGP VPNv4 邻居

```text
bgp 65000
 peer 2.2.2.2 as-number 65000
 peer 2.2.2.2 connect-interface LoopBack0
 ipv4-family vpnv4
  peer 2.2.2.2 enable
```

仅有全局 BGP 邻居配置不够，必须在 VPNv4 地址族使能对应 peer。

### 4.5 第五步：PE-CE 路由交互

以静态路由为例：

```text
ip route-static vpn-instance VPN-A 10.1.1.0 255.255.255.0 192.168.12.2
```

再通过 VPN 实例地址族将静态/直连/OSPF 等路由按设计引入 BGP；远端则把 BGP 中学到的 VPN 路由通过相应 PE-CE 协议发布给 CE。

配置完成后要双向检查：去程路由与回程路由缺一不可。

## 5. 配置验证：每一步看什么

| 顺序 | 命令示例 | 期望结果 |
|---|---|---|
| 公网路由 | `display ip routing-table <对端PE-Loopback>` | 有精确路由、下一跳正确 |
| LDP | `display mpls ldp session` | Operational |
| 公网 LSP | `display mpls lsp` / `display mpls ldp lsp` | 有到对端 PE 的有效隧道 |
| VPN 实例 | `display ip vpn-instance verbose` | RD、Import/Export RT、绑定接口正确 |
| VPNv4 邻居 | `display bgp vpnv4 all peer` | Established |
| VPNv4 路由 | `display bgp vpnv4 all routing-table` | 有前缀、RT、下一跳、Label 信息 |
| VRF 路由 | `display ip routing-table vpn-instance VPN-A` | 本地与远端客户路由均正确 |
| PE-CE | `display ospf peer` / `display bgp peer` 等 | 私网邻居与路由发布正常 |
| 数据面 | `ping -vpn-instance VPN-A ...`、`ping lsp ...` | 分别验证私网与公网隧道 |

命令选项随产品不同略有差异，但排障顺序不变。

## 6. Intranet、Extranet 与 Hub-Spoke：本质是 RT 设计

### 6.1 Intranet VPN

同一 VPN 的各站点互通，不同 VPN 隔离。

站点 A、B 属于 VPN-A，可统一：

```text
Export = 100:1
Import = 100:1
```

A 发出的路由可被 B 导入，B 发出的也可被 A 导入。VPN-B 使用不同 RT，不会导入 VPN-A 路由。

### 6.2 Extranet VPN

允许某些 VPN/站点访问共享资源，同时保持其他隔离。

例：Spoke 站点要访问 Shared 服务器，但两个 Spoke 不应直接互访。

- Spoke Export：`100:10`；Import：`100:20`
- Shared Export：`100:20`；Import：`100:10`

结果：Spoke 与 Shared 双向学路由，Spoke 之间因不导入对方 Export RT 而隔离。

### 6.3 Hub-Spoke

Spoke 间通信必须经过 Hub：

- Spoke 只与 Hub 交换路由；
- Hub 学习所有 Spoke，并按设计向其他 Spoke 再发布；
- 不仅要看 RT，还要考虑 BGP 水平分割、路由策略、Hub-CE/Spoke-CE 拓扑以及回程路径；
- “RT 配上中心值”不必然自动解决所有 Spoke-to-Spoke 转发问题。

## 7. 跨域 MPLS VPN：Option A/B/C

这里的“跨域”指跨 AS。核心差异是：**VPNv4 路由在哪里终结，ASBR 是否维护 VPN 路由，ASBR 间用什么转发。**

### 7.1 Option A：VRF-to-VRF

```text
AS1 PE/ASBR  —— 普通 IP、按 VPN 划接口/子接口 ——  AS2 ASBR/PE
```

- ASBR 对彼此可视作“对方的 CE”；
- 每个跨 AS VPN 通常需要独立物理/逻辑接口与 VRF；
- ASBR 间交换普通 IPv4 路由，不需要 MPLS；
- ASBR 必须维护相应 VPN 路由。

优点：原理和配置直观。

缺点：VPN 数量增加时接口、VRF 和路由维护量膨胀，可扩展性差。

### 7.2 Option B：ASBR 间 MP-EBGP 交换 VPNv4

- ASBR 间建立单跳 MP-EBGP VPNv4 邻居；
- ASBR 保存并再发布 VPNv4 路由；
- ASBR 改变下一跳，并重新分配相应 VPN 标签；
- ASBR 间数据通常带一层 VPN 标签；
- 不要求为每个 VPN 配一个互连接口。

优点：比 A 节省接口，部署较直接。

缺点：ASBR 承担所有跨域 VPNv4 路由与标签状态，规模大时容易成为瓶颈。

### 7.3 Option C：PE/RR 间多跳 MP-EBGP + 跨域 BGP LSP

- 两端 PE（或 RR）直接交换 VPNv4 路由，ASBR 不保存这些客户 VPNv4 路由；
- ASBR 负责发布带标签的公网 IPv4 路由，使入口 PE 能建立到对端 PE 的跨域 BGP LSP；
- ASBR 间主要处理带标签的公网路由，不需要为每个客户建 VRF；
- 入口 PE 常见三层标签：

```text
[本 AS 公网 LDP/TE 标签]
[跨域 BGP LSP 标签]
[VPN 私网标签]
[IP]
```

优点：ASBR 不维护客户 VPN 路由，扩展性最好，适合多 AS、大路由规模。

缺点：端到端公网标签路径和 BGP LSP 更复杂，规划与排障成本最高。

### 7.4 对比表

| 对比 | Option A | Option B | Option C |
|---|---|---|---|
| ASBR 是否维护 VPNv4/VRF 路由 | 是，按 VPN 维护 | 是，维护 VPNv4 | 通常否，只维护公网带标签路由 |
| ASBR 间路由 | 普通 IPv4，按 VRF | VPNv4，MP-EBGP | 带标签公网 IPv4；PE/RR 间另行交换 VPNv4 |
| ASBR 间数据 | 普通 IP | 一层 VPN 标签 | 公网标签转发 |
| 入口 PE 标签层数 | 每 AS 内独立处理 | 分段交换 VPN 标签 | 常见三层 |
| 扩展性 | 最差 | 中等 | 最好 |
| 典型选择 | VPN 少、ASBR 支持 VRF | VPN 较多、希望 ASBR 间直接交换 VPNv4 | VPN 路由量大、跨多个 AS、避免 ASBR 成为瓶颈 |

## 8. 数据面常见误区

| 错误说法 | 正确理解 |
|---|---|
| P 根据内层标签找 VRF | P 只看外层；内层由 Egress PE 处理 |
| 外层标签由 MP-BGP 为每条客户路由单独分配 | 外层通常来自到 Egress PE 的公网隧道，可被大量路由复用 |
| PHP 把双层标签全部弹掉 | PHP 只弹当前栈顶外层 |
| CE 必须支持 VPNv4 | CE 通常只运行普通 IP 路由 |
| 有私网标签就不需要公网 LSP | 私网标签只解决 Egress 的 VPN 识别，公网仍需隧道送达 |
| Option B 的 ASBR 不维护 VPN 路由 | Option B 正是 ASBR 维护 VPNv4；Option C 才不维护 |
| Option A 的 ASBR 间必须跑 LDP | Option A 的 ASBR 间通常普通 IP，不需要 MPLS |

## 9. 进阶自测题

### 题 1【单选】入口 PE 到 P1 的报文为 `[Outer=100,S=0][Inner=30001,S=1][IP]`。P1 的主要转发依据是？

A. 内层 30001  
B. 外层 100  
C. 目的 IP  
D. RT

> **答案：B。**P 只按栈顶公网标签查 LFIB。

### 题 2【多选】P2 收到出标签为 3 的 NHLFE，且报文有双层标签。转发后合理的是？

A. 外层被弹出  
B. 内层仍保留  
C. 报文一定变成普通 IP  
D. PE2 可继续按内层识别 VPN 转发信息

> **答案：ABD。**双层场景 PHP 只弹外层，所以 C 错。

### 题 3【单选】为什么大量客户路由可以复用同一条到远端 PE 的公网 LSP？

A. 所有客户必须使用相同私网标签  
B. 公网 LSP 只负责到 VPNv4 下一跳，客户区分由内层标签/PE 处理  
C. P 会自动学习所有客户路由  
D. RD 就是公网 LSP 标签

> **答案：B。**公网与私网转发职责分离。

### 题 4【单选】Spoke Export=100:10、Import=100:20；Shared Export=100:20、Import=100:10。仅看 RT，结果是？

A. Spoke 与 Shared 可双向学习路由  
B. 只有 Spoke 学 Shared  
C. 只有 Shared 学 Spoke  
D. 双方都不能学习

> **答案：A。**两个方向均满足 Export 对 Import。

### 题 5【多选】关于 Option A/B/C，正确的是？

A. Option A 的 ASBR 间通常按 VPN 使用独立接口/子接口  
B. Option B 的 ASBR 需要维护 VPNv4 路由  
C. Option C 的 ASBR 必须为每个客户配置 VRF  
D. Option C 的入口 PE 可出现三层标签

> **答案：ABD。**Option C 的扩展性正来自 ASBR 不维护客户 VPN 路由。

### 题 6【单选】Option B 中 ASBR 重新发布 VPNv4 路由时，通常还需要？

A. 保持下一跳永远不变且不处理标签  
B. 改下一跳并重新分配相应 VPN 标签  
C. 把 VPNv4 路由转为 OSPF Type 1 LSA  
D. 删除所有 RT

> **答案：B。**ASBR 成为新的 VPNv4 下一跳，需保证私网标签与其自身转发能力一致。

### 题 7【多选】PE1 已有 VPNv4 路由和私网标签，但仍无法封装外层标签，应检查？

A. 到 VPNv4 下一跳的公网路由  
B. 到该下一跳的 LSP/隧道  
C. 公网 LDP 或 TE 状态  
D. CE 上是否配置相同 RT

> **答案：ABC。**RT 是 PE 的 VPN 控制参数，CE 无需配置。

### 题 8【单选】某 ASBR 只维护 PE Loopback 的带标签公网路由，PE 之间直接交换 VPNv4 路由。最符合？

A. Option A  
B. Option B  
C. Option C  
D. 普通单域 LDP LSP

> **答案：C。**这是 Option C 的关键特征。

### 题 9【多选】关于配置实施，正确的是？

A. 某些设备接口绑定 VRF 后需重新配置 IP  
B. BGP 全局 peer 配置后，还需在 VPNv4 地址族使能  
C. PE-CE 路由与 MP-BGP 之间可能需要引入  
D. 只要配置 RD，CE 就能自动学到所有远端路由

> **答案：ABC。**RD 只解决地址区分，不负责完整路由发布。

### 题 10【单选】一台设备需要避免维护所有跨域客户 VPNv4 路由，同时网络跨越多个 AS。优先考虑？

A. Option A  
B. Option B  
C. Option C  
D. 单纯增加 ASBR 间子接口

> **答案：C。**Option C 把 VPN 路由状态限制在 PE/RR，减轻 ASBR 负担。

## 参考资料

- [华为：BGP/MPLS IP VPN 报文转发](https://support.huawei.cn/enterprise/zh/doc/EDOC1100333454/b5f87131)
- [华为：BGP/MPLS IP VPN 特性描述与跨域比较](https://support.huawei.cn/enterprise/zh/doc/EDOC1100419262/a25c6489)
- [华为：BGP/MPLS IP VPN 配置任务概览](https://support.huawei.com/enterprise/zh/doc/EDOC1100352744/d70d533b)

# 04 · MPLS VPN 控制面与路由交互

> 目标：不只背“RD 区分、RT 控制”，而是能跟踪一条客户路由从 CE 进入 VRF、变成 VPNv4、跨骨干传播、再导入远端 VRF 的全过程。

## 1. MPLS L3VPN 同时解决三个问题

1. **隔离**：不同客户的路由和转发彼此独立；
2. **地址重叠**：客户 A 与客户 B 都使用 `192.168.1.0/24`，运营商仍能区分；
3. **跨公网承载**：客户私网前缀和报文穿过运营商骨干，而 P 设备无需学习所有客户路由。

对应机制不是一回事：

| 问题 | 主要机制 |
|---|---|
| 本地路由/接口隔离 | VPN 实例（VRF） |
| BGP 中区分重叠 IPv4 前缀 | RD → VPNv4 |
| 决定路由进入哪些 VPN 实例 | RT Import/Export |
| PE 间承载 VPN 路由与私网标签 | MP-BGP VPNv4 地址族 |
| 公网到达对端 PE | LDP/RSVP-TE 等公网隧道 |

## 2. CE、PE、P 的边界

| 角色 | 是否维护客户 VPN 路由 | 是否运行 MPLS | 主要职责 |
|---|---|---|---|
| CE | 只维护本客户网络路由 | 通常不需要 | 通过普通 IP 路由协议与 PE 交换客户路由 |
| PE | **维护 VPN 实例和 VPNv4 路由** | 是 | VRF、RD/RT、MP-BGP、私网标签、公私网转发衔接 |
| P | 不维护客户 VRF 路由 | 是 | 只根据外层公网标签转发 |

CE “不感知 VPN”是指它通常不知道运营商如何建 MPLS VPN，并不表示 CE 没有自己客户网络的路由。

P “不感知 VPN”是指它不需要保存 VPNv4/VRF 路由，并不表示它不知道报文是 MPLS；它仍然要处理外层标签。

## 3. VPN 实例（VRF）：一台 PE 上的逻辑隔离

VPN 实例可理解为 PE 内一套独立的路由与转发环境，包含：

- 独立的路由表/转发表；
- 绑定到该实例的 PE-CE 接口；
- RD；
- Import/Export RT；
- PE-CE 路由协议或静态路由；
- 与 MP-BGP 的引入/交叉关系。

```text
PE
├─ 公网路由表：P/PE Loopback、骨干链路
├─ VPN-A：接口 GE0/0/1、192.168.1.0/24、RT 100:1
└─ VPN-B：接口 GE0/0/2、192.168.1.0/24、RT 100:2
```

即使 A、B 的地址完全相同，也因为进入不同 VRF 而在本机隔离。

配置绑定接口时应注意：某些 VRP 产品上，`ip binding vpn-instance` 会清除接口原有 IP 等三层配置，需绑定后重新配置地址。这属于配置实施的高频坑。

## 4. RD：把重叠 IPv4 变成不同 VPNv4 前缀

### 4.1 格式与作用

RD（Route Distinguisher）为 64 bit，常见格式：

- `ASN:nn`，例如 `65000:1`；
- `IPv4-address:nn`，例如 `1.1.1.1:1`。

加入 RD 后：

```text
VPNv4 前缀 = 64 bit RD + 32 bit IPv4 前缀 = 96 bit

A：100:1 + 192.168.1.0/24
B：100:2 + 192.168.1.0/24
```

这两条 VPNv4 NLRI 不同，因此 MP-BGP 可以同时携带和区分它们。

### 4.2 RD 不做什么

- 不决定路由导入哪个 VRF——这是 RT；
- 不是数据转发标签；
- 不直接表示“客户 A 就一定能与客户 B 通信”；
- 不会自动在全网检查唯一性，需要规划设计。

RD 的设计应保证需要区分的 VPN 路由不会发生不应有的重叠；但“全网所有 VRF 必须绝对使用不同 RD”不能当成任何场景都成立的通信条件。考试重点仍是：**RD 用于构造唯一 VPNv4 前缀，RT 用于导入导出。**

## 5. RT：用 Export 与 Import 控制路由社区

RT（Route Target）是 BGP 扩展团体属性。

- **Export RT**：PE 把 VRF 路由发布为 VPNv4 路由时附加的“身份标签”；
- **Import RT**：PE 收到 VPNv4 路由后，决定哪些路由可进入本 VRF 的“接收条件”。

基本匹配：

```text
发送端 Export RT 与接收端某 VRF 的 Import RT 有交集
→ 具备导入该 VRF 的条件之一
```

“有交集”意味着一个 VRF 可配置多个 RT，不要求两边列表完全相同。

### 5.1 双向通信需要双向路由

站点 A 的 PE：

```text
Export RT = 100:1
Import RT  = 100:2
```

站点 B 的 PE：

```text
Export RT = 100:2
Import RT  = 100:1
```

结果：

- A Export 100:1 → 匹配 B Import 100:1，B 学到 A 的路由；
- B Export 100:2 → 匹配 A Import 100:2，A 学到 B 的路由。

如果只满足第一组，B 能学到 A，但 A 没有 B 的回程路由，双向业务仍不通。

## 6. MP-BGP 在 VPNv4 Update 中携带什么

一条典型 VPNv4 路由更新包含：

| 内容 | 用途 |
|---|---|
| RD + IPv4 前缀 | 构造唯一 VPNv4 NLRI |
| BGP Next-Hop | 通常是发布该路由的 Egress PE 的 Loopback |
| Export RT | 供接收端做 VRF 导入匹配 |
| 私网/VPN 标签 | 数据面到达 Egress PE 后识别相应 VPN 转发信息 |
| 其他 BGP 属性 | Local_Pref、AS_Path、MED、Origin 等用于选路 |

VPNv4 路由通过 MP-BGP 的扩展能力承载，NLRI 位于 MP_REACH_NLRI 等属性中。普通 IPv4 BGP 邻居不能替代 VPNv4 地址族邻居。

> 私网标签由**接收流量时要解封装该报文的 Egress PE**分配，并通过 MP-BGP 随 VPNv4 路由告诉对端 PE。它不是入口 PE 随意生成、也不是 P 设备分配。

## 7. 一条客户路由的完整旅行

拓扑：`CE1—PE1—P—PE2—CE2`。以 CE2 的 `192.168.2.0/24` 发往 CE1 为例。

### 阶段 A：CE2 → PE2，普通 IPv4 路由

1. CE2 与 PE2 之间使用静态、OSPF、IS-IS、RIP 或 BGP；
2. PE2 从绑定 VPN-B 的接口学到路由；
3. 路由进入 PE2 的 VPN-B 实例路由表。

这一阶段 P 不参与，也没有 VPNv4。

### 阶段 B：PE2 把 VRF 路由发布为 VPNv4

1. PE2 为路由附加 RD，例如 `200:2 + 192.168.2.0/24`；
2. 附加 Export RT，例如 `200:20`；
3. PE2 为该路由分配私网标签，例如 30001；
4. 将 BGP 下一跳设为自己（通常为 Loopback `2.2.2.2`）；
5. 通过 MP-BGP VPNv4 地址族向 PE1（或 RR）发布。

```text
VPNv4 Update：
RD:prefix = 200:2:192.168.2.0/24
Next-Hop  = 2.2.2.2
RT        = 200:20
Label     = 30001
```

### 阶段 C：PE1 收到后不是“见路由就导入”

PE1 需要依次判断：

1. VPNv4 地址族邻居是否正常，路由是否被 BGP 策略拒绝；
2. 下一跳 `2.2.2.2` 是否可达；
3. 是否存在到该下一跳的可用公网隧道/LSP，即能否完成隧道迭代；
4. 路由 RT 是否与本地某 VRF 的 Import RT 匹配；
5. 是否通过该 VRF 的 import route-policy 等过滤；
6. BGP 选路后是否成为可用最佳路由。

满足后，PE1 将路由交叉进入对应 VRF，并保留：

- 私网标签 30001；
- 到 PE2 的公网 Tunnel ID/外层标签信息；
- 下一跳与相关 BGP 属性。

RD 不进入最终普通 IPv4 数据报文；恢复进 VRF 的仍是 `192.168.2.0/24` 语义。

### 阶段 D：PE1 → CE1

PE1 再把 VRF 中的路由通过 PE-CE 静态/IGP/BGP 方式发布给 CE1。CE1 学到的是普通 IPv4 路由，不需要理解 RD、RT 或私网标签。

## 8. 路由交叉与隧道迭代

### 8.1 路由交叉

把收到的 VPNv4 路由根据 RT 等条件导入本地 VPN 实例的过程。核心问题是：“这条路由属于哪个 VRF？”

### 8.2 隧道迭代

VPNv4 下一跳通常不是直连，而是远端 PE Loopback。PE 要递归查：

```text
VPNv4 路由下一跳 PE2
   ↓
公网路由表如何到 PE2？
   ↓
该公网路由是否关联可用 LSP/隧道？
   ↓
得到外层标签与 Tunnel ID
```

没有公网隧道时，即使 RT 匹配，VPN 路由也可能无法成为有效路由或无法指导数据转发。

## 9. RR 在控制面中的位置

使用路由反射器 RR 可减少 PE 间 MP-IBGP 全连接：

- PE 只与 RR 建 VPNv4 邻居；
- RR 反射 VPNv4 路由；
- RR 通常不需要把路由导入自己的 VRF，也不参与客户数据转发；
- 默认反射时 BGP 下一跳不应被随意改变，否则 PE 会把公网隧道迭代到错误的设备。

**RR 学到/反射 VPNv4 路由，不等于 RR 必须配置所有客户 VRF。**这与 P 设备“只转发公网标签”是不同层面的概念。

## 10. 私网标签分配粒度

| 方式 | 含义 | 优点 | 代价/特点 |
|---|---|---|---|
| 每路由每标签 per-route | 每条 VPN 路由一个私网标签 | 转发可更直接地区分路由/下一跳，便于细粒度处理 | 标签与表项消耗大 |
| 每实例每标签 per-instance | 同一 VPN 实例的多条路由共用标签 | 大幅节省标签 | Egress 通常还需结合 VPN 实例信息进一步查表 |
| 每下一跳每标签 per-nexthop | 相同下一跳等条件的路由共用标签 | 在特定跨域/规模化场景节省标签 | 应用与默认支持依产品场景 |

产品默认分配粒度并不完全统一，题目若问默认值必须看产品/版本；机制题重点是会比较资源消耗和转发含义。

## 11. 控制面故障定位表

| 现象 | 优先怀疑 |
|---|---|
| `display bgp vpnv4 all peer` 非 Established | Update Source/Loopback 可达、AS 号、认证、VPNv4 地址族是否使能 |
| VPNv4 BGP 表没有远端路由 | 对端是否发布、RR 是否反射、BGP 策略、对端 VRF 是否引入 PE-CE 路由 |
| VPNv4 表有路由，但 VRF 无路由 | RT、Import 策略、下一跳可达、公网隧道迭代、最佳路由 |
| VRF 有远端路由，CE 没有 | PE-CE 协议是否发布、是否需 mutual import、路由策略、CE 回程 |
| CE 有路由但数据不通 | 双向路由、私网标签、公网 LSP、LFIB、接口 VRF 绑定 |

## 12. 进阶自测题

### 题 1【多选】PE 收到一条 VPNv4 路由后，将其导入 VRF 前可能需要检查？

A. Export RT 与本地 Import RT 是否匹配  
B. BGP 下一跳是否可达  
C. 是否存在可用公网隧道  
D. P 设备是否也配置了相同 VRF

> **答案：ABC。**P 无需维护客户 VRF。

### 题 2【单选】客户 A、B 都使用 10.1.1.0/24。为了在 MP-BGP 中把二者表示成不同 NLRI，最直接依赖？

A. 不同 RT Export  
B. 不同 RD  
C. 不同私网标签  
D. 不同公网 LDP 会话

> **答案：B。**RD+IPv4 构成不同 VPNv4 前缀。RT 和标签不是 NLRI 地址重叠区分机制。

### 题 3【单选】PE1 的 VRF-A Import RT 为 100:1、100:10，PE2 发布的 VPNv4 路由携带 Export RT 100:10、100:20。仅看 RT，结果是？

A. 不匹配，因为列表不完全相同  
B. 匹配，因为存在交集 100:10  
C. 不匹配，因为 100:20 多余  
D. 只看 RD，不看 RT

> **答案：B。**RT 匹配通常看是否存在交集，不要求列表逐项一致。

### 题 4【多选】A、B 两站点双向通信，必要的控制面条件包括？

A. B 能学到 A 的前缀  
B. A 能学到 B 的前缀  
C. 两端 Export/Import 只需满足一个方向  
D. 两端路由均能迭代到有效公网隧道

> **答案：ABD。**单向路由只能支持单向可达，正常双向通信还需回程。

### 题 5【单选】VPNv4 路由中携带的私网标签主要由谁分配？

A. 接收该路由后作为流量入口的 Ingress PE  
B. 发布该路由、未来作为流量出口的 Egress PE  
C. 任意 P 设备  
D. CE

> **答案：B。**Egress PE 分配并通告，供对端在向自己发流量时封装。

### 题 6【单选】PE 的 VPNv4 BGP 表中存在远端路由，但对应 VRF 没有。以下哪项最不应优先作为唯一结论？

A. RT 不匹配  
B. 公网隧道迭代失败  
C. import route-policy 拒绝  
D. 一定是 CE 的 MAC 地址错误

> **答案：D。**问题还处在 PE 控制面路由导入阶段，先查 A/B/C，不应直接跳到 CE 二层地址。

### 题 7【多选】关于 RR，正确的是？

A. 可减少 MP-IBGP 全连接  
B. 反射 VPNv4 路由时通常不需将客户流量转发到自身  
C. 必须配置每个客户的 VRF 才能反射  
D. 随意修改下一跳可能影响 PE 的隧道迭代

> **答案：ABD。**RR 是控制面反射角色，不等于业务 VRF 终结点。

### 题 8【单选】PE2 发布路由后，PE1 学到 `192.168.2.0/24`，其公网下一跳为 PE2 Loopback。PE1 数据面还需要哪项才能形成双层标签中的外层？

A. CE1 的 ARP 条目  
B. 到 PE2 Loopback 的公网 LSP/隧道标签  
C. PE2 的 VRF 名称  
D. P 设备上的相同 RT

> **答案：B。**外层公网标签来自到 BGP 下一跳的隧道迭代。

### 题 9【多选】关于 RD、RT、Label，正确的是？

A. RD 参与 VPNv4 地址构造  
B. RT 参与路由导入导出控制  
C. 私网标签参与数据面 VPN 转发识别  
D. 三者都可以在 P 设备上用来查询客户路由

> **答案：ABC。**P 不需要这些客户 VPN 信息。

### 题 10【单选】PE-CE 使用 OSPF，PE 学到 CE 路由后要让远端 PE 通过 MP-BGP 获得该路由，通常还需要？

A. 将 VRF 中 OSPF 路由引入 BGP VPN 实例地址族  
B. 在 P 上配置 OSPF 与 BGP 双向引入  
C. 把 CE 的 OSPF LSA 直接封装为 LDP Hello  
D. 只需配置 RD，无需任何路由发布

> **答案：A。**PE-CE 路由与 MP-BGP 是两个控制面边界，需按设计引入/发布。

## 参考资料

- [华为：BGP/MPLS IP VPN 路由发布](https://support.huawei.ru/enterprise/zh/doc/EDOC1000178153/b5f87131)
- [华为：BGP/MPLS IP VPN 特性描述](https://support.huawei.cn/enterprise/zh/doc/EDOC1100419262/a25c6489)
- [华为：基本 BGP/MPLS IP VPN 配置](https://support.huawei.com/enterprise/zh/doc/EDOC1100352744/d70d533b)

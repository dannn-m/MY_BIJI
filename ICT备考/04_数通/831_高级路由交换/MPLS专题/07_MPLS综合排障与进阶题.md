# 07 · MPLS 综合排障与进阶题

> 用法：先复习前 6 篇，再限时完成。题目均为单选/多选/判断，但考点不是简单名词，而是机制组合、逐跳推导和故障定位。

## 第一部分：结构化排障

## 1. 先分清是“哪一段、哪个方向、哪个平面”

面对 MPLS VPN 不通，先记录：

- 哪些站点不通，哪些正常；
- 单向不通还是双向不通；
- 所有 VPN 都不通还是只有一个 VPN；
- 公网 Loopback 是否可达；
- 控制面路由是否存在；
- 数据面标签栈在哪一跳异常。

```text
先公网，后私网
先控制面，后数据面
先去程，后回程
先看最佳路由/有效隧道，再看邻居数量
```

## 2. 六层排障树

### 第 1 层：公网 IGP

检查：

```text
display ip routing-table <对端PE或P的Loopback>
display ospf peer
display isis peer
```

必须有：

- 对端 LSR ID/PE Loopback 的精确路由；
- 预期下一跳与出接口；
- 无异常聚合、路由泄漏或震荡。

### 第 2 层：LDP 邻接与会话

```text
display mpls ldp interface
display mpls ldp peer
display mpls ldp session
display tcp status
```

| 现象 | 排查方向 |
|---|---|
| 没有 Peer | 接口 MPLS/LDP、链路、UDP 646、224.0.0.2 是否被过滤 |
| 有 Peer 无 Session | 传输地址路由、TCP 646、认证、参数协商 |
| Session 反复 Down | Hello/Keepalive、链路抖动、LSR ID/传输地址变化、参数修改 |
| Role 不符合预期 | 比较 Transport Address，不要只看接口 IP |

### 第 3 层：公网标签与 LSP

```text
display mpls ldp lsp
display mpls lsp
display current-configuration | include lsp-trigger
```

检查：

- FEC 是否有精确路由；
- `lsp-trigger` 是否允许；
- Inbound/Outbound 是否过滤；
- 下游是否发布，LIB 是否收到；
- LFIB 是否有可用出标签/下一跳；
- OutLabel 3 是否只是正常 PHP。

### 第 4 层：MP-BGP VPNv4

```text
display bgp vpnv4 all peer
display bgp vpnv4 all routing-table
```

检查：

- Update Source 是否为可达 Loopback；
- 全局 peer 与 VPNv4 地址族是否都使能；
- RR 是否正确反射、是否错误修改下一跳；
- 路由是否带私网标签与 RT；
- 是否被 BGP 策略拒绝。

### 第 5 层：VRF 路由交叉与 PE-CE

```text
display ip vpn-instance verbose
display ip routing-table vpn-instance <名称>
display ip vpn-instance <名称> interface
```

检查：

- 接口是否绑定正确 VRF；
- 对端 Export RT 是否匹配本端 Import RT；
- 下一跳是否可达、隧道迭代是否成功；
- VRF 内路由是否引入 BGP，BGP 路由是否发布给 CE；
- 双向路由是否都存在。

### 第 6 层：数据面逐跳

```text
ping lsp ...
tracert lsp ...
display mpls lsp
display bgp vpnv4 all routing-table <前缀> 
```

逐跳验证：

1. 入口 PE 是否同时获得内层标签与外层隧道；
2. 上游 OutLabel 是否等于下游 InLabel；
3. P 是否只 Swap 外层；
4. PHP 是否只弹外层；
5. Egress PE 是否能按内层标签找到正确 VPN 转发信息；
6. PE-CE 出接口与回程路径是否正确。

## 3. 四种“看起来正常”的假象

| 假象 | 为什么不能下结论 |
|---|---|
| 公网 ping 通 | 可能走普通 IP，没有验证 LSP |
| LDP Session Operational | 只证明会话可用，不证明所有 FEC 都建 LSP |
| MP-BGP Established | 只证明邻居，不证明 VPNv4 路由发布/导入 |
| VRF 中有远端路由 | 还需验证数据面标签、回程路由和 PE-CE 转发 |

---

# 第二部分：进阶综合题

## 题 1【单选 · 标签衔接】

R1→R2→R3→R4 建立到 `4.4.4.4/32` 的 LSP。R1 出标签 100，R2 入 100/出 200，R3 入 200/出 3。R3 向 R4 发出的是？

A. 标签 3 的 MPLS 报文  
B. 标签 200 的 MPLS 报文  
C. 普通 IP 报文（非 VPN 场景）  
D. 标签 100 的 MPLS 报文

> **答案：C。**R3 是倒数第二跳，出标签 3 表示 implicit-null，应 Pop，而不是 Swap 为 3。

## 题 2【多选 · 标签栈】

入口 PE 发出 `[Outer=100,S=0][Inner=30001,S=1][IP]`，P1 Swap 外层为 200，P2 PHP。下列正确的是？

A. P1 发出外层 200、内层 30001  
B. P2 发出只剩内层 30001  
C. P1 必须查询客户 VRF  
D. PE2 收到后可按 30001 处理 VPN 转发

> **答案：ABD。**P 不维护客户 VRF；PHP 只弹外层。

## 题 3【单选 · 三种机制组合】

Transit 未收到上游请求，却在收到下游标签映射后向上游发布；同时保留来自非下一跳邻居的映射。最符合？

A. DoD + Ordered + Conservative  
B. DU + Ordered + Liberal  
C. DU + Independent + Conservative  
D. DoD + Independent + Liberal

> **答案：B。**“未等请求”是 DU，“收到下游才发”是 Ordered，“保留非下一跳”是 Liberal。

## 题 4【单选 · 状态与角色】

R1、R2 的 Transport Address 分别为 1.1.1.1、2.2.2.2，Hello 正常。下一步合理的是？

A. R1 主动向 R2 的 UDP 646 建会话  
B. R2 主动向 R1 的 TCP 646 建连接  
C. R1 主动向 R2 的 TCP 179 建连接  
D. 两端同时向 224.0.0.2 建 TCP 会话

> **答案：B。**传输地址较大者为 Active，TCP 目的端口为 LDP 646。

## 题 5【多选 · Hello 正常但会话不 Up】

可能原因包括？

A. 对端 Transport Address 路由不可达  
B. TCP 646 被过滤  
C. Initialization 参数协商失败  
D. 两端 RD 不相同

> **答案：ABC。**RD 是 MPLS VPN 参数，与基础 LDP 会话建立无直接关系。

## 题 6【单选 · LSP 触发】

默认 `lsp-trigger host`，R1 只有到对端 PE Loopback 的 `10.0.0.0/24` 聚合路由，没有 `10.0.0.2/32`。最合理结论是？

A. 必有到 10.0.0.2 的 LSP，因为 ping 可能成功  
B. 可能没有对应精确 FEC 的 LSP，应检查精确路由与触发策略  
C. LDP 会自动把 /24 拆成 256 条 /32  
D. 把 RD 改成 /32 即可

> **答案：B。**IP 可达不替代精确 FEC 和 LSP 触发条件。

## 题 7【单选 · RT 单向匹配】

A 端 Export=100:1、Import=100:2；B 端 Export=100:9、Import=100:1。仅看 RT，结果是？

A. A 能学 B，B 能学 A  
B. A 不能学 B，B 能学 A  
C. A 能学 B，B 不能学 A  
D. 双方都不能学

> **答案：B。**A Export 100:1 匹配 B Import；B Export 100:9 不匹配 A Import 100:2，所以 B 学到 A，A 无 B 的回程路由。

## 题 8【多选 · VPNv4 有而 VRF 无】

应优先检查？

A. RT 与 Import 策略  
B. VPNv4 下一跳可达性  
C. 到下一跳的公网隧道  
D. CE 的无线信道

> **答案：ABC。**故障仍位于 PE 的路由导入/迭代阶段。

## 题 9【单选 · 标签来源】

PE1 要向 PE2 的客户前缀发流量。其内外层标签最合理的组合是？

A. 内层由 PE2 通过 MP-BGP 分配，外层来自 PE1 到 PE2 的公网隧道  
B. 两层都由 P 设备随机分配  
C. 内层来自 IGP，外层来自 CE 的 ARP  
D. 两层都由 PE1 自行决定且无需通知 PE2

> **答案：A。**内层标识出口 VPN 转发信息，外层标识到出口 PE 的公网路径。

## 题 10【多选 · P 与 RR】

关于 P 和 RR，正确的是？

A. P 可不维护任何客户 VRF  
B. RR 可只反射 VPNv4 路由而不转发客户数据  
C. P 必须运行 MP-BGP VPNv4 才能 Swap 外层标签  
D. RR 随意把下一跳改为自己可能影响公网隧道迭代

> **答案：ABD。**P 的 MPLS 转发不依赖客户 VPNv4 邻居。

## 题 11【单选 · Option B】

跨域 Option B 中，ASBR 的典型行为是？

A. 不保存 VPNv4，只发布 PE Loopback  
B. 保存并再发布 VPNv4，修改下一跳并重新分配 VPN 标签  
C. 每个 VPN 使用独立 ASBR 间子接口，ASBR 间普通 IP  
D. 只运行 OSPF，不运行 BGP

> **答案：B。**A/D 更接近 Option C 的公网部分，C 是 Option A。

## 题 12【单选 · Option C 标签栈】

Option C 入口 PE 上常见三层标签，从外到内正确的是？

A. VPN 标签 → BGP LSP 标签 → 公网 LDP/TE 标签  
B. 公网 LDP/TE 标签 → BGP LSP 标签 → VPN 标签  
C. RT → RD → VPN 标签  
D. 私网标签 → 公网标签 → ARP 标签

> **答案：B。**外层先到本 AS 公网下一跳，中间跨域 BGP LSP，内层标识最终 VPN 业务。

## 题 13【单选 · OSPF Domain ID】

本地与远端 Domain ID 不同，本地为 NSSA。PE 将远端 BGP 私网路由引入本地 OSPF 时通常形成？

A. Type 1  
B. Type 3  
C. Type 5  
D. Type 7

> **答案：D。**不同域按外部路由处理，NSSA 使用 Type 7。

## 题 14【多选 · 后门链路】

客户流量总走低速后门，MPLS 路径正常。合理分析与处理包括？

A. 后门可能是 Intra-area，优先于 MPLS 的 Inter-area  
B. 可部署 Sham Link，让 MPLS 路径具备 Intra-area 语义  
C. 可用 Sham Link Cost 控制主备  
D. 只需把公网 LDP 标签改大

> **答案：ABC。**标签值大小不决定 OSPF 路由类型和选路。

## 题 15【判断 · DN-bit】

PE 收到 DN=1 的 Type 3 LSA 后，该 LSA 在任何情况下都必须从所有设备的 LSDB 删除。

> **答案：错。**DN 主要限制 PE 将相应 LSA 用于路由计算，不等于禁止 LSDB 保存或全网泛洪。

## 题 16【多选 · 私网标签资源】

PE 的 VPN 路由非常多，部分路由没有私网标签信息。合理措施或检查包括？

A. 检查标签资源是否耗尽  
B. 在产品支持时采用每实例每标签等方式降低消耗  
C. 通过路由汇总减少路由规模  
D. 把所有公网标签都改成 3

> **答案：ABC。**implicit-null 不是解决私网标签资源不足的方法，随意修改会破坏转发。

## 题 17【单选 · 综合故障】

PE1 到 PE2 的公网 LSP 正常，VPNv4 邻居 Established，PE1 的 VPNv4 表中有 CE2 前缀且带 RT/私网标签，但 VRF-A 没有该路由。下一步最优先？

A. 检查 VRF-A Import RT 与该路由 Export RT  
B. 重启所有 P 设备  
C. 在 CE1 上配置 LDP  
D. 把 P 设备加入 VRF-A

> **答案：A。**公网和 VPNv4 已有证据，先查 RT/导入策略；若匹配再继续下一跳、隧道迭代和其他策略。

## 题 18【多选 · 综合故障】

CE1 能学到 CE2 网段，CE2 也能学到 CE1 网段，但双向 ping 仍失败。合理排查包括？

A. 检查入口 PE 是否获得内外层标签  
B. 逐跳核对公网 LFIB  
C. 检查 Egress PE 私网标签到 VPN 转发信息的映射  
D. 认为路由存在就必然转发正常，无需检查数据面

> **答案：ABC。**控制面路由与数据面转发是两条证据链。

## 19. 最终综合推导练习

拓扑：`CE1—PE1—P1—P2—PE2—CE2`。

已知：

- CE2 前缀 `10.2.0.0/16`；
- PE2 发布 RD `200:1`、Export RT `200:1`、私网标签 `31000`、下一跳 `2.2.2.2`；
- PE1 的 VRF-A Import RT `100:1`，VRF-B Import RT `200:1`；
- PE1 到 `2.2.2.2/32` 有公网 LSP；
- PE1 出公网标签 110，P1 出 220，P2 出 3。

请自己推导后再看答案：

1. 该 VPNv4 路由会进入 PE1 的哪个 VRF？
2. PE1 发出报文的内外层标签是多少？
3. P1 后、P2 后分别是什么标签栈？
4. 如果 PE1 只有到 `2.2.2.0/24` 的路由而没有 `/32`，默认 host 触发策略下应重点怀疑什么？
5. 如果把 VRF-B Import RT 改为 200:2，最先出现哪一层问题？

> **参考答案：**
> 1. VRF-B，因为 Export 200:1 匹配其 Import。
> 2. 外层 110（S=0），内层 31000（S=1）。
> 3. P1 后为 220/31000；P2 PHP 后只剩 31000。
> 4. 精确 FEC 与 LSP 触发条件，可能无到 PE2 的公网 LSP；不能只凭 IP 可达判断。
> 5. RT 不匹配导致 VPNv4 路由不能导入 VRF-B；先查控制面路由交叉，而不是先改标签。

## 参考资料

- [华为：LDP 会话故障](https://support.huawei.com/enterprise/zh/doc/EDOC1100128238/80f70658)
- [华为：公网 LSP 故障案例](https://support.huawei.cn/enterprise/zh/doc/EDOC1100400981/73ae304a)
- [华为：检查私网标签是否超限](https://info.support.huawei.com/network/ptmngsys/Web/tsrev_ne/cn/content/ne/60_edesk_ne_private_network_traffic_is_down/edesk_ne_private_network_traffic_is_down_edesk005.html)

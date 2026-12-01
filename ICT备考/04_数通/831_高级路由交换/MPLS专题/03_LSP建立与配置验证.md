# 03 · 静态/动态 LSP 建立与配置验证

> 本篇把“原理”落到设备：静态 LSP 怎样逐跳衔接，LDP LSP 怎样由路由触发，display 输出怎样读，以及为什么 IP 通而 LSP 不通。

## 1. 建立 LSP 需要解决的四件事

无论静态还是动态，最终都要得到：

1. 明确的 FEC；
2. 本机的入标签映射（Egress/Transit）或 FEC 到隧道的映射（Ingress）；
3. 出标签、出接口、下一跳与标签动作；
4. 相邻节点一致的标签衔接。

| 对比 | 静态 LSP | LDP 动态 LSP |
|---|---|---|
| FEC 与路径 | 管理员规划 | 主要根据 IP 路由与触发策略形成 |
| 标签来源 | 管理员逐跳指定 | LDP 自动分配、发布、保存 |
| 控制会话 | 不需要 LDP 会话 | 必须先有正常 LDP 会话 |
| 拓扑变化 | 不能自动适应，需人工修改 | 可随 IGP/LDP 收敛重建 |
| 优点 | 路径和标签完全可控，协议依赖少 | 配置量少、扩展性好、可自动维护 |
| 缺点 | 工作量大，容易因某跳配置错误中断 | 故障链更长：IGP、会话、触发策略、标签映射都要正常 |

## 2. 静态 LSP：用一条四节点路径算清标签

拓扑与数据方向：

```text
R1（Ingress） → R2（Transit） → R3（Transit） → R4（Egress）
目的 FEC：4.4.4.4/32
规划标签：R1 出100；R2 入100/出200；R3 入200/出300；R4 入300
```

### 2.1 各节点表项应该是什么

| 节点 | 配置/表项核心 | 报文动作 |
|---|---|---|
| R1 | 目的 4.4.4.4/32，下一跳 R2，出标签 100 | Push 100 |
| R2 | 入接口来自 R1，入标签 100，下一跳 R3，出标签 200 | Swap 100→200 |
| R3 | 入接口来自 R2，入标签 200，下一跳 R4，出标签 300 | Swap 200→300 |
| R4 | 入接口来自 R3，入标签 300 | Pop 后按 IP 转发 |

静态 LSP 的核心校验等式：

```text
R1.OutLabel = R2.InLabel = 100
R2.OutLabel = R3.InLabel = 200
R3.OutLabel = R4.InLabel = 300
```

任何一处不相等，下一跳就无法按预期入标签查到 ILM。

### 2.2 配置示例（VRP 风格）

```text
# R1：Ingress
system-view
mpls lsr-id 1.1.1.1
mpls
quit
static-lsp ingress TO-R4 destination 4.4.4.4 32 nexthop 10.12.0.2 out-label 100

# R2：Transit
static-lsp transit TO-R4 incoming-interface GigabitEthernet0/0/0 in-label 100 nexthop 10.23.0.3 out-label 200

# R3：Transit
static-lsp transit TO-R4 incoming-interface GigabitEthernet0/0/0 in-label 200 nexthop 10.34.0.4 out-label 300

# R4：Egress
static-lsp egress TO-R4 incoming-interface GigabitEthernet0/0/0 in-label 300
```

配置注意：

- 静态 LSP 的 Ingress 需要目的前缀和有效下一跳；以太网出接口场景通常要明确 `nexthop`；
- Transit 需要入标签、出标签、入/出方向信息；
- Egress 只需要识别入标签并弹出；
- 常见静态标签空间为 16～1023；
- 以上命令用于理解字段，具体接口名称和可选参数以所用 VRP 产品文档为准。

### 2.3 单向性配置陷阱

若只配置上面的 `R1→R4`，则：

- R1 能沿 LSP 向 R4 发 MPLS 报文；
- R4 回给 R1 时不会自动复用“反向 LSP”；
- 需要回程业务时，要另建 `R4→R1` 的静态 LSP，并重新规划反向逐跳标签。

> 静态 LSP 名称相同不代表双向；方向由每一跳的 Ingress/Transit/Egress 表项决定。

## 3. LDP LSP 建立的前提链

动态 LSP 至少经过以下链条：

```text
接口/地址正常
   ↓
公网 IGP 学到 FEC 的精确路由，下一跳明确
   ↓
LSR ID 唯一且路由可达
   ↓
全局与接口使能 MPLS/LDP
   ↓
Hello 发现 → TCP 646 → 会话 Operational
   ↓
路由符合 lsp-trigger / Inbound / Outbound 等策略
   ↓
获得下游标签映射，生成公网 LSP
   ↓
FIB/LFIB 中形成实际可用转发项
```

如果直接从“业务不通”跳到“MP-BGP 配错”，很容易漏掉前面的公网问题。

## 4. LDP 基本配置：每条命令解决什么问题

以 R1 为例：

```text
system-view
mpls lsr-id 1.1.1.1       # 标识本 LSR，默认也常作为 LDP 传输地址
mpls                      # 全局使能 MPLS
 lsp-trigger host         # 示意：仅 32 位主机路由触发建 LSP
quit
mpls ldp                  # 全局使能 LDP

interface GigabitEthernet0/0/0
 mpls                     # 接口具备 MPLS 转发能力
 mpls ldp                 # 接口启动 LDP 发现与会话建立
```

必须在相应公网 IGP 中发布：

- 互联链路网段；
- 各设备的 Loopback/LSR ID（通常为 /32）；
- 需要建立 LSP 的 FEC 前缀。

只做 `network` 发布而忘记接口 `mpls ldp`，会出现“IGP 路由正常，但根本没有 LDP 邻居”。

## 5. LSP 触发策略：为什么有路由却没有 LSP

常见命令：

```text
mpls
 lsp-trigger { all | host | ip-prefix prefix-name | none }
```

| 取值 | 常见华为文档口径 | 风险/用途 |
|---|---|---|
| `host` | 仅 32 位主机路由触发，常见默认 | 控制 LSP 数量，适合只为 Loopback 建公网隧道 |
| `all` | 所有静态与 IGP 路由可触发；公网 BGP 路由不在此列 | LSP/标签数量可能激增，不推荐无规划使用 |
| `ip-prefix` | 仅匹配指定前缀列表的 FEC 触发 | 精细控制推荐方式 |
| `none` | 不触发建立 LDP LSP | 可用于禁止自动建 LSP，也可能是故障原因 |

两个必要条件常被忽略：

1. LSR 上应存在与 FEC **精确匹配**的路由；
2. 路由还必须通过触发策略。

例如公网只有 `10.0.0.0/24`，而对端 PE Loopback 实际是 `10.0.0.2/32`：

- 如果本机只学到聚合 `/24`，没有精确 `/32`，默认 host 策略下可能没有到该 PE 的 LSP；
- 不能凭“ping 10.0.0.2 能通”推断 LSP 已建立。

## 6. Inbound/Outbound 策略与触发策略的区别

| 控制点 | 作用对象 | 结果 |
|---|---|---|
| `lsp-trigger` | 本机哪些路由可以触发建 LSP | 没匹配就不产生相应 LSP |
| Outbound 策略 | 本机向对等体发送哪些 FEC-标签映射 | 对端收不到被过滤的映射 |
| Inbound 策略 | 本机接受哪些标签映射 | 对端发了，本机也可能不使用 |

例如 R2 的 Outbound 过滤了 `4.4.4.4/32`，R1 的 `lsp-trigger host` 正常也没用，因为 R1 得不到下一跳标签。

## 7. 怎样看 display，而不是只看“有输出”

### 7.1 检查路由与 LSR ID 可达

```text
display ip routing-table 4.4.4.4
display ip routing-table 2.2.2.2
```

关注：

- 掩码是否精确；
- 下一跳是否是预期的直连下游；
- Loopback 是否通过正确接口学到；
- 是否存在意外的等价/次优路径。

### 7.2 检查 LDP 发现与会话

```text
display mpls ldp interface
display mpls ldp peer
display mpls ldp session
display mpls ldp session verbose
```

重点字段：

| 字段 | 怎么判断 |
|---|---|
| TransportAddress | 是否为本机有效且对端可达的地址 |
| DiscoverySource | 从哪个接口/来源发现邻居 |
| Session State | 正常应为 `Operational` |
| Session Role | Active/Passive，结合传输地址大小理解 |
| LAM | 标签发布方式，例如 DU |
| TCP Connection | 是否为对端传输地址与 TCP 646 的正常连接 |

### 7.3 检查标签与 LSP

```text
display mpls ldp lsp
display mpls lsp
display mpls static-lsp
```

关注：

- FEC 是否就是目标前缀；
- InLabel/OutLabel 是否符合上下游衔接；
- NextHop/OutInterface 是否为空或异常；
- OutLabel 为 3 是否只是正常 PHP；
- 是否只有控制面映射，却没有形成有效转发项。

### 7.4 数据面验证

```text
ping lsp ip 4.4.4.4 32
tracert lsp ip 4.4.4.4 32
```

这些命令用于验证 LSP 本身（具体可用参数依产品而定）。普通 `ping 4.4.4.4` 只能证明 IP 可达，可能根本没有经过目标 LSP。

## 8. 一个完整排障案例

**现象**：R1 与 R4 的 Loopback 能 ping 通；R1-R2-R3-R4 的 LDP 会话均 Operational；但 MPLS VPN 业务不通，R1 上到 R4 的公网 LSP 不存在。

**推理**：

1. ping 通只说明普通 IP 路由存在；
2. 会话 Up 只说明 LDP 控制连接正常；
3. 下一步应看 R1 是否有 R4 Loopback 的精确 `/32` 路由；
4. 若路由存在，再看是否满足 `lsp-trigger host`；
5. 再看下游 R2 是否收到/发布该 FEC 的映射，Inbound/Outbound 是否过滤；
6. 最后看 FIB 是否迭代到有效 Tunnel ID。

**典型根因举例**：R4 Loopback 被聚合为 `/24` 发布，R1 没有 `/32` 精确路由；默认 host 策略下不建立对应 LSP。

## 9. 进阶自测题

### 题 1【单选】静态 LSP 中，R2 配置为 `in-label 100 ... out-label 200`。为了让 R1→R2→R3 正常工作，还必须满足？

A. R1 的出标签为 200，R3 的入标签为 100  
B. R1 的出标签为 100，R3 的入标签为 200  
C. R1 与 R3 的入标签都为 100  
D. R1、R2、R3 使用同一出标签

> **答案：B。**相邻节点必须满足上游出标签等于下游入标签。

### 题 2【多选】关于静态 LSP，正确的是？

A. 不需要 LDP 会话也能逐跳建立  
B. 管理员需保证各跳标签衔接  
C. 建好 A→B 后自动生成 B→A  
D. 拓扑变化时不能像 LDP 一样自动重收敛

> **答案：ABD。**LSP 单向，反向需单独配置。

### 题 3【单选】默认 `lsp-trigger host` 下，以下哪条最可能直接触发建立公网 LSP？

A. 10.0.0.0/8  
B. 192.168.1.0/24  
C. 4.4.4.4/32  
D. 任意一条公网 BGP 默认路由

> **答案：C。**host 只允许 32 位主机路由触发。

### 题 4【多选】LDP 会话 Operational，但目标 FEC 没有 LSP，合理原因有？

A. 没有与 FEC 精确匹配的路由  
B. `lsp-trigger` 不允许该路由  
C. 下游 Outbound 策略过滤了标签映射  
D. 只要会话 Up，LSP 必然存在，所以题目矛盾

> **答案：ABC。**会话与 LSP 是不同层次。

### 题 5【单选】要验证“业务流量实际使用的 LSP 是否端到端正常”，相比普通 ping 更直接的工具是？

A. `display arp`  
B. `ping lsp`  
C. `display stp`  
D. `display dns server`

> **答案：B。**普通 ping 可能走 IP 转发，不能证明 LSP 正常。

### 题 6【单选】R1 从 R2 学到对端 PE 的 Loopback 路由，但下一跳却是另一台 PE，而不是预期的 P 设备。最可能影响的是？

A. 只要 IP 通，LDP 标签分配不受影响  
B. LDP 可能无法按预期下游建立公网 LSP  
C. RD 会自动变成下一跳地址  
D. TCP 179 自动改为 UDP 646

> **答案：B。**LDP 依赖路由下一跳与标签发布邻居的对应关系，异常 IGP 路径会导致 LSP 不生成或转发不一致。

### 题 7【多选】关于 LDP 策略，正确的是？

A. Outbound 可限制本机发送的标签映射  
B. Inbound 可限制本机接收的标签映射  
C. `lsp-trigger all` 一定最节省标签资源  
D. `lsp-trigger ip-prefix` 可用于精细控制 FEC 范围

> **答案：ABD。**all 容易增加 LSP 和标签消耗。

### 题 8【单选】R3 的静态 Transit 表项是入 200、出 300，R4 的 Egress 却配置入 400。R3 发出报文后最可能？

A. R4 自动把 300 改为 400  
B. R4 按入标签 300 找不到预期静态映射  
C. R3 自动与 R4 协商标签  
D. R4 根据 VPN Target 自动修复

> **答案：B。**静态 LSP 没有自动协商，上下游数值不一致会断链。

## 参考资料

- [华为：配置静态 LSP](https://support.huawei.com/enterprise/zh/doc/EDOC1100514181/4a6cd111)
- [华为：配置 LDP LSP 触发策略](https://support.huawei.cn/enterprise/zh/doc/EDOC1100614317/2ea0cfa6)
- [华为：LDP 会话故障案例](https://support.huawei.com/enterprise/zh/doc/EDOC1100128238/80f70658)
- [华为：IGP 路由路径错误导致无法生成公网 LSP](https://support.huawei.cn/enterprise/zh/doc/EDOC1100400981/73ae304a)

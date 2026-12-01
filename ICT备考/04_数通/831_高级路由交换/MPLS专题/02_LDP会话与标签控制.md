# 02 · LDP 会话与标签控制机制

> 这是原笔记缺失的核心，也是 831 最容易用组合条件拉开差距的部分。
> 学完必须能回答：**谁先发？是否等下游？非下一跳映射留不留？标签不用了怎么撤销？**

## 1. LDP 到底负责什么

LDP（Label Distribution Protocol）是标签分发协议。它借助 IGP/BGP 已有的路由信息，把 FEC 与标签绑定，并在 LSR 之间发布这些映射，从而动态建立和维护 LSP。

LDP 不替代 IGP：

- IGP 解决“到某个前缀的下一跳是谁”；
- LDP 解决“这个 FEC 用什么标签、从哪个下游获得标签、怎样形成标签转发表”；
- LDP 通常跟随 IP 路由的下一跳建立 LSP，因此 **IGP 选路变化可能导致 LSP 重建**。

```text
IGP 学到 4.4.4.4/32，下一跳 R2
            ↓
本机向 R2 获得该 FEC 的标签映射
            ↓
生成本地入标签、下游出标签与 NHLFE，形成 LSP 的一跳
```

## 2. LSR ID、LDP Identifier 与标签空间

### 2.1 LSR ID

- 32 bit，通常使用 Loopback 地址；
- 应在 MPLS 域内唯一、稳定，并且其路由对其他 LSR 可达；
- 配置 LSR ID 通常是配置其他 MPLS 功能的前提；
- 未另外指定时，常作为 LDP 的传输地址。

“接口能互 ping”不代表 LSR ID 一定可达。若 Hello 中携带的传输地址是 Loopback，而公网 IGP 没发布该 Loopback，TCP 会话仍无法建立。

### 2.2 LDP Identifier

LDP Identifier 通常为 6 字节：

```text
[4 字节 LSR ID][2 字节标签空间标识]
例如 1.1.1.1:0
```

- `:0` 通常表示平台标签空间；
- 非 0 可表示接口标签空间；
- 它标识 LDP 会话使用的标签空间，不是“标签值本身”。

## 3. LDP 的四类消息与传输协议

| 消息类别 | 作用 | 典型消息 | 传输 |
|---|---|---|---|
| Discovery | 发现并维护潜在 LDP 邻居 | Hello、Targeted Hello | UDP 646 |
| Session | 建立、维护、终止会话 | Initialization、Keepalive | TCP 646 |
| Advertisement | 创建、改变、删除地址/FEC-标签映射 | Address、Label Mapping、Label Request、Withdraw、Release 等 | TCP 646 |
| Notification | 通知错误或事件 | Notification | TCP 646 |

**记忆不能简化成“LDP 用 TCP 646”**：发现阶段使用 UDP 646，会话建立后才以 TCP 646 承载其他消息。

### 3.1 与标签控制直接相关的消息

| 消息 | 常见方向/作用 |
|---|---|
| Label Request | 请求下游为某 FEC 分配并发布标签，DoD 的关键消息 |
| Label Mapping | 把 FEC-标签映射告知对等体，是建立 LSP 的核心消息 |
| Label Abort Request | 已发请求但尚未收到映射时，因下一跳变化等原因放弃先前请求 |
| Label Withdraw | 通常由下游通知上游：先前发布的某 FEC-标签映射撤回，不再使用 |
| Label Release | 通常由上游通知下游：自己不再需要对方先前发布的映射，释放该绑定 |
| Address / Address Withdraw | 通告或撤销本机接口地址 |

Withdraw 与 Release 的方向和语义不同：

```text
下游：我以前给你的标签不能用了 → Label Withdraw → 上游
上游：我不再需要你给的标签了   → Label Release → 下游
```

## 4. 两种发现机制

| 对比 | 基本发现机制 | 扩展发现机制 |
|---|---|---|
| 邻居位置 | 链路直连 | 非直连 |
| Hello 目的地址 | 组播 `224.0.0.2` | 指定对端的单播地址 |
| 协议/端口 | UDP 646 | UDP 646 |
| 建立对象 | 本地 LDP 会话 | 远端 LDP 会话 |
| 配置特点 | 接口使能后自动发现 | 通常需要指定远端对等体 |

Hello 报文可携带 LDP Identifier、Hello Hold Time、Transport Address 等。Hello 邻接正常只说明发现阶段正常，不代表会话已进入 Operational。

## 5. LDP 会话建立：为什么传输地址大的主动

假设 R1 的 Transport Address 为 `1.1.1.1`，R2 为 `2.2.2.2`：

1. 双方互发 Hello，发现邻居并学到对方传输地址；
2. 比较传输地址，**较大的一方 R2 成为 Active**；
3. R2 主动向 R1 的 TCP 646 发起连接，R1 被动监听；
4. TCP 建立后，Active 先发 Initialization，协商 LDP 版本、标签发布方式、Keepalive、最大 PDU、标签空间等；
5. Passive 若接受参数，则回 Initialization 与 Keepalive；若不接受，可发 Notification 终止；
6. Active 接受对端参数后回 Keepalive；
7. 双方收到对端 Keepalive，会话进入 Operational。

```text
R1（1.1.1.1，Passive）                 R2（2.2.2.2，Active）
        ← UDP Hello / UDP Hello →
        ← TCP 三次握手，目的端口 646 —
        — Initialization →
        ← Initialization + Keepalive
        — Keepalive →
双方收到 Keepalive：Operational
```

> 默认传输地址通常就是 LSR ID，因此有些题目直接说“LSR ID 大的一方主动”。严格理解应落到**传输地址比较**。

### 5.1 会话状态机（识别即可，不要和 BGP 状态混淆）

| LDP 状态 | 含义 |
|---|---|
| NonExistent | 初始状态，尚未建立会话 |
| Initialized | TCP 连接触发后进入初始化 |
| OpenSent | 已发送 Initialization，等待对端回应 |
| OpenRec | 已收到对端 Initialization，继续完成协商 |
| Operational | 双方协商成功，会话可用 |

BGP 也有 Active、OpenSent、OpenConfirm 等状态，但含义与触发事件不同；看到题目先判断它问的是 LDP 还是 BGP。

### 5.2 Hello Hold 与 Keepalive 不是一回事

- Hello Hold：维护发现邻接，超时可能导致邻居消失；
- Keepalive Hold：维护已建立的 LDP 会话，实际协商值常受两端配置影响；
- 修改相关参数可能重建会话，实验中不要边改边判断“配置无效”。

## 6. 三套标签控制机制：先分清各自回答的问题

| 机制 | 两种取值 | 它真正回答的问题 |
|---|---|---|
| 标签发布方式 Label Advertisement | DU / DoD | **没有收到请求时，是否主动发布标签？** |
| 标签分配控制 Label Distribution Control | Independent / Ordered | **向上游发布前，是否必须先拿到下游映射？** |
| 标签保持 Label Retention | Liberal / Conservative | **收到非当前下一跳的映射，是否保留？** |

这三组不是同义词，也不能按英文首字母混背。用三条独立判断即可：

```text
要不要等请求？       → DU / DoD
要不要等下游标签？   → Independent / Ordered
非下一跳标签留不留？ → Liberal / Conservative
```

## 7. 标签发布方式：DU 与 DoD

### 7.1 DU：Downstream Unsolicited，下游自主

对特定 FEC，下游不需要等上游 Label Request，就主动分配并发送 Label Mapping。

```text
Egress 发现自己有符合条件的路由
       ↓ 无需等待请求
主动向 LDP 对等体发布 FEC-标签映射
```

特点：

- 触发快、控制消息相对少；
- 可能为当前并不需要的 FEC/邻居维护较多映射；
- 华为常见默认方式。

### 7.2 DoD：Downstream on Demand，下游按需

上游先向下游发送 Label Request；下游收到请求后才分配并回复 Label Mapping。

```text
Ingress → Label Request → Transit → Label Request → Egress
Ingress ← Label Mapping ← Transit ← Label Mapping ← Egress
```

特点：

- 按需分发，可减少不必要的标签映射；
- 请求与响应流程更显式；
- 通常与保守标签保持配合，用于标签空间较紧张的设备。

> 易错：“DU 是下游向上游发，DoD 是上游向下游发。”——错。两种方式最终都由下游向上游提供标签；区别在于是否先等请求。

## 8. 标签分配控制：Independent 与 Ordered

它关注的是：**本机什么时候可以向上游发布自己的映射。**

### 8.1 Independent：独立标签分配控制

本机可以自主为 FEC 分配标签并向上游发布，不必先获得下游对该 FEC 的标签映射。

优点：各节点可并行分配，初始发布快。

风险：上游已拿到标签并开始转发时，下游可能还没有完整转发项，存在短暂丢包/黑洞风险。

在 DU + Independent 中：

```text
Transit 尚未收到 Egress 标签
也能先把自己的 FEC-标签映射发给 Ingress
```

在 DoD + Independent 中：

```text
Transit 收到 Ingress 的 Label Request
可立即回复自己的标签，不必等 Egress 的回应
```

### 8.2 Ordered：有序标签分配控制

只有满足以下任一条件，本机才可向上游发布该 FEC 的映射：

1. 已获得该 FEC 下一跳（下游）的标签映射；
2. 本机就是该 FEC 的 Egress。

效果：标签映射从 Egress 开始，逐跳向上游有序建立，避免上游先形成“看似可用、实际下游不完整”的 LSP。

```text
Egress 可首先发布
   ↓
Transit 收到下游映射后，才向上游发布
   ↓
Ingress 最后获得完整可用的下一跳出标签
```

> Ordered 不等于“必须等上游请求”。是否等请求由 DU/DoD 决定；Ordered 决定的是是否等下游标签。

## 9. 标签保持方式：Liberal 与 Conservative

它关注的是：**收到的映射暂时不用于当前优选下一跳时，怎么处理。**

假设 R1 到 FEC F 的 IGP 下一跳是 R2，但 R1 同时从 LDP 邻居 R2、R3 都收到 F 的映射：

```text
当前 IGP：R1 → R2 → 目的
备用拓扑：R1 → R3 → 目的

R2 的映射：来自当前下一跳
R3 的映射：来自非当前下一跳
```

| 方式 | 对 R3 映射的处理 | 优点 | 代价 |
|---|---|---|---|
| Liberal 自由保持 | 保留在 LIB 中 | IGP 下一跳切到 R3 时，可快速使用已有映射重建 LSP | 消耗更多内存和标签资源 |
| Conservative 保守保持 | 不保留 | 只维护当前需要的映射，节省资源 | 拓扑变化后需重新获取映射，重建较慢 |

已经分配了标签、但因不是当前下一跳等原因未建成主用 LSP 的映射/路径，在华为文档中常提到 **Liberal LSP** 的概念。

> Liberal 保留非下一跳映射，不代表它把非下一跳映射直接写入主用 LFIB 并同时转发。是否“保存”与是否“当前用于转发”是两件事。

## 10. 常见组合与默认口径

华为多份产品文档列出的典型支持组合为：

| 组合 | 说明 |
|---|---|
| **DU + Ordered + Liberal** | 常见缺省：主动发布、有序建立、保留非下一跳映射 |
| **DoD + Ordered + Conservative** | 按需发布、有序建立、只保留下一跳映射 |

不同产品/版本文档对支持组合的描述可能不同；有些只列默认组合。因此：

- 原理题要会分析 DU/DoD、Independent/Ordered、Liberal/Conservative 的所有含义；
- 设备默认题按题干指定产品与教材口径；
- 不要把“标准允许讨论的组合”与“某款设备实际支持的组合”混为一谈。

## 11. 用完整过程串起 DU + Ordered + Liberal

目的 FEC：`4.4.4.4/32`，数据方向 R1→R2→R3→R4。

1. R4 是 Egress，满足 Ordered 的“本机为出节点”条件，主动向 R3 发布标签映射，例如 `FEC ↔ 3`；
2. R3 发现 R4 是该 FEC 的 IGP 下一跳，保存映射并生成出标签 3 的转发逻辑；
3. R3 已拿到下游映射，满足 Ordered，于是自主向 R2 发布自己分配的标签 300；
4. R2 同理向 R1 发布标签 200；
5. R1 得到下一跳 R2 分配的 200，形成到该 FEC 的公网 LSP；
6. 数据转发时，R1 Push 200，R2 Swap 300，R3 因出标签 3 执行 PHP；
7. 如果 R2 还从非下一跳邻居 R5 收到同一 FEC 的映射，Liberal 会保留它，供拓扑变化后快速重建。

```text
标签控制面：R4 ─3→ R3 ─300→ R2 ─200→ R1
数据转发面：R1 ─200→ R2 ─300→ R3 ─Pop→ R4
```

## 12. 标签策略：控制面还有“过滤”这一层

三套机制之外，还要知道 LSP 数量和标签映射可以被策略控制：

- `lsp-trigger`：决定哪些本地路由可以触发建立 LSP；
- LDP Outbound 策略：限制向对等体发送哪些路由 FEC 的标签映射；
- LDP Inbound 策略：限制接收哪些标签映射；
- 水平分割相关策略：可限制只向上游对等体分配标签。

它们解决“发不发、收不收、哪些路由建 LSP”，与 DU/Ordered/Liberal 的“怎样发布、何时发布、如何保存”不是同一层概念。

## 13. 高频组合陷阱

| 题干 | 正确判断 |
|---|---|
| “采用 Ordered，所以必须等上游 Label Request” | 错；Ordered 等的是下游映射，请求与否看 DU/DoD |
| “Liberal 会把所有收到的映射都装入主用 LFIB” | 错；保存不等于优选用于转发 |
| “DU 不需要 LDP 会话就能传 Label Mapping” | 错；标签映射仍需正常 LDP 会话 |
| “DoD 模式下数据标签由上游分配” | 错；上游请求，下游分配 |
| “Independent 一定比 Ordered 更可靠” | 错；Independent 发布快，但下游不完整时可能黑洞 |
| “Conservative 收到任何标签都立即丢弃” | 错；当前下一跳的映射仍保留 |
| “Label Withdraw 与 Label Release 完全相同” | 错；Withdraw 常为下游撤销已发标签，Release 常为上游释放不再需要的绑定 |

## 14. 进阶自测题

### 题 1【多选】关于 LDP 消息传输，正确的是？

A. 本地发现 Hello 通常使用 UDP 646  
B. Label Mapping 通常由 TCP 会话承载  
C. Notification 只能使用 UDP 646  
D. 远端发现可使用单播 Targeted Hello

> **答案：ABD。**除发现消息外，会话、通告、通知消息通常使用 TCP。

### 题 2【单选】R1、R2 的传输地址分别为 10.0.0.1、10.0.0.2，Hello 已正常交换但 TCP 646 未建立。优先检查？

A. 两端传输地址是否路由可达  
B. 两端是否配置相同 RD  
C. 是否启用 802.1X  
D. 是否把标签 3 改成标签 0

> **答案：A。**Hello 成功只证明发现阶段可通信；TCP 要使用传输地址，地址不可达会使会话失败。

### 题 3【单选】Transit 尚未收到 Egress 对 FEC F 的映射，却已向上游发布 F 的本地标签。这最符合？

A. Ordered  
B. Independent  
C. Conservative  
D. Explicit-null

> **答案：B。**Independent 的核心就是发布前不等下游映射。

### 题 4【单选】R1 的 IGP 下一跳是 R2，却同时保留 R3 对同一 FEC 的标签映射，以便链路变化后快速重建 LSP。这是？

A. DoD  
B. Ordered  
C. Liberal  
D. Conservative

> **答案：C。**保留非当前下一跳映射是 Liberal。

### 题 5【多选】关于 Ordered 与 DoD 的组合过程，正确的是？

A. 上游可先发 Label Request  
B. Transit 可不等 Egress 映射就立即回复上游  
C. Egress 可作为首个提供标签映射的节点  
D. Transit 获得下游映射后才向上游发布

> **答案：ACD。**B 描述 Independent，而非 Ordered。

### 题 6【多选】关于 Liberal，正确的是？

A. 可保存来自非下一跳 LDP 邻居的映射  
B. 有利于拓扑变化后的快速重建  
C. 一定比 Conservative 节省标签资源  
D. 保存的备用映射不一定进入当前主用 LFIB

> **答案：ABD。**Liberal 的代价正是更多资源消耗。

### 题 7【单选】下游 R3 发现先前发布的标签不再可用，通知上游 R2 撤销该映射，应使用？

A. Label Request  
B. Label Withdraw  
C. Label Release  
D. Label Abort Request

> **答案：B。**Withdraw 通常由下游撤销先前发布；Release 通常是上游表示不再需要。

### 题 8【多选】某设备采用 DU + Ordered + Liberal。下列现象合理的是？

A. 未收到上游请求也可能主动发布映射  
B. Transit 未获得下游映射前不发上游映射  
C. 可保留来自非下一跳邻居的标签映射  
D. 所有标签值都由上游统一规划

> **答案：ABC。**D 违背下游分配原则。

### 题 9【单选】以下哪项最能解释“LDP 会话 Operational，但到某 /24 前缀没有 LSP”？

A. 只要会话 Up，所有路由必然自动建 LSP  
B. 该前缀可能不符合 `lsp-trigger` 策略  
C. LDP 只能为直连路由分配标签  
D. Operational 只表示 TCP 646 被关闭

> **答案：B。**常见默认触发策略为 32 位主机路由；/24 不一定触发。还需结合精确路由、Inbound/Outbound 策略检查。

### 题 10【单选】以下哪组概念对应关系完全正确？

A. DU—是否保留下一跳以外映射；Ordered—是否等上游请求  
B. DoD—收到请求后发布；Independent—无需等下游映射  
C. Liberal—只保留下一跳映射；Conservative—保留所有映射  
D. Withdraw—请求标签；Release—回复标签映射

> **答案：B。**其余选项均把不同维度混在了一起。

## 参考资料

- [华为：LDP 工作机制](https://support.huawei.com/enterprise/zh/doc/EDOC1100514181/22b0901d)
- [华为：了解 LDP 标签发布与管理方式](https://support.huawei.com/enterprise/zh/doc/EDOC1100423945/b809570c)
- [华为：MPLS LDP 原理描述](https://support.huawei.com/enterprise/zh/doc/EDOC1100412640/2fa88cde)
- [华为：LDP 消息与标签撤销/释放](https://support.huawei.com/enterprise/zh/doc/EDOC1100174722/86179b79/MPLS%20LDP%E6%8A%A5%E6%96%87%E9%80%9A%E7%94%A8%E6%A0%BC%E5%BC%8F.htm)

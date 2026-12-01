# BGP 核心知识（H12-821 考点，占比 17%——全卷最重）

> 📌 考纲位置：821 · BGP 核心知识（17%）
> 包含：AS 与对等体、六报文五状态、邻居类型（EBGP/IBGP）、路由注入、通告原则、九大路径属性、选路规则、防环。
> 考法：**报文配对、状态机顺序、下一跳问题、IBGP 水平分割、选路规则顺序、属性比较方向（高优/低优）**。BGP 是 821+831 里题量最大的单模块。

---

## 1. 协议定位

- BGP = **外部网关协议 EGP**，自治系统（AS）间路由；当前版本 BGP-4。
- **传输层 TCP 179 端口**（OSPF 协议号 89、IS-IS 链路层——三个协议的承载差异是必考单选）。
  - 推论①：**邻居可非直连**（TCP 可达即可，用 Loopback 建）；推论②：**可靠传输靠 TCP，自身无重传机制**；推论③：BGP 只在**建立连接时交换增量**，之后只发变化。
- 路径矢量：每条路由携带**完整 AS_PATH**，防环核心。

## 2. 六种报文（配对题）

| 报文 | 作用 | 阶段 |
|---|---|---|
| **Open** | 协商版本/AS 号/**Hold Time（取双方较小值，0 不协商或 3s/最短默认 180s）**/RID | 会话建立 |
| **Update** | 通告**可达路由（NLRI+路径属性）**与**撤销路由（Withdraw）** | 全程 |
| **Keepalive** | 保活（默认 **60s**，Hold 到期前发），也用于**响应 Open**（确认建立） | 全程 |
| **Notification** | 报告错误并**立即断开会话** | 出错时 |
| Route-Refresh | 请求对等体**重发路由**（策略变更后不断会话刷新） | 华为支持，策略调整高频 |
| （华为扩展） | Capability 协商在 Open 中完成（4 字节 AS、Route-Refresh 等） | 建立时 |

> 📌 Keepalive 是 Open 的"确认"：Open→Keepalive 交替后进入 Established。

## 3. 五状态机（顺序单选）

```
Idle → Connect → OpenSent → OpenConfirm → Established
```

| 状态 | 正在发生 | 卡住排障（831 高频） |
|---|---|---|
| Idle | 未启动/等待 Start（TCP 未发起） | 无路由到对端、配置错、被策略拒绝（`peer ignore`、policy 拒绝） |
| Connect | TCP SYN 发出未完成 | TCP 179 不通（中间设备拦端口）；Active 抖动 = TCP 反复失败 |
| OpenSent | TCP 已通，Open 已发待响应 | AS 号不匹配、认证失败 |
| OpenConfirm | 收到 Open，等 Keepalive | Hold Time 协商问题 |
| Established | 邻居建立，Update 交换 | 建立后立刻断 = **RID 冲突 / 认证 / MTU** |

> 📌 反复 Idle↔Active 震荡 = **TCP 建立失败**（不是 AS 号错——那是 OpenSent 收 Notification）；Established 后邻居正常但学不到路由 = 下一跳不可达 / 被策略过滤 / IBGP 水平分割。

## 4. 邻居类型与下一跳问题（BGP 第一坑）

| | EBGP | IBGP |
|---|---|---|
| 对端 AS | 不同 | 相同 |
| 默认下一跳 | 对端接口 IP | **"传出 AS 不变"——跨 IBGP 传播时保持 EBGP 下一跳** |
| 环回口建邻 | 需 `peer x.x.x.x ebgp-max-hop`（TTL>1） | 需 IGP 先通（`peer connect-interface LoopBack`） |
| 防环 | AS-PATH 含本 AS 即丢弃 | **IBGP 水平分割：从 IBGP 学到的不传给其他 IBGP** |

**下一跳问题（必考场景题）**：
```
AS100 --EBGP-- R1 --IBGP-- R2 --EBGP-- AS300
```
R2 从 R1 学到 EBGP 路由下一跳 = R1 的 EBGP 对端地址；R2 传给 AS300 前传 IBGP 时**下一跳不变**——AS300 侧若不处理则不可达。
解决：R2/R1 上 `peer x.x.x.x next-hop-local`（对 IBGP 对等体宣告时把下一跳改为自己）。

## 5. 路由注入（三种方式辨析）

| 方式 | 命令 | 产生的路由 | 特点 |
|---|---|---|---|
| Network | `network x.x.x.x mask m` | BGP 原生路由 | **前提：路由表中存在该前缀（精确匹配，含掩码）**；ORIGIN=i（IGP） |
| 引入 | `import-route direct/static/ospf` | BGP 原生 | 批量导入；ORIGIN=**?**（incomplete，不完全）；可配 route-policy 过滤/改属性 |
| 聚合 | `aggregate x.x.x.x m` | 汇总路由 | ORIGIN=i？不，华为聚合路由 ORIGIN=**i**（完整）+ **ATOMIC_AGGREGATE** 标记；`detail-suppressed` 抑制明细 |

> 📌 ORIGIN 属性三值比较（**i > e > ?**，即 IGP 优先、incomplete 最差）——network/import-route 的 ORIGIN 差异是高频单选。

## 6. 九大路径属性（BGP 的灵魂）

| 属性 | 类别 | 作用 | 优先方向 |
|---|---|---|---|
| **NEXT_HOP** | Well-known mandatory | 下一跳 | — |
| **AS_PATH** | Well-known mandatory | 记录经过的 AS；**选路越短越优**；防环依据 | 越短越优 |
| **ORIGIN** | Well-known mandatory | 路由起源 i / e / ? | i>e? 次序优 |
| **LOCAL_PREF** | Well-known **discretionary** | **仅在 IBGP 间传播，控制本 AS 出口**（默认 100） | **越大越优** |
| **MED** | Optional **non-transitive** | 传给邻 AS，**影响对方 AS 进入本 AS 的选路**（比较的是"来向"） | **越小越优** |
| **NEXT_HOP_LOCAL**（peer 命令） | — | 对 IBGP 对等体改下一跳为自己 | — |
| **COMMUNITY** | Optional transitive | 团体标记/动作（NO_EXPORT 不出 AS、NO_ADVERTISE 不传任何对等体） | — |
| **ATOMIC_AGGREGATE** | Well-known discretionary | 汇总丢失 AS_PATH 明细的警示标记 | — |
| **AGGREGATOR** | Optional transitive | 记录谁做的聚合（AS+RID） | — |

> 📌 三分类必背：**公认必遵（NEXT_HOP/AS_PATH/ORIGIN）/ 公告自选（LOCAL_PREF/MED 不算——MED 是可选）/ 可选传递（COMMUNITY、AGGREGATOR）/ 可选非传递（MED、ORIGINATOR_ID、CLUSTER_LIST）**。
> 高频陷阱：**MED 是 Optional non-transitive**（不传给下一个 AS）；**LOCAL_PREF 只在 AS 内传播**（EBGP 出去被剥离）。

## 7. 华为 BGP 选路规则（顺序必考，简化 8 步版）

```
① 首选 PREFER_VALUE（华为私有，默认0，越大越优）
② LOCAL_PREF（IBGP 间，默认100，越大越优）
③ 依次选：本地手动聚合 > 自动聚合 > network > import-route > 对等体学来（本地路由优先）
④ AS_PATH 越短越优
⑤ ORIGIN：i > e > ?
⑥ MED 越小越优
⑧ EBGP 优于 IBGP（同前缀）
⑨ IGP 到 NEXT_HOP 的 Cost 更小者优
⑩ 等价则比 Cluster_List 长度 / RID / 对端地址等
```

> 📌 记忆主线：**先问谁教的（1-3），再问路多远（4-6），再问邻居类型（7-8），再问怎么到下一跳（9）**。
> 最常考对比：
> - LOCAL_PREF **大**优 vs MED **小**优（出向 vs 入向）；
> - 前缀相同情况下 **EBGP 优于 IBGP**（第 8 步）；
> - MED 比较**默认只在同相邻 AS 的路由间进行**（compare 不同 AS 需 `compare-different-as-med`）——高阶陷阱。

## 8. 通告原则（三大件，判断题金矿）

1. **只通告自己使用的最优路由**（本地表里的非最优 BGP 路由不外传）；
2. **EBGP 学的传给所有 IBGP/EBGP 对等体；IBGP 学的只传 EBGP**（水平分割）；
3. **非同步开启**（华为默认 non-sync，IGP 同步检查已废弃，但"同步"概念会考：曾经要求 IBGP 路由必须 IGP 可达才转发）。

## 9. 防环双机制

| | EBGP | IBGP |
|---|---|---|
| 机制 | **AS_PATH 含本 AS → 丢弃** | **水平分割：IBGP 学到的不再传给其他 IBGP** |
| 副作用 | allow-as-in 可豁免（Hub-Spoke MPLS VPN 场景） | **全互联需求 → 路由反射器 RR / 联盟解决**（见 [[01_BGP_RR与联盟]]） |

## 10. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| BGP 使用 UDP 179 | ❌ | **TCP 179** |
| BGP 邻居必须直连 | ❌ | TCP 可达即可；EBGP 非直连需 ebgp-max-hop |
| LOCAL_PREF 会传给 EBGP 对端 | ❌ | 仅 IBGP 间传播，出 AS 剥离 |
| MED 会跨 AS 再传 | ❌ | Optional non-transitive，邻 AS 收到后不外传 |
| MED 越大越优 | ❌ | 越小越优（"过来时花的钱越少越好"） |
| network 命令不需要路由表里有该路由 | ❌ | 前提：表中存在**精确匹配**（含掩码）条目 |
| import-route 引入的路由 ORIGIN 是 i | ❌ | **?（incomplete）** |
| 邻居 Idle↔Active 震荡说明 AS 号配错 | ❌ | 那是 TCP 层问题；AS 号错在 OpenSent 收 Notification |
| IBGP 学到的路由可以传给其他 IBGP | ❌ | 水平分割禁止 |
| ATOMIC_AGGREGATE 是可选属性 | ❌ | 公认自选（well-known discretionary） |

## 经典题目

**1.【单选】BGP 传输承载于？**
A. UDP 179 B. TCP 179 C. IP 协议 89 D. 链路层
> **B**。TCP 179；OSPF=IP 89；IS-IS=链路层。

**2.【单选】BGP 状态机正确顺序是？**
A. Idle→OpenSent→Connect→OpenConfirm→Established
B. Idle→Connect→OpenSent→OpenConfirm→Established
C. Idle→Connect→OpenConfirm→OpenSent→Established
D. Idle→Active→OpenSent→Established
> **B**。TCP 先通（Connect），再 Open（OpenSent→OpenConfirm），后确认（Established）。

**3.【单选】用于撤销路由和通告路由的 BGP 报文是？**
A. Open B. Update C. Keepalive D. Notification
> **B**。Update 同时携带 NLRI 可达与 Withdraw 撤销列表。

**4.【单选】IBGP 学到的路由下一跳默认？**
A. 改为自己 B. 保持不变（原 EBGP 下一跳）C. 丢弃 D. 改为 RID
> **B**。这是下一跳问题的根源；`peer next-hop-local` 修正。

**5.【单选】控制本 AS 从多个出口离开的属性是？**
A. MED B. LOCAL_PREF C. AS_PATH D. ORIGIN
> **B**。LOCAL_PREF 大者优，IBGP 传播，出向选路。

**6.【单选】影响**邻 AS**进入本 AS 流量的属性是？**
A. LOCAL_PREF B. MED C. COMMUNITY D. NEXT_HOP
> **B**。MED 在路由**发出方向**携带，控制**对端入向**选路；越小越优。

**7.【单选】ORIGIN 属性优先顺序？**
A. ? > e > i B. i > e > ? C. e > i > ? D. i > ? > e
> **B**。IGP 最优，incomplete 最差。

**8.【单选】`import-route ospf` 引入的 BGP 路由 ORIGIN 值为？**
A. i B. e C. ? D. 无
> **C**。引入来源不完全可知 → incomplete。

**9.【单选】IBGP 水平分割指？**
A. IBGP 学到的路由不传给 EBGP B. IBGP 学到的不传给其他 IBGP C. EBGP 学到的不传 IBGP D. 同 AS 路由不传
> **B**。防环副作用 → 全互联或 RR。

**10.【单选】AS_PATH 防环的判断依据是？**
A. 路径长度 B. 路径中含本 AS 号则丢弃 C. RID 重复 D. Cluster_List
> **B**。收到含本 AS 的 Update 即丢弃（allow-as-in 例外）。

**11.【单选】策略变更后不断会话请求对端重发路由的报文是？**
A. Route-Refresh B. Keepalive C. Soft-Reset（报文名） D. Notification
> **A**。Route-Refresh（软重置的基础报文）。

**12.【单选】同前缀下 EBGP 与 IBGP 路由谁优？**
A. EBGP B. IBGP C. 比 MED D. 比下一跳
> **A**。选路第 8 步：EBGP 优于 IBGP。

**13.【单选】COMMUNITY 值 NO_EXPORT 的含义是？**
A. 不通告给任何对等体 B. 不通告给 EBGP 对等体（不出 AS）C. 丢弃路由 D. 只传 IBGP 一跳
> **B**。NO_EXPORT 不出 AS；NO_ADVERTISE 才是不传任何对等体。

**14.【单选】华为 BGP 选路中最先比较的是？**
A. LOCAL_PREF B. AS_PATH C. PrefVal（华为私有）D. MED
> **C**。PrefVal（PREFER_VALUE）第一，越大越优。

---
> 关联：RR/联盟/聚合/团体详见 [[04_BGP高级特性]] 专题 [[01_BGP_RR与联盟]]、[[02_BGP路由控制与聚合]]；BGP for IPv6 见 [[04_BGP4+原理与配置]]；MPLS VPN 的 MP-BGP 见 [[04_MPLS_VPN路由交互]]。

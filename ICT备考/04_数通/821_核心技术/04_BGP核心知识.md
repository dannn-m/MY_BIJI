# BGP 核心知识（H12-821 考点，占比 17%）

> 📌 考纲位置：821 · BGP 核心知识（占比最高，17%）
> 你的 IP 笔记里 BGP 部分记得很全（路径属性、选路规则、通告原则都有），这篇按考纲补全原理框架。
> 考法：对等体/状态机、报文类型、路由注入、通告原则、路径属性、选路规则。
> 关联：BGP 高级特性（RR/联盟/路由控制）在 [[04_BGP高级特性]]。

---

## 1. BGP 是什么（先建立整体印象）

BGP（Border Gateway Protocol）是**路径矢量**路由协议， Autonomous System（AS）之间的**域间路由协议**（EGP）。

- 工作在网络层，TCP 端口 **179**（必背）
- 不追求最快收敛，追求**策略可控、稳定、可扩展**
- 路由表巨大（互联网全表），靠丰富的路径属性做选路和策略

> 📌 你的 IP 笔记金句："BGP 不会自己产生路由，需要路由注入（network / import-route）"——对，BGP 是搬运工，路由来自 IGP/静态。

## 2. BGP 报文类型（4 种，必背）

| 报文 | 作用 |
|---|---|
| **Open** | 建立对等体连接，协商参数（AS号、Holdtime、Router ID） |
| **Update** | 发布/撤销路由（携带路径属性 + NLRI） |
| **Notification** | 报错并关闭连接 |
| **Keepalive** | 保活（默认 60 秒一次） |
| Route-Refresh（扩展） | 请求重新发布路由 |

## 3. 对等体与状态机（必考）

- **EBGP**：不同 AS 之间的对等体
- **IBGP**：同一 AS 内部的对等体
- 对等体建立需要 TCP 179 可达

状态机（6 个状态，选择题爱考顺序）：

```
Idle → Connect → Active → OpenSent → OpenConfirm → Established
```

- **Established** = 对等体建立成功，可以交换 Update
- 📌 你的 IP 笔记："hold time 两端不一致不影响建立邻居，取最小值"——对，Holdtime 协商取小值。

## 4. 路由注入（BGP 怎么产生路由）

| 方式 | 命令 | 特点 |
|---|---|---|
| network | `network ip mask` | 精确发布已存在的路由，最常用 |
| import-route | `import-route ospf/static/isis` | 引入其他协议路由 |
| aggregate | `aggregate ip mask` | 聚合路由 |

> 📌 你的 IP 笔记有：`aggergate ip mask detail-suppressed`（明细压制）——聚合时抑制明细路由，只发聚合路由。

## 5. BGP 通告原则（你的 IP 笔记有，这里是完整版）

BGP 路由器拿到路由后怎么发布：

1. **只发布最优路由**（`display bgp routing-table` 里 `*`有效 `>`最优）
2. 从 **EBGP** 对等体学到的路由 → 发布给**所有**对等体
3. 从 **IBGP** 对等体学到的路由 → **不发布给其他 IBGP 对等体**（IBGP 水平分割，防环）
4. **BGP 同步**：IBGP 路由在 IGP 中可达前，不发布给 EBGP（防止路由黑洞；华为默认关闭同步）

> 📌 高频判断："从 IBGP 学到的路由会发给其他 IBGP 对等体" → **❌**（水平分割）。这是路由反射器存在的原因（见 831 的 BGP 高级）。

## 6. 路径属性（Path Attributes，核心，必背）

### 分类

| 类别 | 属性 | 说明 |
|---|---|---|
| **公认必遵** | Origin、AS_Path、Next_Hop | 所有 BGP 必须识别，Update 必带 |
| **公认任意** | Local_Pref、Atomic_Aggregate | 所有 BGP 都识别，可选带 |
| **可选过渡** | Community、Aggregator | 不识别也能传递 |
| **可选非过渡** | MED、Originator_ID、Cluster_List | 不识别则丢弃 |

### 关键属性逐个讲（结合你的 IP 笔记）

| 属性 | 作用 | 传播范围 | 大/小优 |
|---|---|---|---|
| **AS_Path** | 记录经过的 AS 号，防环+选路 | 跨 AS 累加 | **越短越优** |
| **Origin** | 起源：IGP(i) > EGP(e) > Incomplete(?) | 全域 | i>e>? |
| **Next_Hop** | 下一跳 | 见下方规则 | — |
| **Local_Pref** | 本地优先级，控制**出流量** | **只传 IBGP** | **越大越优**（默认100） |
| **MED** | 多出口鉴别，控制**进流量** | 传给相邻 AS | **越小越优**（默认0） |
| **Community** | 团体属性，批量打标 | 可传递 | — |
| **Preferred-Value** | 华为私有，本地有效 | **不传递** | 越大越优 |

**Next_Hop 规则**（你的 IP 笔记有，补全）：
- 向 EBGP 发 / 本地始发向 IBGP 发 → 下一跳设为本地接口地址
- 从 EBGP 收到路由再发给 IBGP → **下一跳不变**（所以 IBGP 常需 `peer x.x.x.x next-hop-local`）

**公认团体属性**（你的 IP 笔记有）：
- `internet`：默认，可自由传递
- `no-advertise`：不发给任何对等体
- `no-export`：不出 AS
- `no-export-subconfed`：不出联盟

> 📌 高频对比：Local_Pref 管**出方向**流量（影响本 AS 怎么出去），越大越优，只传 IBGP；MED 管**进方向**流量（影响别的 AS 怎么进来），越小越优，传给相邻 AS。

## 7. 路由选路规则（背前几条，你的 IP 笔记有全版）

下一跳可达 → 然后按序比较：

1. **Preferred-Value**：越大越优（华为私有）
2. **Local_Preference**：越大越优
3. **路由始发类型**：本地聚合 > network > import
4. **AS_Path**：越短越优
5. **Origin**：i > e > ?
6. **MED**：越小越优
7. **EBGP 优于 IBGP**
8. **下一跳 IGP 开销**：越小越优
9. 以上全同 → 负载分担

> 📌 口诀：**PV → LP → 本地 → AS 短 → Origin → MED 小 → EBGP 优先 → IGP 近**。

## 8. EBGP vs IBGP 对比（必考）

| 维度 | EBGP | IBGP |
|---|---|---|
| 对等体 | 不同 AS | 同一 AS |
| 防环 | AS_Path | 水平分割（不转发给其他 IBGP） |
| TTL | 默认 1（直连，需 `ebgp-max-hop` 改） | 默认 255 |
| Next_Hop | 发时改为自己 | 不变（需 next-hop-local） |

## 9. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| BGP 用 UDP 179 | ❌ | **TCP** 179 |
| Local_Pref 传给 EBGP | ❌ | 只传 **IBGP** |
| MED 越大越优 | ❌ | MED **越小**越优 |
| AS_Path 越长越优 | ❌ | **越短**越优 |
| IBGP 学到的路由转发给其他 IBGP | ❌ | 水平分割禁止 |
| Preferred-Value 会传给对端 | ❌ | 华为私有，**本地有效** |

## 经典题目

**1.【单选】BGP 使用哪个端口？**
A. UDP 89 B. TCP 179 C. UDP 500 D. TCP 443
> **B**。BGP 用 TCP 179，可靠传输。

**2.【单选】控制本 AS 出流量、只传给 IBGP 的属性是？**
A. MED B. Local_Pref C. AS_Path D. Community
> **B**。Local_Pref 越大越优，只传 IBGP，控制出流量。

**3.【单选】MED 属性如何选优？**
A. 越大越优 B. 越小越优 C. 随意 D. 不看 MED
> **B**。MED 默认 0，越小越优，影响别的 AS 进入本 AS 的流量。

**4.【判断】从 IBGP 对等体学到的路由会发布给其他 IBGP 对等体。**
> **❌**。IBGP 水平分割禁止，这是路由反射器要解决的问题。

**5.【单选】BGP 状态机中，对等体建立成功的状态是？**
A. Connect B. Active C. OpenConfirm D. Established
> **D**。Established 才能交换 Update。

**6.【单选】以下哪个属性是华为私有、本地有效不传递的？**
A. Local_Pref B. MED C. Preferred-Value D. AS_Path
> **C**。Preferred-Value 华为私有，仅本地有效。

**7.【判断】从 EBGP 学到的路由发布给 IBGP 时，下一跳自动改为本地地址。**
> **❌**。下一跳**不变**，需手工 `peer x next-hop-local`。

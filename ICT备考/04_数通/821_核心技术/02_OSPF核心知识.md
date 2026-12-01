# OSPF 核心知识（H12-821 考点，占比 16%）

> 📌 考纲位置：821 · OSPF 核心知识（占比最高之一，16%）
> 你的 IP 笔记里有 OSPF 速记（NBMA 手动建邻居、静默接口、LSA 等），这篇补全原理和高频细节。
> 考法：邻居建立过程、DR/BDR 选举、LSA 类型、区域类型、路由计算、Cost、状态机判断题。
> 关联：OSPF 高级特性（路由控制/快速收敛/FA/汇总）在 [[03_IGP高级特性]]。

---

## 1. OSPF 是什么（先建立整体印象）

OSPF（Open Shortest Path First）是一种**链路状态**路由协议，工作在 IP 层（协议号 **89**），用 **SPF（Dijkstra）算法**计算最短路径树。

- 特点：收敛快、无环、支持大规模网络、分层（区域）
- 三个关键词必背：**链路状态 / SPF 算法 / 区域化**

> 类比：OSPF 里每台路由器都拿到一张"完整地图"（LSDB），自己算出到各地的最短路线；而距离矢量协议（如 RIP）只知道"隔壁告诉我往哪走"。

## 2. 邻居建立过程（必考，按序背）

两台 OSPF 路由器成为邻居/邻接，交互过程：

```
Down → Init → 2-Way → ExStart → Exchange → Loading → Full
```

| 阶段 | 发生了什么 | 关键点 |
|---|---|---|
| **Down** | 初始，没收到 Hello | — |
| **Init** | 收到对方 Hello，但还没双向确认 | — |
| **2-Way** | 双向通信建立（HELLO 里看到自己） | **邻居关系建立**的标志；DR/BDR 在此阶段选举 |
| **ExStart** | 协商主从（Master/Slave）、DD 报文序号 | Router ID 大的为主 |
| **Exchange** | 交换 DD（Database Description）报文，比对 LSDB | 只发摘要 |
| **Loading** | 请求/发送缺失的 LSA（LSR/LSU/LSack） | 同步数据库 |
| **Full** | LSDB 完全一致 | **邻接关系建立**的标志 |

> 📌 高频判断：
> "2-Way 表示邻接关系建立" → **❌**，2-Way 只是邻居关系；**Full 才是邻接**。
> "DR/BDR 选举在 ExStart 阶段" → **❌**，在 **2-Way** 阶段。

### 建立邻居的条件（易考多选）

- 区域号（Area ID）一致
- Hello/Dead 定时器一致
- 认证类型和密码一致
- 网络类型一致（Broadcast/P2P 等）
- Mask 一致（Broadcast 网络）
- **Router ID 不能相同**

## 3. DR / BDR 选举（必考）

在 Broadcast 和 NBMA 网络上选 DR（指定路由器）和 BDR（备份），减少邻接关系数量。

- **选举规则**：先比接口优先级（Priority，默认 **1**，越大越优；设为 0 不参与选举）；优先级相同比 **Router ID，越大越优**
- **非抢占**：DR/BDR 一旦选出，即使来了更高优先级的也不重新选（除非重启 OSPF 进程）
- 所有路由器只和 DR/BDR 建立邻接（Full），DRothers 之间是 2-Way

> 📌 你的 IP 笔记写的"NBMA 邻居需要手动创建 peer IP"——对，NBMA（如帧中继）非广播，需要手工指定邻居；而 Broadcast 网络靠组播 224.0.0.5/224.0.0.6 自动发现。

## 4. 六类 LSA（理解路由怎么传的，必背）

| 类型 | 名称 | 谁能发 | 泛洪范围 | 作用 |
|---|---|---|---|---|
| **Type1** | Router LSA | 每台路由器 | 本区域内 | 描述本路由器的链路和开销 |
| **Type2** | Network LSA | DR | 本区域内 | 描述 MA 网络上的成员路由器 |
| **Type3** | Summary LSA | ABR | 区域间 | 传递区域间路由 |
| **Type4** | ASBR Summary | ABR | 区域间 | 告诉其他区域 ASBR 在哪 |
| **Type5** | AS External LSA | ASBR | 整个 OSPF 域 | 描述引入的外部路由 |
| **Type7** | NSSA LSA | NSSA 的 ASBR | NSSA 区域内 | 类似 Type5，出 NSSA 时由 ABR 转成 Type5 |

> 📌 记忆：1、2 描述区域内拓扑；3、4 是 ABR 发的区域间"导航"；5、7 是外部路由。

## 5. 区域类型（Stub/NSSA 常考）

| 区域类型 | 允许的 LSA | 特点 |
|---|---|---|
| **骨干区域 Area 0** | 全部 | 所有非骨干区域必须通过它互联 |
| **标准区域** | 1-5、7 | 默认类型 |
| **Stub** | 无 Type5（外部路由） | 用默认路由访问外部 |
| **Totally Stub** | 只有 Type1/2 + 默认路由 | 连 Type3 也过滤 |
| **NSSA** | 允许引入外部路由（Type7） | Stub 的增强，能引入外部 |
| **Totally NSSA** | Type7 + 默认路由 | 过滤 Type3 |

> 📌 判断："Stub 区域能引入外部路由" → **❌**，Stub 不行，**NSSA 才可以**。这是最经典的陷阱。

## 6. 路由计算与 Cost

- **Cost = 参考带宽 / 接口带宽**，参考带宽默认 100Mbps
- 千兆口默认 Cost = 1（100/1000 取整为 1，实际华为算法），百兆口 Cost = 1
- 修改参考带宽：`bandwidth-reference 1000`（单位 Mbps），全 OSPF 域建议统一
- 等价路由负载分担：`maximum load-balancing N`

> 📌 你的 IP 笔记记了"计时器更改只能在根桥上"那是 STP 的；OSPF 的 Hello/Dead 定时器是**接口级、两端必须一致**才能建邻居。

## 7. 路由引入（你的 IP 笔记有，补全）

- `import-route ospf/static/isis...` 把别的协议路由引入 OSPF
- 引入的外部路由以 Type5 LSA 泛洪（NSSA 内是 Type7）
- 引入时可用 `route-policy` 过滤（见 [[05_路由策略与流量控制]]）
- 📌 记住：动态路由双向引入要注意环路，静态路由单向引入

## 8. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| Full 是邻居关系，2-Way 是邻接关系 | ❌ | 说反了：2-Way 邻居，Full 邻接 |
| DR 优先级默认 0 | ❌ | 默认 **1**；0 表示不参与选举 |
| DR 可抢占 | ❌ | 非抢占 |
| Stub 区域能引入外部路由 | ❌ | NSSA 才能 |
| Type3 LSA 由 ASBR 产生 | ❌ | 由 **ABR** 产生 |
| OSPF Router ID 可以用 IPv6 地址 | ❌ | 是 32 位，IPv4 格式 |

## 经典题目

**1.【单选】OSPF 邻居关系建立到哪个状态表示邻接关系建立？**
A. 2-Way B. ExStart C. Exchange D. Full
> **D**。2-Way 是邻居，Full 才是邻接（LSDB 同步完成）。

**2.【单选】DR/BDR 在什么阶段选举？**
A. Down B. Init C. 2-Way D. Full
> **C**。2-Way 阶段。

**3.【单选】OSPF 中 DR 优先级默认是多少？**
A. 0 B. 1 C. 10 D. 100
> **B**。默认 1；优先级相同比 Router ID，大的胜出。

**4.【判断】Stub 区域允许 ASBR 引入外部路由。**
> **❌**。Stub 不允许外部路由，用默认路由；要引入外部用 NSSA。

**5.【单选】描述区域间路由的 LSA 是？**
A. Type1 B. Type2 C. Type3 D. Type5
> **C**。Type3 Summary LSA 由 ABR 产生，传递区域间路由。

**6.【判断】OSPF 基于链路状态算法，用 SPF 计算，天然无环。**
> **✅**。每台路由器有完整拓扑（LSDB），SPF 算最短路径树。

**7.【单选】两台路由器 Router ID 相同，能否建立 OSPF 邻居？**
A. 能 B. 不能 C. 看区域 D. 看优先级
> **B**。Router ID 必须唯一，相同无法建立邻居。

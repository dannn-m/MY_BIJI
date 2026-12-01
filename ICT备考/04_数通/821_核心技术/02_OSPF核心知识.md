# OSPF 核心知识（H12-821 考点，占比 16%——全卷最重模块之一）

> 📌 考纲位置：821 · OSPF 核心知识（16%）
> 包含：报文与状态机、邻居/邻接关系、DR/BDR、LSA 类型、区域设计、SPF 计算与 Cost、防环机制。
> 考法：**状态机单选（Down/Init/2-Way/ExStart/Exchange/Loading/Full）、五类报文配对、DR 选举规则、LSA 一张表、区域间/外部路由行为、Cost 计算题**。
> 关联：高级特性（快速收敛/FA/NSSA 7转5/过滤）在 [[03_IGP高级特性]]。

---

## 1. 全景：OSPF 三层结构

```
        报文层（怎么传）：Hello / DD / LSR / LSU / LSRack —— 五报文
        关系层（谁和谁建）：邻居(Neighbor) → 邻接(Adjacent/Full)
        数据层（传什么）：LSA → LSDB → SPF(Dijkstra) → 路由表
```

- OSPF 直接跑在 IP 上，**协议号 89**；组播地址 **224.0.0.5**（AllSPFRouters）/**224.0.0.6**（AllDRouters，DR/BDR 专用）。
- 三张表：**邻居表 → LSDB → 路由表**（必背顺序）。

## 2. 五种报文（配对题的根）

| 报文 | 作用 | 关键细节 |
|---|---|---|
| **Hello** | 发现/维持邻居、选举 DR | 默认 10s（广播/P2P），死亡间隔 = **4×Hello = 40s**（NBMA 30/120） |
| **DD**（Database Description） | 摘要交换（LSA 头） | 主从协商决定谁先发；**只传 LSA 头，不传正文** |
| **LSR**（Link State Request） | 请求自己缺的 LSA | 说明 DD 交换后才知道缺什么 |
| **LSU**（Link State Update） | 携带完整 LSA | 对 LSR 的响应 + 泛洪更新 |
| **LSAck** | 确认收到 LSU | 可靠泛洪靠 Ack；DD/LSR/LSU 都有确认机制 |

> 📌 顺口记忆：**Hello 拉关系，DD 对清单，LSR 借书，LSU 送书，Ack 签收**。

## 3. 邻接状态机（顺序单选必考）

```
Down → Init → 2-Way → ExStart → Exchange → Loading → Full
 (未启动) (收Hello  (收含自己   (主从协商   (交换DD     (LSR/LSU   (邻接完成，
          且见对方  RouterID   +DD序列号)  摘要)      传正文)     LSDB同步)
          的Hello) 的Hello)
```

逐态考点：
- **Init**：我收到了含**对方 RID** 的 Hello，但对方还没见过我（Hello 里还没我）——单向可见。
- **2-Way**：双方 Hello 互含对方 RID（双向通信确认）。**DR/BDR 选举在 2-Way 后进行**；非 DR/BDR 之间**停留在 2-Way，不进 ExStart**（DROther 间不建全邻接，只维持 2-Way）——高频陷阱题。
- **ExStart**：比 Router ID 选举主/从（**RID 大者为主 Master**），主从决定 DD 序列号与发送次序。
- **Exchange**：交换 DD（LSA 头部摘要）。
- **Loading**：根据 DD 比对结果发 LSR 要正文，LSU 应答。
- **Full**：LSDB 完全同步。**只有 Full 才可能计算路由**。

### 邻居建立失败排查（给现象选原因，831 排障题的地基）

Hello 必须一致的参数（不一致卡在 Init/不发起来）：
① Hello/Dead 间隔；② 区域 ID；③ 认证；④ 网络掩码（广播网）；⑤ MTU（华为默认不检查，配置 `mtu-enable` 后 DD 卡在 **ExStart/Exchange**）；⑥ 网络类型一致（P2P vs 广播）。
RID 冲突 → 邻居反复震荡；`silent-interface` 配错接口 → 单向收不到。

## 4. DR/BDR 选举（规则题必考）

1. 比较接口**优先级（0-255，默认 1）**：大者赢；
2. 优先级相同比 **Router ID**：大者赢；
3. **优先级 0 = 永不参选**（只能当 DROther，不是"放弃DR再选BDR"）；
4. **选举不可抢占**（新加入的高优先级路由器不触发重选）；
5. DR 选出后再选 BDR；**DR 失效 → BDR 升 DR，重新选举 BDR**；
6. 存在 DR 时，**先选 BDR 再升级**（BDR 是"储君"）。

| 角色 | 收/发组播 | 关系 |
|---|---|---|
| DR | 发 224.0.0.5，收 .5/.6 | 与所有路由器 Full |
| BDR | 同上 | 与所有路由器 Full |
| DROther | 只发 224.0.0.5 | 相互间仅 **2-Way**，与 DR/BDR Full |

> 📌 为什么要 DR：NBMA/广播网上 LSA 泛洪 N² 问题 → DR 负责代表泛洪，把网状收敛为星型。P2P/P2MP 网络类型**没有 DR 选举**（考过判断）。

## 5. LSA 类型（一张表打天下，考频最高）

| 类型 | 名称 | 产生者 | 传播范围 | 内容 |
|---|---|---|---|---|
| Type 1 | Router LSA | 每台路由器 | **本区域** | 自己的链路/拓扑（接口、Cost、邻居关系） |
| Type 2 | Network LSA | **DR** | 本区域 | 伪节点（多路访问网络）上有哪些路由器 |
| Type 3 | Summary LSA | **ABR** | 跨区域 | 描述**区域间**路由（目的网段+Cost） |
| Type 4 | ASBR-Summary LSA | ABR | 跨区域 | "到 ASBR 怎么走"（位置公告） |
| Type 5 | AS-External LSA | **ASBR** | **全 AS 泛洪** | 外部路由（E1/E2） |
| Type 7 | NSSA External LSA | ASBR（NSSA 区域内） | **仅 NSSA 内**，出区域被 ABR 转 Type 5 | NSSA 引入的外部路由 |

必考细节：
- **Type 1/2/3 不出区域**；**Type 5 全 AS 泛洪（不区分区域）**；**Type 7 只在 NSSA 内**——三种范围对比是单选高发区。
- **Type 3 是 ABR 产生的**，不是"由区域间路由器产生"；ABR 传 Type 5 时**重新生成 Type 5（不改 Advertising Router）**，但**传 Type 3/4 时 Advertising Router 改为自己**——这是 LSA 防环的核心。
- Type 5 的 FA（Forwarding Address）与 Type 7 转 Type 5 的细节见 [[02_OSPF路由控制与FA]]、[[03_OSPF特殊区域与NSSA转换]]。

## 6. 区域设计与路由器角色

| 角色 | 判定 |
|---|---|
| 内部路由器 | 所有接口同区域 |
| ABR | 接口跨区域（区域边界），连着骨干 Area 0 |
| ASBR | 引入外部路由（import-route）的设备，**可在任意区域** |

- **Area 0 是骨干区域**；非骨干区域必须连到 Area 0（物理连不上 → 虚连接 Virtual-Link，属于高级特性，见 [[03_IGP高级特性]]）。
- 特殊区域（Stub/Totally Stub/NSSA/Totally NSSA）降 LSA 规模：见 [[03_OSPF特殊区域与NSSA转换]] 一张终极对比表。

### 防环机制（为什么"区域+SPF"无环）

1. **区域内**：全区域同步同一份 LSDB，各自跑 SPF，天然无环。
2. **区域间**：强制星型拓扑（非骨干必须经骨干中转）+ ABR 重新生成 Type 3（改 Adv Router）→ 环路在拓扑层被剪掉。
3. **外部路由**：Type 5 全网泛洪一致，到 ASBR 的路径由 Type 4 定位，内部仍走 SPF 树。

## 7. Cost 与选路（计算题）

- **Cost = 参考带宽 / 接口带宽**，参考带宽默认 **100Mbit/s**（`bandwidth-reference` 可改，改要全网统一）。
- 路由总 Cost = **入接口 Cost 累加**（出接口方向在计算上=沿途入接口；华为从入接口累加）。
- 千兆链路默认 Cost：100M/1000M = 0.1 → 取整为 **1**（截断取整，不是四舍五入）——所以千兆链路与百兆链路 Cost 相同都为 1，**这是参考带宽要改成 10000 的原因**（考过简算单选）。
- **等价负载分担**：Cost 相同 → ECMP；`maximum load-balancing` 控制条数。
- 选路控制：接口下 `ospf cost X`（直接指定）> 带宽计算。

## 8. 网络类型（配对题）

| 类型 | DR选举 | Hello/Dead | 备注 |
|---|---|---|---|
| Broadcast | ✅ | 10/40s | 以太网默认 |
| P2P | ❌ | 10/40s | PPP/HDLC 默认，直连建邻最快 |
| NBMA | ✅（手动） | 30/120s | Frame Relay，需 `peer` 手动指定邻居 |
| P2MP | ❌ | 30/120s | 常用于全网状 Hub-Spoke 改造 |
| P2MP Non-broadcast | ❌ | 30/120s | 华为特有，需手动 peer |

> 📌 广播改 P2P（`ospf network-type p2p`）：不选 DR、直接建邻——广播网只有两台设备时的标准优化（判断题常客）。

## 9. 路由计算与 LSDB 维护

- **触发收敛**：链路变化 → 立即发 LSU（触发更新）；
- **周期校验**：LSA 每 **1800s（30min）** 刷新，**3600s（MaxAge）** 老化删除；
- **SPF 计算调度**：SPF throttle（智能定时器，初始 500ms 指数退避）——见 [[01_OSPF快速收敛与FRR]]。
- 每条 LSA 的身份三元组：**LS Type + Link State ID + Advertising Router**（去重标识，考过多选）。

## 10. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| 邻居到 2-Way 就能交换 LSA | ❌ | LSA 交换要 ExStart→Full；2-Way 只是双向确认 |
| DROther 之间是 Full | ❌ | **2-Way**，只与 DR/BDR Full |
| 优先级 0 表示优先级最低 | ❌ | **永不参选 DR/BDR** |
| DR 选举可抢占 | ❌ | 不可抢占 |
| Type 3 LSA 由 ASBR 产生 | ❌ | **ABR**；ASBR 产生 Type 5 |
| Type 5 只在骨干区域泛洪 | ❌ | **全 AS 泛洪** |
| MTU 不匹配（开启检查时）卡在 Init | ❌ | 卡在 **ExStart/Exchange**（DD 报文里带 MTU） |
| OSPF 使用 TCP 传输 | ❌ | 直接封装 IP，协议号 89 |
| 千兆接口默认 Cost 是 0.1 | ❌ | 整数化后为 1 |

## 经典题目

**1.【单选】OSPF 邻接建立的正确顺序是？**
A. Down→Init→ExStart→2-Way→Exchange→Loading→Full
B. Down→Init→2-Way→ExStart→Exchange→Loading→Full
C. Down→2-Way→Init→Exchange→ExStart→Loading→Full
D. Down→Init→2-Way→Exchange→ExStart→Loading→Full
> **B**。2-Way 双向确认后才 ExStart 主从协商。

**2.【单选】DD 报文交换的主要目的是？**
A. 传完整 LSA B. 交换 LSA 头部摘要以发现差异 C. 选举 DR D. 维持邻居
> **B**。正文由 LSR/LSU 完成；DD 只对"账本清单"。

**3.【单选】广播网上优先级相同，谁当 DR？**
A. 先启动的 B. Router ID 最大的 C. 优先级最小的 D. 接口 IP 最大的
> **B**。先比优先级，平局比 RID，大者胜。

**4.【单选】DROther 与 BDR 之间的邻接状态是？**
A. 2-Way B. Full C. Init D. ExStart
> **B**。DROther 与 DR/BDR 都建立 Full；只有 DROther 相互间停在 2-Way。

**5.【单选】Type 3 LSA 的产生者和泛洪范围是？**
A. ASBR，全 AS B. ABR，跨区域 C. DR，本区域 D. ABR，仅本区域
> **B**。ABR 产生，跨区域传递（进目标区域改 Adv Router 为自己）。

**6.【单选】描述"到达 ASBR 的路由"的 LSA 是？**
A. Type 3 B. Type 4 C. Type 5 D. Type 7
> **B**。Type 4 是"ASBR 在哪"，Type 5 是"外部路由是啥"。

**7.【单选】区域 1 的 Type 1 LSA 能否进入区域 0？**
A. 能 B. 不能，由 ABR 转成 Type 3 C. 不能，直接丢弃 D. 能但要改 Adv
> **B**。Type1/2 不出区域；跨区域靠 ABR 重生成 Type 3。

**8.【单选】千兆接口在默认参考带宽 100M 下的 OSPF Cost 是？**
A. 1 B. 10 C. 0.1 D. 100
> **A**。100/1000=0.1，向下取整为 1；这也是要调大参考带宽的原因。

**9.【单选】Hello 间隔与 Dead 间隔的默认关系（广播网）是？**
A. 10s / 30s B. 10s / 40s C. 30s / 120s D. 10s / 20s
> **B**。Dead = 4×Hello = 40s（NBMA 是 30/120）。

**10.【单选】开启了 `ospf mtu-enable` 后两设备 MTU 不一致，邻居会卡在哪个状态？**
A. Init B. 2-Way C. ExStart/Exchange D. Full
> **C**。MTU 装在 DD 报文中，不一致卡在 ExStart/Exchange 循环。

**11.【多选】以下哪些参数不一致会导致 OSPF 邻居无法建立？**
A. Hello/Dead 计时器 B. 区域 ID C. 认证 D. Router ID 不同
> **ABC**。RID 不同反而必须（冲突才会出问题）；D 本身不影响（不同才正常）。

**12.【单选】网络中存在 DR，原 DR 失效后，新 DR 如何产生？**
A. 重新完整选举 DR 与 BDR B. BDR 升为 DR，重选 BDR C. 优先级最大的直接接管 D. 保持无 DR
> **B**。BDR 继承是设计初衷（无缝接管），再触发 BDR 选举。

---
> 关联：快速收敛/PRC/FRR 见 [[01_OSPF快速收敛与FRR]]；路由控制（过滤/汇总/FA）见 [[02_OSPF路由控制与FA]]；NSSA 与 7 转 5 见 [[03_OSPF特殊区域与NSSA转换]]；OSPFv3 见 [[02_OSPFv3原理与配置]]；MPLS VPN 里的 OSPF 扩展见 [[06_OSPF_VPN扩展]]。

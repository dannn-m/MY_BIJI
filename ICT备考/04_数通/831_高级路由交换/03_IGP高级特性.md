# IGP 高级特性（H12-831 考点，占比 17%）

> 📌 考纲位置：831 · IGP 高级特性（占比 17%）
> 包含：OSPF 快速收敛、OSPF 路由控制、OSPF 其他特性、IS-IS 高级特性。
> 前置：先学 821 的 [[02_OSPF核心知识]] 和 [[03_IS-IS核心知识]]，这篇讲高级特性。
> 考法：FA 转发地址、7转5、路由汇总、LSA 过滤、PRC/智能定时器、FRR、GR、IS-IS 快速收敛。

---

## 第一部分：OSPF 快速收敛

### 1. 快速收敛的三大手段

| 手段 | 作用 |
|---|---|
| **PRC（部分路由计算）** | 路由变化时只重算变化的路由，不重算整棵树 |
| **智能定时器** | 对少量事件快速响应，大量事件时退避，平衡 CPU |
| **FRR / IP FRR** | 预先算好备份路径，主链路故障时 50ms 内切换 |

### 2. PRC（部分路由计算，必考）

- OSPF 最短路径树里：**路由器 = 节点**，**网段/路由 = 叶子**
- PRC：拓扑（节点）不变、只是路由（叶子）变化时，只更新变化的路由
- 📌 对比 I-SPF（IS-IS 用）：I-SPF 是拓扑变化只重算受影响节点；PRC 是路由变化只算叶子

### 3. 智能定时器

- 应用于三个环节：**LSA 生成、LSA 接收、SPF 计算**
- 规律：第 1 次快速（start-interval），后续指数退避（hold-interval × 2ⁿ），到 max-interval 封顶
- 📌 作用："既快速响应单次变化，又防止频繁变化耗尽 CPU"

### 4. OSPF IP FRR（快速重路由）

- 用 **LFA（无环备份）算法**预先算好备份下一跳，存进转发表
- 主链路故障直接切备份，收敛时间 < **50ms**
- 验证：`display ospf routing` 看 Backup NextHop

## 第二部分：OSPF 路由控制

### 5. 路由汇总（必考）

| 位置 | 针对 LSA | 命令 | 作用 |
|---|---|---|---|
| **ABR 汇总** | Type3（区域间） | `abr-summary` | 只向其他区域发汇总，明细变化限制在本区域 |
| **ASBR 汇总** | Type5（外部） | `asbr-summary` | 汇总引入的外部路由 |

> 📌 汇总的价值：减小 LSDB 和路由表规模；**明细翻动(Up/Down)被限制在起始区域，不影响全网**。

### 6. FA（Forwarding Address，转发地址，超高频）

- FA 是 Type5 LSA 里的字段，解决**次优路径**问题
- **FA = 0.0.0.0**：访问外部路由的流量下一跳指向 ASBR（可能绕路）
- **FA ≠ 0**：LSA 直接携带真实外部网关 IP，域内设备按到 FA 的最优路径转发，**绕过 ASBR**

FA 非 0 的三个条件（必背）：
1. ASBR 引入外部路由的接口**已宣告进 OSPF**
2. 该接口网络类型是 **Broadcast 或 NBMA**（P2P 链路 FA 恒为 0）
3. 该接口**没有配 silent-interface**

> 📌 题型："Type5 LSA 的 FA 为什么是 0？" → 检查这三个条件哪个没满足（尤其 P2P 网络）。

### 7. LSA 过滤（必考对比）

| 方式 | 作用对象 | 影响范围 |
|---|---|---|
| `filter-policy import` | 本机**路由表** | 不影响 LSA 传播、不影响其他路由器 |
| `area filter import/export` | Type3 LSA | 影响 ABR 区域间 LSA 传递 |
| `ospf filter-lsa-out` | 接口出方向 LSA | 减小邻居 LSDB |

> 📌 经典陷阱：**filter-policy import 只过滤本机路由表，不阻止 LSA 传播**；要过滤 LSA 得用 area filter。

### 8. 缺省路由与特殊场景

- `default-route-advertise always`：即使本地无缺省路由也通告 Type5 缺省（always 参数）
- NSSA 的 ABR 自动下发 **Type7 缺省路由**；Totally NSSA 下发 **Type3 缺省**
- Type7 缺省**不会**在 ABR 转成 Type5

### 9. 7转5（NSSA Type7 → Type5）

- NSSA 引入的外部路由是 Type7，要传到其他区域需在 ABR 转成 Type5
- 转换路由器默认是 NSSA 内 **Router ID 最大的 ABR**
- 只有 **P-bit 置位且 FA≠0** 的 Type7 才能转 Type5

## 第三部分：OSPF 高可靠与其他

### 10. GR / NSF / NSR（名词级）

| 技术 | 说明 |
|---|---|
| **GR（平滑重启）** | 协议重启时数据面不中断转发，靠 Grace-LSA 通知邻居 |
| **NSF** | 控制面故障时转发面不断，依赖对端 Helper |
| **NSR** | 备控制面待命，邻居不感知主备切换，无需对端帮助 |

### 11. OSPF 与 BGP 联动（Stub 路由器）

- 问题：设备重启时 OSPF（IGP）收敛快、BGP 收敛慢，IGP 先把流量引来但 BGP 路由还没好 → 黑洞
- 解决：联动期间设备把自己设为 **Stub 路由器**（发布 LSA Cost=65535），让别的设备不用它转发

## 第四部分：IS-IS 高级特性

### 12. IS-IS 快速收敛

| 手段 | 作用 |
|---|---|
| **I-SPF（增量 SPF）** | 拓扑变化时只重算受影响节点，不重算全部 |
| **PRC** | 路由变化时只算叶子 |
| **智能定时器** | 同 OSPF，指数退避 |
| **LSP 快速扩散** | 加快 LSP 泛洪 |
| **Auto FRR / BFD 联动** | 备份链路快速切换、快速故障感知 |

> 📌 I-SPF vs PRC：**I-SPF 针对拓扑（节点）变化，PRC 针对路由（叶子）变化**，两者结合使用。

### 13. 路由渗透（回顾）

- L1-2 默认只向 L1 下发默认路由，L1 不知其他区域明细 → 次优路径
- 路由渗透把 L2 路由引入 L1，避免次优路径

## 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| filter-policy import 能阻止 LSA 传播 | ❌ | 只过滤本机路由表 |
| FA=0 表示流量发往真实外部网关 | ❌ | FA=0 发往 ASBR；FA≠0 才发往真实网关 |
| P2P 网络能产生非 0 的 FA | ❌ | P2P 链路 FA 恒为 0 |
| I-SPF 用于路由（叶子）变化 | ❌ | I-SPF 用于**拓扑/节点**变化；PRC 用于叶子 |
| 7转5 由区域内任意路由器完成 | ❌ | 由 NSSA 内 Router ID 最大的 ABR 转换 |
| GR 需要邻居 Helper 配合 | ✅ | GR/NSF 依赖对端 Helper；NSR 不需要 |

## 经典题目

**1.【单选】OSPF 中解决次优路径、携带真实外部网关地址的字段是？**
A. Cost B. FA（转发地址） C. Router ID D. Tag
> **B**。FA 非 0 时流量按到 FA 的最优路径转发，绕过 ASBR。

**2.【单选】以下哪种过滤方式会影响 LSA 的传播？**
A. filter-policy import B. area filter C. 本机路由表过滤 D. 以上都不影响
> **B**。area filter 过滤 Type3 LSA；filter-policy import 只影响本机路由表。

**3.【单选】ABR 上做区域间路由汇总的命令是？**
A. asbr-summary B. abr-summary C. summary D. aggregate
> **B**。ABR 用 abr-summary（针对Type3）；ASBR 用 asbr-summary（针对Type5）。

**4.【单选】IS-IS 中针对拓扑变化、只重算受影响节点的算法是？**
A. PRC B. I-SPF C. SPF D. DUAL
> **B**。I-SPF（增量SPF）针对拓扑节点变化；PRC 针对路由叶子变化。

**5.【判断】Type7 LSA 转 Type5 由 NSSA 内 Router ID 最大的 ABR 完成。**
> **✅**。缺省转换路由器是 Router ID 最大的 ABR。

**6.【单选】OSPF IP FRR 使用什么算法计算备份路径？**
A. SPF B. LFA C. DUAL D. Bellman-Ford
> **B**。LFA（Loop-Free Alternates）算法算无环备份，切换 <50ms。

**7.【判断】P2P 网络类型的接口可以产生非 0 的 FA。**
> **❌**。只有 Broadcast/NBMA 才可能 FA 非 0，P2P 恒为 0。

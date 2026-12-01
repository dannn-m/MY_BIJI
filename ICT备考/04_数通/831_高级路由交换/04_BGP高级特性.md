# BGP 高级特性（H12-831 考点，占比 10%）

> 📌 考纲位置：831 · BGP 高级特性（占比 10%）
> 包含：BGP 路由控制、BGP 特性、BGP RR（路由反射器）组网。
> 前置：先学 821 的 [[04_BGP核心知识]]（路径属性/选路/通告原则），这篇讲高级特性。
> 考法：路由反射器 RR、联盟、团体属性、路由聚合、BGP 路由控制、next-hop-local。

---

## 1. 为什么需要路由反射器 RR（先理解问题）

821 学过 **IBGP 水平分割**：从 IBGP 对等体学到的路由**不能再转发给其他 IBGP 对等体**（防环）。

- 后果：IBGP 对等体必须**全互联（Full Mesh）**才能互相学习路由
- N 台路由器需要 N×(N-1)/2 条 IBGP 连接，规模大了无法扩展

**解决：路由反射器 RR** —— 允许一台设备把从 IBGP 学来的路由"反射"给其他 IBGP 对等体，打破全互联需求。

## 2. 路由反射器 RR（核心，必考）

### 角色

| 角色 | 说明 |
|---|---|
| **RR（Route Reflector）** | 反射路由的设备（中心） |
| **Client（客户机）** | 与 RR 建立反射关系的对等体 |
| **Non-Client（非客户机）** | 普通 IBGP 对等体 |

### 反射规则（必背，判断题）

1. 从 **Client** 学来的路由 → 反射给**其他 Client 和 Non-Client**
2. 从 **Non-Client** 学来的路由 → 反射给**所有 Client**（不反射给其他 Non-Client）
3. 从 **EBGP** 学来的路由 → 反射给**所有 Client 和 Non-Client**

> 📌 记忆："非非不传"（Non-Client 来的不给 Non-Client），其余都反射。

### 防环机制（RR 破坏了水平分割，需要新的防环）

| 属性 | 作用 |
|---|---|
| **Originator_ID** | 路由发起者的 Router ID，收到含自己 ID 的路由则忽略 |
| **Cluster_List** | 路由经过的 RR 簇列表（类似 AS_Path），收到含自己 Cluster ID 的则忽略 |

- **路由反射簇**：RR + 它的 Client 组成一个簇，用 **Cluster ID** 标识（默认是 RR 的 Router ID）

> 📌 判断："路由反射器靠 AS_Path 防环" → ❌，靠 **Originator_ID 和 Cluster_List**；AS_Path 是 EBGP 防环。

## 3. 联盟（Confederation，了解）

- 另一种解决 IBGP 全互联的方法：把一个大 AS 分成多个**子 AS**
- 子 AS 之间用 **EBGP**（但对外仍表现为一个 AS）
- 相关属性：`no-export-subconfed`（不出联盟）、`AS_CONFED_SEQUENCE`
- 📌 对比：**RR 用反射，联盟用子 AS**，两者都是解决 IBGP 扩展问题

## 4. BGP 路由聚合（必考）

```
aggregate 10.0.0.0 255.255.248.0 detail-suppressed
```

- **detail-suppressed**：抑制明细路由，只发布聚合路由
- **as-set**：聚合路由携带明细路由的 AS_Path（防环，但可能引起震荡）
- **attribute-policy / origin-policy / suppress-policy**：精细控制聚合

> 📌 你的 IP 笔记有 "aggergate ip mask detail-suppressed 明细压制"——对，这是必考参数。

## 5. 团体属性 Community（必考）

- 作用：给路由"打标签"，批量统一管理策略
- 格式：AA:NN（如 65001:100）
- **扩展团体属性**：RT（MPLS VPN 用）、SOO 等

公认团体属性（回顾 821）：
- `internet`：默认，可传递
- `no-advertise`：不发给任何对等体
- `no-export`：不出 AS
- `no-export-subconfed`：不出联盟

> 📌 配置思路：`route-policy` 里 `apply community` 打标 → `peer x advertise-community` 使能发送 → 对端按 community 匹配做策略。

## 6. BGP 路由控制（综合）

常用手段汇总：

| 手段 | 作用 |
|---|---|
| route-policy + apply local-pref/med/as-path | 改属性影响选路 |
| filter-policy / ip-prefix | 过滤路由 |
| community | 打标批量管理 |
| preferred-value | 本地选路（不传递） |
| next-hop-local | 向 IBGP 发布时改下一跳为自己 |

> 📌 `peer x next-hop-local`：向 IBGP 对等体发布路由时，把下一跳改为自己（因为从 EBGP 学来的路由下一跳不变，IBGP 可能不可达）。这是IBGP 配置的经典必加命令。

## 7. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| RR 靠 AS_Path 防环 | ❌ | RR 靠 Originator_ID + Cluster_List |
| 从 Non-Client 学到的路由反射给所有 Non-Client | ❌ | 只反射给 Client（"非非不传"） |
| 联盟对外表现为多个 AS | ❌ | 对外仍表现为**一个** AS |
| detail-suppressed 表示发布所有明细 | ❌ | 表示**抑制**明细，只发聚合 |
| next-hop-local 用于 EBGP 对等体 | ❌ | 用于 **IBGP** 发布时改下一跳 |
| Cluster ID 默认是 RR 的 Router ID | ✅ | 记住 |

## 经典题目

**1.【单选】引入路由反射器 RR 是为了解决什么问题？**
A. EBGP 环路 B. IBGP 全互联规模问题 C. AS 间选路 D. 聚合路由
> **B**。RR 打破 IBGP 水平分割，避免全互联。

**2.【单选】RR 防环使用的属性是？**
A. AS_Path B. Originator_ID 和 Cluster_List C. MED D. Local_Pref
> **B**。RR 靠 Originator_ID 和 Cluster_List 防环。

**3.【判断】从 Non-Client 学来的路由，RR 会反射给其他 Non-Client。**
> **❌**。"非非不传"，Non-Client 来的只反射给 Client。

**4.【单选】聚合路由时抑制明细路由的参数是？**
A. as-set B. detail-suppressed C. origin-policy D. attribute-policy
> **B**。detail-suppressed 抑制明细，只发聚合。

**5.【单选】向 IBGP 对等体发布路由时修改下一跳为本地的命令是？**
A. next-hop-self B. next-hop-local C. peer local D. advertise-community
> **B**。华为用 `peer x next-hop-local`。

**6.【单选】"no-export"团体属性的含义是？**
A. 不发给任何对等体 B. 不出 AS C. 不出联盟 D. 可自由传递
> **B**。no-export 不发布到 AS 外；no-advertise 才是不发给任何对等体。

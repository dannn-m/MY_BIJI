# 01 · BGP 路由反射器与联盟

## 1. IBGP 为什么要求全互联

IBGP 水平分割：从 IBGP peer 学到的路由，默认不再发布给其他 IBGP peer。其目的是 AS 内防环，因为 AS_Path 在同一 AS 内不会增加。

若有 n 台 BGP 设备，全互联会话数：

```text
n × (n - 1) / 2
```

n=100 时为 4950 条，配置、TCP 状态和维护成本很高。RR 与联盟都是扩展方案。

## 2. RR 的角色与反射规则

RR、Client、Non-Client 组成反射模型。RR 只对**自己选出的最佳路由**按规则发布，不是把 BGP 表所有路由无条件复制。

| 最佳路由来源 | RR 发布给 Client | RR 发布给其他 Non-Client |
|---|---|---|
| Client | 是（其他 Client） | 是 |
| Non-Client | 是 | **否** |
| EBGP | 是 | 是 |

“非非不传”指 Non-Client 学到的不再发给其他 Non-Client，不能误记为“Non-Client 的路由谁都不传”。

Client 不需要知道自己是 Client，反射关系只在 RR 上配置。

## 3. Originator_ID：路由回到发起者时丢弃

- 4 字节，可选非过渡属性；
- RR 第一次反射某路由时写入 AS 内路由发起者的 Router ID；
- 若已存在，不覆盖；
- BGP Speaker 收到路由发现 Originator_ID 等于本机 Router ID，则忽略。

它解决“路由经 RR 反射后重新回到原始发起者”的环路。

## 4. Cluster_List：记录路由经过哪些簇

- RR 反射前，把自己的 Cluster_ID 加到 Cluster_List 前端；
- RR 收到路由，若 Cluster_List 已包含本机 Cluster_ID，则丢弃；
- 作用类似 AS 内反射路径记录。

同一集群部署多台备份 RR 时，通常必须配置**相同 Cluster_ID**，使路由在集群间反射时能识别并防环。不同集群则应按设计使用不同 Cluster_ID。

## 5. 备份 RR 与分级 RR

### 5.1 备份 RR

目的：避免单 RR 故障。Client 可同时与多台 RR 建 IBGP：

- 同簇 RR 使用相同 Cluster_ID；
- Client 可接收多份反射路由并按 BGP 选路；
- 不是简单把两台 RR 配成不同 Cluster 就能实现同簇防环。

### 5.2 分级 RR

下级 RR 可作为上级 RR 的 Client，形成分层反射：

- 每级都按来源角色执行反射规则；
- Originator_ID 只在第一次反射时创建，后续不覆盖；
- Cluster_List 逐级追加，防环路径变长；
- BGP 选路中较短 Cluster_List 通常更优（在前面条件相同后比较）。

## 6. RR 对下一跳和业务路径的影响

RR 通常只反射控制面路由：

- 默认不改变 BGP Next-Hop；
- 数据流量不必经过 RR；
- 若在 RR 上不当配置 next-hop-local，可能把流量引向 RR，造成次优或黑洞；
- RR 也应避免只凭控制面位置判断数据面路径。

Client 已全互联时，可在支持的产品上关闭 Client 间反射（如 `undo reflect between-clients`）减少重复更新；Client 与 Non-Client 间反射仍可继续。

## 7. 联盟：把大 AS 划成多个子 AS

联盟（Confederation）将对内的大 AS 划为多个 Member-AS：

- 子 AS 内仍需 IBGP 全互联或部署 RR；
- 子 AS 间使用联盟 EBGP；
- 对外仍呈现统一的 Confederation ID；
- 子 AS 号通过 AS_CONFED_SEQUENCE/SET 记录，离开联盟时剥离。

联盟内许多属性处理更接近 IBGP：

- Local_Pref 可在联盟内传播；
- Next-Hop、MED 等按联盟规则保留/处理；
- 不能把它简单当成普通公网 EBGP 的 AS_Path 增长。

配置要素：

```text
confederation id <对外统一AS>
confederation peer-as <其他成员子AS...>
```

## 8. RR 与联盟对比

| 对比 | RR | 联盟 |
|---|---|---|
| 主要机制 | 放宽 IBGP 水平分割并反射 | 划分子 AS，子 AS 间类 EBGP |
| 对外 AS 数 | 一个 | 一个 |
| 新增防环属性 | Originator_ID、Cluster_List | AS_CONFED_SEQUENCE/SET |
| 配置复杂度 | 通常较低 | 较高，需要重规划 AS/邻居 |
| 可组合性 | 可在联盟子 AS 内使用 RR | 子 AS 内可部署 RR |

## 9. 进阶自测

### 题 1【单选】RR 从 Non-Client 学到最佳路由后应？

A. 反射给所有 Client，不给其他 Non-Client  
B. 反射给所有 Non-Client，不给 Client  
C. 谁都不传  
D. 只发给 EBGP

> **答案：A。**“非非不传”，但仍传给 Client。

### 题 2【多选】关于 Originator_ID，正确的是？

A. 首次反射时写入路由发起者 Router ID  
B. 已存在则后续 RR 不覆盖  
C. 收到值等于本机 Router ID 时忽略  
D. 用于替代所有 AS_Path 功能

> **答案：ABC。**它负责 RR 场景防环，不替代 AS 间 AS_Path。

### 题 3【单选】同一集群部署两台备份 RR，防环角度通常应？

A. 配置相同 Cluster_ID  
B. 必须配置不同 Cluster_ID  
C. 删除 Originator_ID  
D. 把所有路由下一跳改为 RR

> **答案：A。**同簇标识保证 Cluster_List 能识别回流。

### 题 4【多选】关于 RR 数据路径，正确的是？

A. RR 可只反射路由，不承载客户流量  
B. 默认不应随意改 Next-Hop  
C. RR 必须成为所有业务的转发中心  
D. 错误 next-hop-local 可能造成次优/黑洞

> **答案：ABD。**控制面反射不等于数据面中转。

### 题 5【单选】联盟对外呈现为？

A. 每个子 AS 都作为独立公网 AS  
B. 一个统一 Confederation ID  
C. 不使用任何 AS 号  
D. 只能使用私有 VLAN ID

> **答案：B。**子 AS 信息离开联盟时剥离。

### 题 6【多选】RR 与联盟的正确比较包括？

A. 都用于解决 IBGP 扩展问题  
B. 联盟子 AS 内也可部署 RR  
C. RR 依靠 Cluster_List，联盟依靠 AS_CONFED 属性防环  
D. 联盟完全不需要任何 IBGP 设计

> **答案：ABC。**联盟子 AS 内仍需全互联或 RR。

## 参考资料

- [华为：配置 BGP 路由反射器](https://support.huawei.com/enterprise/zh/doc/EDOC1100569454/e00b4eb)

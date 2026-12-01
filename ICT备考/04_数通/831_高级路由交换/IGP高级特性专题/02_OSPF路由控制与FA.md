# 02 · OSPF 路由控制与 FA

## 1. 路由汇总：在哪台设备、对哪类路由

| 类型 | 配置位置 | 作用对象 | 对外表现 |
|---|---|---|---|
| ABR 汇总 `abr-summary` | ABR | 某区域内的区域间路由 | 向其他区域发布汇总 Type 3，而不是所有明细 |
| ASBR 汇总 `asbr-summary` | ASBR | 引入的外部路由 | 将多条外部明细聚成 Type 5/7 汇总 |

价值：

- 减少 LSDB、路由表和 SPF 处理规模；
- 将明细链路震荡限制在较小范围；
- 便于按区域/业务规划地址。

注意：

- 汇总不会自动删除本机原有明细路由；
- 其他区域只看到汇总时，必须保证到汇总发起者的路径合理；
- 不连续地址、错误汇总可能引发次优或黑洞，通常需结合本地 discard/空路由等防环机制理解。

## 2. 路由过滤与 LSA 过滤不是一回事

| 方式 | 作用点 | 是否影响本机 LSDB | 是否影响其他设备 |
|---|---|---|---|
| `filter-policy import` | OSPF 路由计算后进入本机路由表 | 通常不删除相关 LSA | LSA 仍可传播，其他设备可能照常算路由 |
| `filter-policy export` | ASBR 将外部路由引入 OSPF 时 | 控制是否生成相应外部 LSA | 影响其他设备能否收到外部路由 |
| ABR 区域 `filter import/export` | 区域间 Type 3 LSA 发布/接收 | 过滤相应 Type 3 信息 | 影响区域间路由传播 |
| 接口 LSA 输出过滤等 | 控制向特定邻居/接口发送的 LSA | 可造成邻居 LSDB 差异 | 需谨慎，链路状态网络通常要求数据库一致 |

经典现象：

```text
R2 配 filter-policy import 拒绝某前缀
R2 LSDB：仍有对应 LSA
R2 路由表：没有该路由
R3：仍可能从 R2 收到 LSA 并算出路由
```

因此题目问“只影响本机路由、不影响邻居”时，通常是 import 路由过滤；问“阻止 Type 3 跨区域传播”时，应在 ABR 做区域过滤。

## 3. 缺省路由发布

| 区域 | 常见发布方式 | LSA |
|---|---|---|
| 普通区域 | ASBR `default-route-advertise` | Type 5 |
| Stub/Totally Stub | ABR 自动产生 | Type 3 |
| NSSA | 按 `nssa default-route-advertise` 与设备角色/条件产生 | Type 7 |
| Totally NSSA | ABR 自动产生区域间默认路由，部分实现还涉及 Type 7 | Type 3 优先理解 |

普通区域不带 `always` 时，ASBR 通常要求本机存在符合条件的激活非本 OSPF 进程缺省路由；`always` 则无论本机是否有该缺省路由都发布。

`import-route` 不应被当成发布 OSPF 缺省路由的通用替代，缺省发布有专门命令与条件。

## 4. FA 转发地址解决什么问题

### 4.1 次优路径示例

```text
R1（运行OSPF）— 共享以太网 — ASBR — 外部网关G
```

ASBR 把一条下一跳为 G 的静态路由引入 OSPF：

- 若 Type 5 LSA 的 FA=0，R1 通常先把流量发给 ASBR，再由 ASBR 发给 G；
- 若 R1、ASBR、G 都在同一广播网络，这会多绕一次 ASBR；
- FA=G 时，R1 可直接按到 G 的路径转发，避免次优。

FA 不是外部目的前缀本身，而是“到该外部前缀应直接使用的转发下一跳”。

## 5. Type 5 FA 非零的典型条件

常见华为文档口径要求同时满足：

1. ASBR 连接外部网络的下一跳接口已启用 OSPF，下一跳地址落在 OSPF 发布范围内；
2. 该接口未配置 Silent-Interface；
3. 该接口 OSPF 网络类型为 Broadcast 或 NBMA，而非 P2P/P2MP；
4. 接收方能通过合格的区域内/区域间路由到达 FA。

若条件不满足，FA 置 0，流量按 ASBR 转发。

> 因此“FA=0 一定表示配置错误”是错的。P2P 或 Silent 接口场景下 FA=0 可能完全正常。

## 6. FA 非零但路由不生效

接收方不是盲目使用 FA：

- 需要能到达 FA；
- 到 FA 的路径需满足 OSPF 对路由类型的要求，避免通过外部路由递归形成不稳定/环路；
- 若 FA 不可达或递归不合格，相应外部路由可能不进入路由表。

排障顺序：

```text
Type 5/7 LSA 是否存在 → FA 值 → 到 ASBR 的路由 → 到 FA 的区域内/区域间路由 → 最终下一跳
```

## 7. 进阶自测

### 题 1【单选】R2 配置 `filter-policy import` 拒绝前缀 X 后，最合理的是？

A. R2 LSDB 必无 X 的 LSA  
B. R2 可不把 X 加入路由表，但相关 LSA 仍可能传给 R3  
C. 全网所有设备必无 X  
D. 该命令只过滤物理报文

> **答案：B。**路由过滤与 LSA 传播分离。

### 题 2【单选】要限制 Type 3 LSA 在区域间传播，应优先在何处配置？

A. 任意终端  
B. ABR 的区域过滤  
C. 仅 ASBR 的 BGP 视图  
D. DHCP 服务器

> **答案：B。**ABR 负责区域间 Type 3 生成与发布。

### 题 3【多选】Type 5 FA 非零的常见条件包括？

A. 外部下一跳接口启用 OSPF  
B. 接口未配置 Silent  
C. 网络类型为 Broadcast/NBMA  
D. 所有接口必须为 P2P

> **答案：ABC。**P2P 不满足该典型非零条件。

### 题 4【单选】FA=0 时，域内设备到该外部前缀通常？

A. 先向 ASBR 转发  
B. 直接丢弃  
C. 必须使用默认路由  
D. 自动建立 BGP 邻居

> **答案：A。**FA 非零才可能直接按指定外部下一跳转发。

### 题 5【多选】FA 非零但外部路由未加表，可能原因有？

A. FA 不可达  
B. 到 FA 的路由类型/递归不满足要求  
C. 路由策略过滤  
D. 只要把 FA 改成 0.0.0.0 就必然所有问题消失

> **答案：ABC。**FA=0 改变转发路径，不是通用修复，且可能失去次优优化。

### 题 6【单选】ABR 与 ASBR 汇总的正确对应是？

A. ABR 汇总主要影响 Type 3，ASBR 汇总主要影响外部 Type 5/7  
B. 两者都只能汇总直连物理接口  
C. ASBR 汇总只产生 Type 1  
D. ABR 汇总就是 BGP 聚合

> **答案：A。**设备角色决定能对哪类 OSPF 信息做汇总。

## 参考资料

- [华为：OSPF 路由过滤](https://support.huawei.com/enterprise/zh/doc/EDOC1100305532/8d3f1a6c)
- [华为：OSPF 缺省路由发布](https://support.huawei.com/enterprise/zh/doc/EDOC1100410541/e546914f)
- [华为：OSPF FA 地址](https://support.huawei.com/enterprise/zh/knowledge/EKB1000058806)

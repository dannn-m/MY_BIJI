# 02 · BGP 路由控制与聚合

## 1. 先分清“过滤、改属性、改下一跳”

| 目标 | 常用工具 | 结果 |
|---|---|---|
| 控制路由收发 | ip-prefix、as-path-filter、community-filter、route-policy、filter-policy、ORF | 决定哪些 NLRI 被接受/发布 |
| 改变选路 | Preferred-Value、Local_Pref、MED、AS_Path Prepend、Origin、IGP Cost | 同前缀候选路径重新排序 |
| 改变下一跳 | next-hop-local、策略 apply next-hop | 解决可达性或引导流量 |
| 控制传播范围 | Community、AS_Path、RR/联盟设计 | 决定路由传到哪里 |

过滤不是选路：被过滤的路由根本不参与比较；属性修改则通常保留多条候选，再按选路规则决定。

## 2. 华为 BGP 常见选路顺序

不同产品文档对本地始发、RR 后续细分可能有差异，但常用主线如下：

1. 下一跳不可达的路由不参与有效最优比较；
2. **Preferred-Value 越大越优**（华为本地属性，默认通常 0，不向邻居传播）；
3. **Local_Pref 越大越优**（默认 100，AS 内传播）；
4. 本地始发路由优先（本地聚合/Network/Import 等再按规则）；
5. **AS_Path 越短越优**；
6. Origin：IGP > EGP > Incomplete（`i > e > ?`）；
7. **MED 越小越优**，默认主要比较来自同一相邻 AS 的路由；
8. EBGP 优于联盟 EBGP，优于 IBGP；
9. 到 Next-Hop 的 IGP Metric 越小越优；
10. Cluster_List 越短越优；
11. Originator_ID/Router ID/Peer 地址等依次作为最后的平局裁决。

做题必须按顺序：Local_Pref 已分胜负，就不应继续拿 AS_Path 或 Router ID 解释。

## 3. 常用属性的传播范围与方向

| 属性/手段 | 越大/越小越优 | 传播范围 | 常见使用 |
|---|---|---|---|
| Preferred-Value | 大 | **仅本机** | 入方向设置，精确控制本机选路 |
| Local_Pref | 大 | 本 AS/联盟内 | 控制整个 AS 的出口偏好 |
| MED | 小 | 可向相邻 AS 传递，但比较规则受限 | 影响对方进入本 AS 的入口 |
| AS_Path Prepend | 路径越长越不优 | EBGP 传播 | 让某入口/出口路径更不优 |
| IGP Next-Hop Cost | 小 | 本 AS 内部 | 当前面属性相同，选择更近的 BGP 下一跳 |

MED 默认不随意跨不同相邻 AS 比较；需要 `compare-different-as-med` 等额外配置时，必须理解可能带来的路由一致性风险。

## 4. Next-Hop 与 next-hop-local

EBGP 学到的路由进入 IBGP 时，Next-Hop 默认常保持为外部邻居地址。AS 内其他设备若没到该地址的 IGP 路由，即使 BGP 路由存在也不可用。

两种解决：

1. 把外部下一跳网段发布进 IGP；
2. 向 IBGP 发布时配置 `peer ... next-hop-local`。

RR 场景不能机械在所有 peer 上配 next-hop-local，否则可能把业务错误引向 RR。

## 5. Community：给路由分组打标

常见格式 `AA:NN`，配合 community-filter 与 route-policy：

```text
发送侧：apply community 65000:100
发送前：peer ... advertise-community
接收侧：匹配 65000:100 → apply local-preference ...
```

公认团体：

| 属性 | 传播限制 |
|---|---|
| Internet | 默认可正常传播 |
| No_Export | 不向 AS 外 EBGP peer 发布 |
| No_Advertise | 不向任何 peer 发布 |
| No_Export_Subconfed | 不向联盟外发布 |

注意：路由打上 Community 不等于对端自动收到，通常需 `advertise-community`；对端还需配置匹配策略才有控制效果。

## 6. BGP 聚合：不仅是“少发几条”

```text
aggregate 10.0.0.0 255.255.248.0 detail-suppressed
```

| 参数/机制 | 作用 |
|---|---|
| `detail-suppressed` | 抑制明细，只发布聚合 |
| `as-set` | 聚合中保留明细 AS 的集合信息，增强防环与路径信息完整性 |
| `suppress-policy` | 只抑制指定明细，其他明细仍发布 |
| `attribute-policy` | 修改聚合路由属性 |
| `origin-policy` / `as-set` 相关条件 | 控制哪些明细参与特定聚合行为 |

AS_SET 中多个 AS 作为集合，在 AS_Path 长度计算中通常按 1 段处理，不等于逐个增加长度。使用 as-set 后，明细变化可能引起聚合属性变化，应评估稳定性。

聚合的风险：

- 明细全撤销时聚合也应撤销；
- 若聚合覆盖了实际不可达的地址空间，可能形成黑洞；
- 本地通常需要有相应防环/丢弃语义，不能把汇总当成“凭空创造可达性”。

## 7. ORF 与策略协作

ORF（Outbound Route Filtering）让本端把希望接收的前缀条件告知对端，对端在出口方向过滤：

- 减少不必要的 Update；
- 降低链路和对端 CPU 压力；
- 仍要确认本端入方向策略，不能把 ORF 当成两个方向自动一致。

## 8. 进阶自测

### 题 1【单选】两条路由其他条件相同，A 的 Local_Pref=200，B 的 AS_Path 更短但 Local_Pref=100。通常选？

A. A，因为 Local_Pref 先于 AS_Path 且越大越优  
B. B，因为 AS_Path 永远最先比较  
C. 比较 MAC  
D. 必然负载分担

> **答案：A。**先比较 Local_Pref，已分胜负不再看 AS_Path。

### 题 2【多选】关于 Preferred-Value 与 Local_Pref，正确的是？

A. Preferred-Value 仅本机有效  
B. Local_Pref 可在 AS 内传播  
C. 两者通常都是越大越优  
D. Preferred-Value 会写入 EBGP Update 传给所有 AS

> **答案：ABC。**Preferred-Value 不跨设备传播。

### 题 3【单选】IBGP 中 BGP 路由存在但 Next-Hop 不可达，合理处理是？

A. next-hop-local 或让原下一跳经 IGP 可达  
B. 增大 AS_Path  
C. 设置 No_Advertise  
D. 删除所有路由

> **答案：A。**先保证下一跳递归有效。

### 题 4【多选】关于 Community，正确的是？

A. 可用于批量打标和策略匹配  
B. 常需 advertise-community 才向 peer 发送  
C. No_Advertise 表示不发给任何 peer  
D. No_Export 表示禁止在本 AS 内传播

> **答案：ABC。**No_Export 限制向 AS 外，不是禁止 AS 内。

### 题 5【多选】关于 BGP 聚合，正确的是？

A. detail-suppressed 可只发聚合  
B. as-set 可保留 AS 集合信息  
C. suppress-policy 可有选择地抑制明细  
D. 聚合后所有明细路径属性必然逐项原样保留

> **答案：ABC。**聚合会抽象路径信息，as-set 也不是逐条完整保留所有属性。

### 题 6【单选】ORF 的主要价值是？

A. 让对端按本端需求在出方向过滤，减少无效 Update  
B. 代替 TCP 三次握手  
C. 分配 MPLS 标签  
D. 自动配置 VRRP

> **答案：A。**ORF 是 BGP 路由过滤协作能力。

## 参考资料

- [华为：BGP 配置指南](https://support.huawei.cn/enterprise/zh/doc/EDOC1100410510/16119b7a)

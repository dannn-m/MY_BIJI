# 831 · BGP 高级特性 题库考点

> 对应题量约 25。安全（认证/GTSM）、ORF、对等体组、BFD 联动。

## 1. 对等体组
- 相同配置的对等体加入一个组，**批量配置**，简化管理、提高发布效率
- 配置 **IBGP 对等体组时不需指定 AS 号**（组内同 AS）
- EBGP 对等体组需指定 AS

## 2. 安全
| 机制 | 要点 |
|---|---|
| **MD5 认证** | 生成**单一密码**，需**人工更换** |
| **Keychain 认证** | **一组密码**，可**自动切换**，适合高安全场景 |
| **GTSM** | 检测 IP 头 TTL 范围，`peer x.x.x.x valid-ttl-hops n` → 合法 TTL ∈ **[255−n+1, 255]** |

- GTSM 示例：valid-ttl-hops 100 → 合法 TTL ≥ **156**
- EBGP 邻居建不起来的原因：TCP 不通、AS 号错、认证错；**不是** Router ID 和接口 IP 不一致，**不是** Keepalive/Hold 不一致（会协商）

## 3. ORF（Outbound Route Filtering）
- **基于前缀**的 ORF：把本端配置的**入口策略**通过**路由刷新报文**发给邻居，邻居据此构造**出口策略**，发送时就过滤
- 减少无用路由传输

## 4. AS-Path-Filter
- AS_Path 是 BGP **私有属性**，`if-match as-path-filter` **仅对 BGP 路由有效**
- `ip as-path-filter 1 deny .*` → 拒绝所有
- `ip as-path-filter 1 deny 00$` → 匹配 AS_Path 以 00 结尾
- `^6500` 匹配开头；`_65001_` 包含

## 5. 路由策略
- BGP `filter-policy acl-number import`：acl-number **2000–2999**（基本 ACL；说 2000–3999 是错的）
- 路由策略匹配路由应用**基本 ACL**（高级 ACL 的目的/端口对路由无意义）
- `filter-policy`、`route-policy` 都可过滤 BGP 路由

## 6. BFD 联动与邻居超时
- **检测时间 = detect-multiplier × 报文间隔**。`min-tx 1000 / min-rx 1000 / detect-multiplier 6` → 1000ms × 6 = **6s**
- 上面这套参数（1000×6）配在 **BGP 进程**上：无论 EBGP 直连还是 IBGP over Loopback，链路断后都是 **6s** 邻居 down（BFD 检测到即刻通知 BGP）
- **BGP 没开 BFD、只有 OSPF 开了 BFD**：OSPF 能毫秒级感知，但 BGP 感知不到 → 只能等 **Hold Time 180s**（BGP 缺省 Keepalive 60s，Hold = 3 倍）。这是题库最常挖的坑，看清 BFD 开在**哪个协议**上
- 干扰项固定是 **3s / 40s / 60s / 180s**：6s 那个参数一定配 detect-multiplier **6**；如果题干里 detect 是 3，答案才是 3s
- BGP 缺省 Keepalive 60s / Hold 180s

## 7. 其他
- **IBGP 与 EBGP 之间不能形成负载分担**（正确）
- RR 反射时若路由没有 Cluster_List，RR 把**本地 Cluster ID 加入**（正确）
- Next_Hop 是**公认必遵**属性
- MP_REACH_NLRI 地址族域 = AFI（2 字节）+ SAFI（1 字节）；IPv4 SAFI=1，IPv6 SAFI=2，VPNv4 SAFI=128
- IPv6 路由撤销用 **MP_UNREACH_NLRI**，不是 MP_REACH_NLRI
- EBGP 直连通告 IPv6 路由，对端下一跳 = **对端接口 IPv6 地址**
- 选路场景：AS_Path 短者优先；Community 过滤；import 静态路由优先级

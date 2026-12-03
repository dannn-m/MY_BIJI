# 831 · IS-IS IPv6 与高级特性 题库考点

> 对应题量约 30。重心：多拓扑、缺省路由、LSP 分片、过载、收敛加速。

## 1. IS-IS 支持 IPv6 的改动
- **多拓扑（MT）** 新增 **229 号 TLV**（MT TLV）
- 在 **129 号 TLV** 新增 NLPID，IPv6 的 NLPID = **142**
- **不是**把 Hello 源 IP 改成链路本地地址（这是干扰项）
- 两接口 IPv6 **前缀长度不同也能建邻居**
- `ipv6 summary 2000::/64` 做聚合后，路由表有聚合路由，明细被抑制

## 2. 缺省路由（default-route-advertise always level-1）
- 只有 **Level-1 路由器**会收到缺省；**Level-2 路由器没有**
- 发命令的 L1-2 路由器自己路由表**没有**缺省（always 不要求自身存在缺省）
- L1 路由器缺省的下一跳 = 发通告的那台 L1-2
- 两台 L1-2 都发 → L1 路由器有**两条等价缺省**
- 学到缺省 ≠ 一定能 ping 通（要看下一跳是否可达、对端是否有回程）
- `attached-bit advertise never` → 让 L1 **不生成**缺省
- `default-route-advertise always level-2` 则反过来：L2 有，L1 没有

## 3. 路由渗透
- `import-route isis level-2 into level-1`：把 L2 路由渗到 L1
- 渗透后 L1 路由器可学到其他区域明细；多台渗透点 → 可能次优路径

## 4. LSP
- 刷新周期 **900s**
- 开销 narrow 模式最大 **63**（wide 可到 2^24）
- LSP 分片由 LSP Number 标识，**1 字节**，一个进程最多 **256** 个分片；不够就加**附加系统 ID（虚拟系统）**扩展
- `set-overload` 过载位：重启后缺省 **600s** 退出
- 从 LSP 可推断：是否 DIS（有伪节点 LSP）、接口开销、邻居；**不能**推断引入了几个外部网段

## 5. 收敛加速
| 特性 | 要点 |
|---|---|
| **I-SPF / PRC** | 只重算变化部分；PRC 不算节点路径，按 I-SPF 算出的 SPT 更新路由 |
| **LSP 快速扩散** | 收到更新的 LSP 立即扩散，不等定时器 |
| **BFD 联动** | 广播网**只在 DIS 和非 DIS 之间**建 BFD 会话，非 DIS 之间不建 |
| **Auto FRR** | 提前算备份路径；主路径断立即切 |
| **nexthop weight** | 等价路由中调某条的优先级 |

## 6. 与 BGP 混合场景（多题）
- IS-IS 作 IGP，R2、R5 做 IBGP RR 或双出口；缺省路由走 L1-2
- 选路：BGP 路由优于 IS-IS 缺省；等价时看下一跳

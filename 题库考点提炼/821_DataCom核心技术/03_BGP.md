# 821 · BGP 题库考点

> 对应题量约 90，821 第二大主题。核心是"属性分类 → 选路顺序 → RR/联盟 → 聚合"。

## 1. 基础与报文
- 传输层 **TCP 179**（不是 UDP、不是 17）
- 四种报文：**Open、Update、Keepalive、Notification**
  - Open 携带：Router ID、Hold Time、本地 AS 号、版本号
  - Update **必带 AS_Path 和 Next_Hop**（可能还有 Origin），**不含本端 AS 号**
  - Notification 是**出错通知**，不是请求重发路由
- Keepalive 默认 **60s**，Hold Time **180s**；两端 Hold Time 不一致 → 取**较小值**，正常建邻居
- **增量更新、触发更新，不周期性更新**
- 一台路由器只能有 **1 个 BGP 进程**；改 Router ID 会**重置对等体**
- Router ID 选举：手工 > Loopback 最大 IP > 物理口最大 IP
- 收到不可达路由 → **仍接收并加入 BGP 表**，靠下一跳迭代解决；迭代可能迭代到错误路径，需加限制
- BGP **可以负载分担**；路由振荡可用聚合等手段抑制

## 2. 状态机
```
Idle → Connect → OpenSent → OpenConfirm → Established
```
- **Connect**：启动连接重传定时器，超时继续尝试 TCP
- **OpenSent**：检查 Open 的 AS 号、版本、认证；有错 → 发 Notification 回 Idle

## 3. 对等体与下一跳
- EBGP 缺省最大跳数 **1**；非直连 EBGP 必配三件：`peer as-number`、`peer ebgp-max-hop`、`peer connect-interface`
- IBGP 通告给 IBGP 时**下一跳不变** → 用 `peer next-hop-local` 改为自己（防黑洞）
- EBGP 向 IBGP 通告非标签路由时**下一跳也不变**（题说"设为自己"是错的）
- IBGP 防环靠**水平分割**，**不是** AS_Path；AS_Path 只防 EBGP 环
- Peer 命令指定的地址要**路由可达且 TCP 能建**（不是 UDP）

## 4. 属性分类（必背）
| 类别 | 属性 | 特点 |
|---|---|---|
| 公认必遵 | **Origin、AS_Path、Next_Hop** | 每个 Update 必带 |
| 公认任意 | **Local_Preference、Atomic_Aggregate** | 可带可不带 |
| 可选过渡 | **Community、Aggregator** | 不识别也继续携带传下去 |
| 可选非过渡 | MED | 不识别就丢弃 |

- 收到不认识但仍要传给其他对等体 → **Community**（可选过渡）

## 5. 属性详解
| 属性 | 方向 | 规则 |
|---|---|---|
| Origin | 越小越优 | **IGP(i) > EGP(e) > Incomplete(?)**；network 引入=IGP，import 引入=Incomplete |
| Local_Pref | **越大越优** | 控制**流量出 AS**；只在 AS 内（IBGP 间）传，传递中不变（除非策略）；默认 100 |
| MED | **越小越优** | 控制**流量进 AS**；只比较来自**同一相邻 AS**的路由；不传给第三方 AS；IBGP 传递时保留；默认 **0** |
| AS_Path | 越短越优 | 通告给 **EBGP 加本 AS**；通告给 **IBGP 不变**；AS_Confed_Sequence 不计长度 |
| Next_Hop | — | **不一定是邻居接口 IP** |
| Community | — | **Internet** 团体向**所有**对等体发；路由标记，简化策略 |

## 6. 选路顺序（从高到低）
```
PrefVal（华为私有，最高）
> Local_Pref（越大越优）
> 本地起源（手动聚合 > 自动聚合 > network > import > 对等体学到）
> AS_Path 最短
> Origin（IGP > EGP > Incomplete）
> MED（越小越优）
> EBGP 优于 IBGP
> IGP 到下一跳最近
> Cluster_List 最短
> Router ID 最小
```
- 选路**先比较 PrefVal**；PrefVal 是华为设备私有属性
- 本地多条同前缀路由，优先级最高的是**手动聚合**

## 7. RR 与联盟
**路由反射器 RR 规则**
- 从**非客户**学到的 → 只发给客户
- 从**客户**学到的 → 发给所有（非客户、客户、EBGP）
- 从 **EBGP** 学到的 → 发给所有非客户和客户
- 只反射自己使用的**最优**路由
- 反射时把 RR 的 **Cluster_ID 加入 Cluster_List** 防环

**联盟**
- 把一个 AS 划成多个子 AS；子 AS 内 IBGP，子 AS 间 EBGP
- **所有成员设备都要重新配置**；适用大规模网络
- AS_Confed_Sequence **不计入** AS_Path 长度

## 8. 聚合与引入
- `aggregate` 手动聚合，可配 `suppress-policy` 抑制明细；手动聚合**可以**控制聚合路由属性
- `as-set` 生成 **AS_Set 属性（无序）**，防聚合环路
- **IPv6 不支持自动聚合**，只支持手动
- 引入 BGP 默认 preference **255**（题说 200 是错的）
- `import` 可引：直连、OSPF、IS-IS、Static
- `network` 引入时**可以**调用 Route-Policy
- BGP 全部引入 IGP 的风险：路由震荡、破坏 BGP 防环、低端设备装不下、影响 IGP 运行

## 9. 策略工具
- `ip as-path-filter` 匹配 AS_Path；`_65001_` 表示包含 65001
- `apply as-path`：**additive 追加**，**overwrite 覆盖**
- Route-Policy **不能** `if-match local-preference`（华为不支持）

## 10. MP-BGP
- 扩展 BGP-4 支持 IPv6、组播、VPN；**支持组播路由**
- 向后兼容：支持 MP-BGP 的路由器可与只支持 BGP-4 的交互

## 11. 属性与描述配对（拖拽题）
- Origin → 路由起源
- Local_Pref → 判断流量**离开** AS 的最佳路由
- MED → 判断流量**进入** AS 的最佳路由
- Community → 路由标记，简化策略

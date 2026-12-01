# 06 · OSPF VPN 扩展：Superbackbone、Sham Link 与防环

> 官方考纲明确列出“OSPF VPN 扩展”。当 PE-CE 之间运行 OSPF 时，问题不再只是 RD/RT，而是：远端路由变几类 LSA、后门链路为什么抢流量、双归属怎样防止 OSPF↔BGP 环路。

## 1. 为什么普通 OSPF 模型不够用了

基本 MPLS VPN 中，PE-CE 路由与 MP-BGP 之间需要相互引入。若两端客户都运行 OSPF，还要考虑：

1. 客户希望把跨站点的路由仍看作同一 OSPF 域内的路由；
2. 客户站点间可能存在一条私有“后门链路”；
3. CE 双归属到两台 PE 时，PE 下发的 OSPF 路由可能经 CE 又回到另一台 PE，再引回 BGP；
4. MPLS 骨干与普通 OSPF Area 0 的逻辑关系需要定义。

OSPF VPN 扩展通过 Superbackbone、Domain ID、Sham Link、DN-bit 和 VPN Route Tag 解决。

## 2. MPLS Superbackbone：把 VPN 骨干看作高层骨干

### 2.1 逻辑模型

在 PE-CE 运行 OSPF 的 MPLS VPN 中：

- MPLS VPN 骨干可视为 OSPF 的超级骨干（Superbackbone），逻辑上类似 Area 0；
- PE 在 VPN 实例 OSPF 中承担 ABR/ASBR 性质的角色；
- 每个 Site 可运行自己的 OSPF 区域；
- 路由可沿 `Site OSPF → PE VRF → MP-BGP → 对端 PE VRF → Site OSPF` 传播。

PE-CE 可使用骨干或非骨干区域。若 Site 内部已有 Area 0，还需保证逻辑骨干连续性，某些设计会使用 Virtual Link；不能简单把客户所有区域随意拼接。

### 2.2 为什么路由类型重要

OSPF 通常偏好：

```text
区域内路由（Intra-area）
  > 区域间路由（Inter-area）
  > 外部路由（External，E1/E2 等还涉及自身比较）
```

如果远端站点的路由经 MPLS 骨干后被恢复为 Type 3，就表现为区域间路由；若恢复为 Type 5/7，则表现为外部路由。不同类型会直接影响客户选路。

## 3. Domain ID：决定远端 BGP 路由恢复成哪类 LSA

OSPF Domain ID 用来标识 OSPF 域。PE 将远端 BGP VPN 路由重新发布到本地 OSPF Site 时，会比较本地 Domain ID 与 BGP 路由携带的远端 Domain ID。

| Domain ID 关系 | 本地普通区域 | 本地 NSSA |
|---|---|---|
| 相同或兼容（包括两端均为 NULL 的情形） | 通常生成 **Type 3 Summary LSA**，形成区域间路由 | 按相应 NSSA 规则处理 |
| 不同 | 通常生成 **Type 5 External LSA** | 生成 **Type 7 NSSA LSA** |

理解方式：

- 同一 OSPF 域：骨干把路由当成域内跨区域信息，恢复为 Type 3；
- 不同 OSPF 域：对本地 OSPF 来说就是从外部引入，生成 Type 5/7。

Domain ID 是“是否属于同一 OSPF 域”的判断依据，**不是 RD，也不是 RT**：

| 名称 | 所属层面 | 作用 |
|---|---|---|
| RD | MP-BGP VPN 地址 | 区分重叠 IPv4 前缀 |
| RT | VPN 路由控制 | 控制 VRF 导入导出 |
| OSPF Domain ID | OSPF VPN 扩展 | 影响恢复为 Type 3 还是 Type 5/7 |
| VPN Route Tag | OSPF 防环 | 防止 Type 5/7 路由从 CE 回到另一 PE 形成环路 |

## 4. 后门链路为什么会导致流量“不走 MPLS”

拓扑：

```text
Site A — PE1 == MPLS VPN 骨干 == PE2 — Site B
   └──────── 客户自有后门 OSPF 链路 ────────┘
```

如果没有 Sham Link：

- 经后门链路学到的是 **区域内（Intra-area）路由**；
- 经 MPLS 骨干学到的一般是 **区域间（Inter-area）或外部路由**；
- OSPF 优先区域内路由，所以即使 MPLS 路径带宽更高、Cost 更低，仍可能优选后门链路。

这不是 MPLS 配错，而是 OSPF 路由类型优先规则在起作用。

## 5. Sham Link：让 MPLS 骨干路径也成为区域内路径

### 5.1 本质

Sham Link（伪连接）是同一 VPN 实例中两台 PE 之间的一条**逻辑点到点 OSPF 链路**。

建立后：

- 两台 PE 成为 Sham Link OSPF 邻居；
- 经 MPLS VPN 骨干传播的相关路由可以表现为区域内路由；
- 这样就能与后门链路在同一“Intra-area”层级比较 Cost；
- 管理员可通过 Sham Link Cost 让 MPLS 成为主用、后门成为备份，或按需求反向设计。

### 5.2 端点与可达性

常见实现要求：

- 每个 PE 在相应 VPN 地址空间中准备一个 `/32` Loopback 作为 Sham Link 端点；
- 两端点通过 VPN 骨干可达；
- Sham Link 是逻辑链路，不要求 PE 之间有额外物理直连；
- 端点路由的传递与依赖关系必须正确，避免 Sham Link 自己的可达性又错误依赖后门或待建立的邻居。

### 5.3 与普通 Virtual Link 的区别

| 对比 | Sham Link | OSPF Virtual Link |
|---|---|---|
| 主要场景 | MPLS VPN 中连接 PE，优化后门场景 | 修复普通 OSPF Area 0 不连续/区域到骨干连接问题 |
| 是否 VPN 实例内逻辑链路 | 是 | 否，普通 OSPF 机制 |
| 主要目的 | 让 VPN 骨干路径成为 Intra-area，与后门比较 Cost | 保证骨干逻辑连续性 |
| 是否等同于 MPLS LSP | 否，是 OSPF 逻辑邻居链路，底层依赖 VPN 可达 | 否 |

> Sham Link 不是“再给 PE 间建一条物理专线”，也不是 MP-BGP 邻居的替代；它是在已有 VPN 可达性之上提供 OSPF 区域内语义。

## 6. 双归属为什么会产生 OSPF↔BGP 环路

简化拓扑：一个 CE 同时连接 PE1、PE2，二者都运行 VPN 实例 OSPF。

1. PE1 从 MP-BGP 学到某私网路由，并引入 OSPF，向 CE 发 Type 3/5/7 LSA；
2. CE 正常泛洪该 LSA，PE2 也收到；
3. 若没有防环，PE2 可能把这条“从 CE 学回的 OSPF 路由”当成更优路由；
4. PE2 又把它引入 BGP，路由可能再次回到骨干；
5. BGP/OSPF 活跃路由相互替代，可能形成环路或路由振荡。

关键：**LSA 正常泛洪本身不是错误，错误的是 PE 把“自己曾经从 BGP 引入 OSPF 的信息”重新用于路由计算并引回 BGP。**

## 7. DN-bit：阻止 PE 使用从 CE 回来的下行 LSA

DN-bit 位于 LSA Options 字段中。

- PE 向 CE 发布 Type 3、Type 5、Type 7 LSA 时，将 DN 置 1；
- 其他类型 LSA 不置位；
- PE 的 OSPF VPN 实例收到 DN=1 的相应 LSA 后，在路由计算时忽略其路由信息；
- 这样可防止 PE 再从 CE 学到自己或另一 PE 从 BGP 下发到 Site 的路由。

需要特别区分：

- DN 检查影响的是 **PE 的 OSPF 路由计算**；
- 不等于 CE 必须删除该 LSA；
- 不等于 LSA 完全不能泛洪或不能出现在 LSDB；
- 普通 CE 可以保存并继续按 OSPF 规则处理。

某些特殊场景（例如特定 Option A 的 ASBR 间运行 OSPF）可能需要按产品设计解除 DN 检查，否则合法路由会被忽略。但解除防环可能引入环路，不能作为普通故障的通用“修复命令”。

## 8. VPN Route Tag：Type 5/7 的另一道防环

PE 根据收到的 BGP 私网路由生成 Type 5/7 LSA 时，可携带 VPN Route Tag：

- PE 发现 LSA 的 VPN Route Tag 与本机配置/计算值相同，就忽略其路由信息；
- 防止这类外部路由在双归属 Site 中从另一 PE 回流；
- 它是本地防环概念，不是通过 BGP 扩展团体属性端到端传递的 RT；
- 某些产品默认可依据 BGP AS 号计算，也可通过 `route-tag` 配置。

与 DN-bit 的关系：

| 机制 | 主要保护对象 | 核心判断 |
|---|---|---|
| DN-bit | PE 下发的 Type 3/5/7 | PE 对 DN=1 的相应 LSA 不用于路由计算 |
| VPN Route Tag | Type 5/7 外部路由 | Tag 与本地相同则忽略，防回流 |

Type 5/7 可同时受到两种机制保护，不应理解成“有 DN 就绝对不需要 Tag”。

## 9. 三种故障的快速定位

### 9.1 远端路由类型不符合预期

检查：

1. 两端 OSPF Domain ID 是否相同/兼容；
2. 本地区域是否 NSSA；
3. 该路由是否确实经过 MP-BGP，而不是本地后门链路；
4. PE 是否按预期把 BGP 路由引入 VPN 实例 OSPF。

### 9.2 流量总走后门链路

检查：

1. 后门学到的是否 Intra-area；
2. MPLS 学到的是否 Inter-area/External；
3. 是否该部署 Sham Link；
4. Sham Link 是否 Up、端点是否可达、Cost 是否合理。

### 9.3 双归属下路由振荡或学习异常

检查：

1. PE 下发的 Type 3/5/7 是否正确设置 DN；
2. PE 是否因 DN=1 忽略合法 LSA（特殊 Option A 等场景）；
3. Type 5/7 的 VPN Route Tag 是否一致且符合设计；
4. 是否存在绕过这些机制的其他路由域双向引入。

## 10. 进阶自测题

### 题 1【单选】在 OSPF VPN 扩展中，本地与远端 Domain ID 相同/兼容，PE 将远端 BGP 路由发布到普通 OSPF 区域时通常生成？

A. Type 1 LSA  
B. Type 2 LSA  
C. Type 3 LSA  
D. Type 5 LSA

> **答案：C。**同一 OSPF 域通常恢复为区域间 Type 3 路由。

### 题 2【多选】Domain ID 不同，PE 向本地 OSPF Site 发布远端 BGP 路由时，可能生成？

A. 普通区域的 Type 5  
B. NSSA 的 Type 7  
C. 所有区域都只能 Type 1  
D. 类型还受本地是否 NSSA 影响

> **答案：ABD。**不同域按外部路由恢复，普通区域 Type 5、NSSA Type 7。

### 题 3【单选】MPLS 路径带宽和 Cost 都更优，但 CE 仍优选后门链路。最可能原因是？

A. 后门学到 Intra-area，而 MPLS 学到 Inter-area/External  
B. RD 不一致  
C. LDP 使用 TCP 646  
D. 私网标签为动态分配

> **答案：A。**OSPF 先比较路由类型，不能只看 Cost。

### 题 4【多选】关于 Sham Link，正确的是？

A. 是 PE 间 VPN 实例内的逻辑点到点 OSPF 链路  
B. 可使 MPLS 骨干路径具备 Intra-area 语义  
C. 可通过 Cost 控制它与后门链路的选路  
D. 它要求两台 PE 必须增加一条物理直连线

> **答案：ABC。**Sham Link 是逻辑链路，底层利用 VPN 可达性。

### 题 5【单选】Sham Link 与普通 Virtual Link 的主要区别是？

A. 两者都只用于接口 MTU 修复  
B. Sham Link 用于 MPLS VPN 后门等场景，Virtual Link 主要解决骨干逻辑连续性  
C. Sham Link 就是 MP-BGP 会话  
D. Virtual Link 用来分配 VPN 标签

> **答案：B。**二者都是 OSPF 逻辑机制，但目的不同。

### 题 6【多选】关于 DN-bit，正确的是？

A. PE 向 CE 发布 Type 3/5/7 时可置位  
B. PE 路由计算时可忽略 DN=1 的相应 LSA  
C. DN=1 表示该 LSA 在任何设备上都不得存在 LSDB  
D. 主要用于避免 BGP→OSPF→BGP 的回流环路

> **答案：ABD。**DN 主要影响 PE 路由计算，不是全网禁止泛洪/存储。

### 题 7【单选】VPN Route Tag 主要用于？

A. 代替 RD 区分地址  
B. 防止 Type 5/7 在双归属场景回流形成环路  
C. 作为公网 LDP 标签  
D. 决定 CAPWAP 转发模式

> **答案：B。**它与 RT/RD/公网标签均不同。

### 题 8【多选】某 PE 收到 CE 泛洪的 Type 5 LSA，LSDB 中存在但 PE 没用它算路由。合理原因包括？

A. DN-bit 置位  
B. VPN Route Tag 与本地相同  
C. 只要有 LSDB 就必须算路由，因此不可能  
D. 这可能是正常防环行为，而不是 LSA 丢失

> **答案：ABD。**“LSDB 有但路由表无”在 OSPF VPN 防环中可以是预期现象。

## 参考资料

- [华为：OSPF VPN 扩展、Domain ID 与防环](https://support.huawei.com/enterprise/zh/doc/EDOC1100247735/2e3eb6b4)
- [华为：OSPF Sham Link](https://support.huawei.cn/enterprise/zh/doc/EDOC1100143081/37542822)
- [华为：VPN Route Tag 命令说明](https://support.huawei.cn/enterprise/zh/doc/EDOC1100365385/830fa974)

# MPLS 技术 · 831 专题总纲

> 考纲占比：H12-831 的 **19%**。
> 本专题不再用一篇概述代替整个模块，而是按官方考纲拆成 7 篇。目标：看到题目中的 FEC、标签、LDP 会话、VPNv4 路由或故障现象，能自己推出答案，而不是只背名词。

## 1. 官方考纲与本专题的对应关系

| H12-831 官方考纲 | 必须会到什么程度 | 对应笔记 |
|---|---|---|
| MPLS 基础 | FEC、标签结构、标签空间、LSR/LER、LSP、控制面与转发面 | [[01_MPLS体系与标签转发]] |
| MPLS 转发 | Push/Swap/Pop、PHP、FIB/LIB/LFIB、FTN/ILM/NHLFE、Tunnel ID | [[01_MPLS体系与标签转发]] |
| 静态 LSP | 三种节点的表项、标签衔接、单向性、配置与验证 | [[03_LSP建立与配置验证]] |
| LDP 基本概念 | LSR ID、LDP ID、标签空间、发现机制、消息类型、会话状态 | [[02_LDP会话与标签控制]] |
| LDP 工作原理 | **DU/DoD、Independent/Ordered、Liberal/Conservative**、标签撤销与释放 | [[02_LDP会话与标签控制]] |
| LDP 基本配置 | 公网 IGP、LSR ID、全局/接口使能、LSP 触发策略、display 验证 | [[03_LSP建立与配置验证]] |
| MPLS VPN 基础与路由交互 | CE/PE/P、VRF、RD/RT、VPNv4、MP-BGP、路由交叉与隧道迭代 | [[04_MPLS_VPN路由交互]] |
| MPLS VPN 报文转发与配置 | 双层标签、逐跳标签栈、PE-CE 路由、配置与验证 | [[05_MPLS_VPN数据转发与部署]] |
| MPLS VPN 部署与应用 | Intranet/Extranet/Hub-Spoke、跨域 Option A/B/C、私网标签分配 | [[05_MPLS_VPN数据转发与部署]] |
| OSPF VPN 扩展 | Superbackbone、Domain ID、Sham Link、DN-bit、VPN Route Tag | [[06_OSPF_VPN扩展]] |
| 综合应用与排障 | 控制面到数据面的完整证据链、综合计算与故障题 | [[07_MPLS综合排障与进阶题]] |

## 2. 一张图建立整个知识体系

```text
控制平面：先把“路”和“标签”准备好
┌──────────────────────────────────────────────────────┐
│ 公网 IGP：学到各 LSR 的 Loopback/链路网段               │
│        ↓ 提供 FEC 和下一跳                             │
│ LDP：发现邻居 → 建会话 → 分配/发布/保存标签 → 建公网 LSP │
│        ↓                                             │
│ MP-BGP：PE 间传递 VPNv4 路由 + RT + 私网标签             │
│        ↓                                             │
│ VRF：RT 匹配后导入私网路由，并迭代到公网隧道              │
└──────────────────────────────────────────────────────┘
                         ↓ 生成转发表项
转发平面：报文真正经过时只按表执行
┌──────────────────────────────────────────────────────┐
│ 入口 PE：查 VRF → 压私网标签 → 压公网标签               │
│ P：只查最外层标签，执行 Swap；倒数第二跳可 PHP            │
│ 出口 PE：弹私网标签 → 找到 VPN 实例/下一跳 → 发 IP 给 CE   │
└──────────────────────────────────────────────────────┘
```

必须分清两条路径：

- **公网隧道建立路径**：IGP → LDP → 公网 LSP。它解决“怎样到达对端 PE”。
- **私网路由学习路径**：CE → 入口 PE 的 VRF → MP-BGP VPNv4 → 出口 PE 的 VRF → 对端 CE。它解决“客户前缀属于谁、到哪里、用什么私网标签”。
- 两条路径都成功，才可能有端到端通信。**IP 能通、LDP 会话 Up、BGP 邻居 Established，都不能单独证明业务一定通。**

## 3. 推荐学习顺序

1. 先读 [[01_MPLS体系与标签转发]]，彻底弄清“标签由下游分配，但数据从上游流向下游”。
2. 再读 [[02_LDP会话与标签控制]]，三套标签管理机制必须能画流程、能比较，不能只背全称。
3. 读 [[03_LSP建立与配置验证]]，把静态 LSP 与 LDP LSP 串起来，并学会看 display 输出。
4. 读 [[04_MPLS_VPN路由交互]]，先学控制面，再读 [[05_MPLS_VPN数据转发与部署]] 学数据面。
5. 读 [[06_OSPF_VPN扩展]]，解决 PE-CE 运行 OSPF 时的路由类型、后门链路和防环。
6. 最后限时完成 [[07_MPLS综合排障与进阶题]]，错题必须回到对应机制重做。

## 4. 学完后应达到的自检标准

不看答案，能够完成以下任务才算学会：

- 给出四台 LSR 的标签表，推出每一跳收到/发出的标签栈和 S 位。
- 解释为什么标签 3 不会真的封装进报文，而标签 0 会。
- 给定“未收到下游标签”“收到非下一跳邻居标签”两个条件，分别判断 Ordered 与 Liberal 的行为。
- 说明 DU/DoD 与 Independent/Ordered 不是同一维度，不能混成“DU 就是独立分配”。
- 根据 RT 的 Export/Import 组合判断两个站点能否互通，并区分单向路由与双向通信。
- 解释 RD 相同/不同、VRF 是否隔离、RT 是否匹配各自解决什么问题。
- 面对“VPNv4 路由存在但 VRF 没有路由”，按下一跳、公网隧道、RT、策略顺序排查。
- 面对“CE 学到路由但业务不通”，继续检查回程路由、私网标签、公网 LSP 和逐跳 LFIB。

## 5. 资料口径与版本边界

本专题以 H12-831 V1.0 官方考纲为范围，以华为官方 MPLS/LDP/BGP MPLS IP VPN 文档解释机制。

- “华为默认 DU + Ordered + Liberal”“LSP 默认由 32 位主机路由触发”等是常见 VRP 产品文档口径；不同产品/版本可能存在差异，题目未指定时按教材默认口径作答。
- 私网标签的默认分配粒度（每路由/每实例）也有产品差异，笔记只把机制作为通用知识，不把某一产品的默认值冒充所有设备的统一默认值。
- MPLS 不专属于 TCP/IP，也不等于 MPLS VPN；MPLS VPN 只是其典型应用。

主要来源：

- [H12-831 V1.0 Exam Outline](https://apigw-01.huawei.com/api/talentcommon/servlet/ignoreDownload?X-HW-ID=com.huawei.prm.talent&attachmentMask=Apkr7wABiT2VmFBPgRKelA%3D%3D&attachmentType=AttachmentTalent&dlType=Attachment&env=&verify=FHDhwEF%2FU5GYQHHtwTfjoDmJCl5xPUnyhV082jeNQ68%3D&x-appId=com.huawei.prm.talent&x-subAppId=talent_ubms_msa)
- [华为：什么是 MPLS](https://info.support.huawei.com/info-finder/encyclopedia/zh/MPLS.html)
- [华为：了解 LDP 标签发布与管理方式](https://support.huawei.com/enterprise/zh/doc/EDOC1100423945/b809570c)
- [华为：MPLS 转发](https://support.huawei.com/enterprise/zh/doc/EDOC1100514134/e555f541)
- [华为：BGP/MPLS IP VPN 特性描述](https://support.huawei.cn/enterprise/zh/doc/EDOC1100419262/a25c6489)
- [华为：OSPF VPN 扩展与防环](https://support.huawei.com/enterprise/zh/doc/EDOC1100247735/2e3eb6b4)

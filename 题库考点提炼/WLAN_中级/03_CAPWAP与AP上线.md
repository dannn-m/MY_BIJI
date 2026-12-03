# WLAN 中级 · CAPWAP 与 AP 上线 题库考点

> 对应题量约 40。AP 状态机、上线失败原因、默认地址是常考。

## 1. CAPWAP 隧道
- 应用层协议，基于 **UDP**
- 控制 + 数据两种隧道，可 DTLS 加密
- 心跳间隔缺省 **25s**；Echo 报文检测链路
- 双链路冷备中心跳间隔不建议改太小
- WAC 与 AP 同网段 → AP **广播**发现 WAC，不需 Option 148；跨网段 → Option 43/148
- 管理 SSID：**hw_manage_xxxx**（xxxx 为 AP MAC）

## 2. AP 默认地址与登录
| 连接方式 | 默认 IP |
|---|---|
| 网线 | **169.254.1.1** |
| 无线 | **169.254.2.1** |

- 网关规划避开 169.254.1.1
- FAT AP 登录方式：Console、网线直连、无线、mini USB

## 3. AP 状态机
```
idle → discovery → join → config（下发配置）→ download（升级）→ normal
```
| 状态 | 含义 |
|---|---|
| idle | 初始，未建链 |
| config / **committing** | WLAN 业务配置正在下发 |
| **download** | 正在升级版本 |
| normal | 正常 |
| **fault** | 未正常上线，需查网络环境和上线配置 |

- AP 所有指示灯常灭 → 可能配置了 `led off`，用 `undo led off` 开启

## 4. 上线失败 / 异常掉线
- 上线失败：AP 与 WAC **软件版本不匹配**、网络不通、云 AP 未切云模式、**未配 CAPWAP 源 IP**、平台 AP 信息错、License
- 掉线后长时间不上线：对端交换机开了 **STP** 而 AP 未开
- 异常掉线排查：中间网络、网线/硬件、版本不一致、配置变更
- 调优前确保所有 AP 状态 normal

## 5. 云模式切换
- AP：DHCP Option 148（agilemode=agile-cloud）、命令行、注册中心、APP
- WAC：注册中心 register.huawei.com:10020、DHCP、命令行、Web
- 云 WAC 上线流程：云 WAC 在 NCE 上线 → NCE 下发 AP 表项和 License → AP 上线
- 云 AP 获取地址方式不含"WAC 下发"

## 6. 双机场景 AP 行为
- 双链路热备：AP **同时建两条** CAPWAP 隧道
- 双链路冷备：AP 只建一条（切换后重建）
- N+1：AP 只建一条
- 双链路热备 AP 在 75s 未收到主 WAC 心跳切换；N+1 为 150s

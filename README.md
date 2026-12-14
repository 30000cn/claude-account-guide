# Claude 封号、403 和登录失败排查指南

收到账号停用通知时，先用原账号打开 Claude，并通过官方入口申请复核。只看到 403、登录失败或达到使用上限时，先按完整提示确认卡在哪一步。[Claude 官方账号警告和申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

## 按你看到的提示处理

| 你看到的情况 | 现在可以做什么 |
| --- | --- |
| 个人账号收到明确的暂停或终止通知 | 保留通知原文和时间，用原账号登录并走[官方申诉流程](guides/appeal.md)。 |
| 组织被暂停，自己的个人账号依然正常 | 通知组织管理员，由有权限的人在受限页面请求复核。[组织受限与个人申诉](guides/appeal.md#组织被暂停时) |
| Claude 网页能打开，Claude Code 登录后报 403 | 核对登录账号、订阅或组织角色，以及报错来自订阅还是 API。[Claude Code 登录和报错排查](guides/login-errors.md) |
| 看到 429、用量上限、订阅续费失败 | 按页面类型检查套餐用量、API 限流或账单状态。[错误与账单排查](guides/login-errors.md) |
| 看到 `App unavailable in region`，或想知道住宅 IP 能否防封 | 查看官方地区政策，区分用户实际所在地与主机网络出口。[支持地区与住宅 IP](guides/regions-and-ip.md) |

## 先收集哪些信息

记下错误原文、发生时间和时区、使用的产品（网页、Claude Code 或 API），以及报错发生在登录前还是登录后。如果有账号停用邮件或 API 请求编号，在官方支持渠道提供。公开发帖时只分享脱敏后的错误和复现步骤。

## 常见问题

**403 就是封号吗？** Claude Code 官方文档列出的排查方向包括订阅状态、组织角色和网络配置。先看具体的错误原文。明确收到停用通知时，再进入账号申诉。[Claude Code 官方登录排查](https://code.claude.com/docs/en/troubleshoot-install)

**加拿大住宅 IP 可以保号吗？** 住宅 IP 描述网络接入方式。Anthropic 的地区政策和账号规则另有适用条件，官方资料也未给出用 IP 类型判断账号停用概率的依据。[地区政策与住宅 IP](guides/regions-and-ip.md)

**账号停用后还能取回数据吗？** 登录原账号查看受限页面。如果有数据导出选项，按页面提示处理。可导出的范围取决于账号状态及适用限制。[官方数据导出说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

由三万主机维护。欢迎在 Issues 提交官方链接变更、错误说明勘误或脱敏后的复现步骤。账号申诉通过 Anthropic 官方入口处理。

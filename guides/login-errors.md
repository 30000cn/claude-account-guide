# Claude Code 登录失败、403、429 和 API 报错排查

先区分问题出现的界面和阶段。**浏览器收不到登录邮件、CLI 无法启动、授权回调失败、第一条模型请求失败、请求中途超时**，需要核对的信息不同。

## 网页或桌面端登录失败

1. 用原先开通账号的登录方式，核对邮箱或组织身份。付费用户可以对照收据上的邮箱确认当前打开的是否为同一个账号。
2. 没收到登录邮件时，检查垃圾邮件和邮箱隔离区。企业或学校邮箱有安全规则时，由管理员查询是否拦截或改写了邮件链接。
3. 登录链接失效时重新从 Claude 发起登录。只使用当次会话给出的链接或验证码，并避免在公开渠道分享。
4. 如果问题同时发生在平时能用的多个界面，记录出现时间和影响范围，对照状态页里的受影响组件。若收到明确的停用通知，转往[官方申诉流程](appeal.md)。

[官方 Claude 登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) · [Claude 状态页](https://status.claude.com/) · [无法登录时联系支持](https://support.claude.com/en/articles/9015913-how-to-get-support)

## Claude Code 登录后报错

| 提示或发生阶段 | 在何处核对 |
| --- | --- |
| `claude: command not found` | 在实际运行命令的账户及 shell 核对安装路径和 `PATH`。如果只有非交互 SSH 找不到，跟平时的登录终端对比。 |
| OAuth 链接没打开、授权码无效或过期 | 重新发起官方登录。在远程 shell 中运行 CLI 时，按官方 SSH 场景说明在自己的浏览器完成当次流程。 |
| 登录成功，第一条请求返回 403 | 个人订阅核对是否有效且与 CLI 用户一致。组织或 Console 用户请管理员核对角色、工作区和功能权限。 |
| 明确显示未获 Claude Code 授权 | 联系当前组织管理员处理角色。保留组织切换前后看到的提示。 |
| CLI 报错但网页正常，且只有特定终端会报错 | 核对终端的认证方式及是否存在环境变量，与一个已知正常的授权环境比较。 |
| `unable to get local issuer certificate` | 让管理网络或终端的人员核对企业 CA 或代理认证。保留错误原文。 |
| `App unavailable in region` | 核对官方支持地区政策与真实使用条件。 |

[Claude Code 官方安装与登录排查](https://code.claude.com/docs/en/troubleshoot-install) · [Claude Code 认证方式](https://code.claude.com/docs/en/authentication) · [地区与验证说明](regions-and-ip.md)

### 远程终端最小检查

在**出现问题的那个终端**运行以下命令。第一、二行用于对照你连接的机器和 macOS 用户。公开分享时请省略它们的实际输出。

```sh
hostname
whoami
command -v claude
claude --version
```

CLI 能启动时，可以按官方说明运行 `claude doctor` 检查安装。订阅与 Console 模式反复切换过时，先确认本次使用哪个账户和认证渠道。例如终端存在 `ANTHROPIC_API_KEY` 时，按认证文档核实 CLI 的实际选择。排查时只确认变量是否存在，避免直接打印密钥。[Claude Code 认证](https://code.claude.com/docs/en/authentication) · [Claude Code 套餐和 API 计费](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)

## API 状态码怎么读

下表针对 Anthropic 的 Claude API。网页、第三方集成或代理也可能显示同一个 HTTP 状态码，先保留报错来源和原文。

| 状态或错误 | 首查方向 |
| --- | --- |
| `400 invalid_request_error` | 查看请求形状和详细错误。如果消息明确指向组织或工作区花费上限，由预算所有者核对对应设置。 |
| `401 authentication_error` | 查凭据是否有效、是否已撤销或过期，以及该凭据是否配置在真正执行请求的环境中。 |
| `402 billing_error` | 查看实际发送请求的 Console 组织余额和付款状态。 |
| `403 permission_error` | 核对当前凭据对所请求资源的权限，以及所在组织和工作区。 |
| `413 request_too_large` | 记录请求类型和大小，在保留必要信息的前提下减少单次请求体积。 |
| `429 rate_limit_error`，有等待时间 | 如果是临时限流，遵循 `retry-after` 和客户端退避设置，查看是否有突增或过高并发。 |
| `429 rate_limit_error`，详情指出花费上限 | 核对 `error.details.error_code` 和实际计费组织。已触顶的情况下先处理限额或资金，停止无意义的重试。 |
| `500`、`504`、`529` | 记录时间、`request-id` 和错误类型，对照服务状态。若故障持续，给支持方同一事件的请求编号。 |
| 流式请求先显示 HTTP 200，后来报错 | 保存流内错误事件与时间。流建立成功之后仍可能发生过载或中断。 |

支持方能使用响应头 `request-id` 或错误体 `request_id` 定位请求。只需要记录错误层次和关联编号，通常可先省去整个业务请求体、授权请求头和完整会话日志。[Claude API 官方错误表和请求编号](https://platform.claude.com/docs/en/api/errors) · [工单字段与脱敏示例](support-checklist.md)

## 一个最小复现怎么写

固定报错的客户端、账号类型和关联组织，用一个短输入重现一次，记下结果和时间。如果换了设备、工作区或客户端版本，只记录发生了哪项变化。这样容易区分「组织内所有请求失败」和「某个项目终端独有的授权问题」。重复失败时，带上最后一次的错误细节去对应的官方支持入口。[支持联系指引](https://support.claude.com/en/articles/9015913-how-to-get-support)

[账单与用量](billing-and-usage.md) · [账号停用申诉](appeal.md) · [返回问题索引](../README.md)

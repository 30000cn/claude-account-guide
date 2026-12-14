# Claude Code 登录失败、403、429 和订阅错误排查

先记下错误出现的位置。SSH 登录 Mac、启动 `claude`、完成浏览器授权、发出模型请求是不同步骤。网页、CLI 和 API 的错误也需要分别核对。

| 错误 | 先核对 |
| --- | --- |
| `claude: command not found` | 在实际执行的机器和用户下确认 CLI 安装位置、`PATH` 和工具版本。 |
| 浏览器登录循环、授权码过期或复制不完整 | 按官方流程重新发起登录。SSH 场景按 CLI 提示在自己的浏览器完成同一次授权。 |
| 登录后的 `403 Forbidden` | 订阅用户确认套餐有效且用对账号。Console 或组织账号请管理员核对成员角色及 Claude Code 权限。保留完整错误文字。 |
| `Claude Code access has not been granted for this account` | 在组织设置核对角色与功能授权。 |
| `App unavailable in region` | 按官方支持地区政策核对实际所在地和组织条件。 |
| `429` 或出现套餐用量提示 | 订阅用户看使用上限及重置时间。API 用户看错误类型、速率限制和响应里的重试提示。 |
| 续费失败或权益尚未生效 | 从使用的账号及订阅渠道核对账单、订单状态和当前权益。组织订阅由管理员查看。 |
| `500`、`529 Overloaded` 或超时 | 先查对应时间的服务状态。如果只在某台机器上出现，进一步检查那台机器的连通性和企业网络配置。 |

[官方安装与登录排查](https://code.claude.com/docs/en/troubleshoot-install) · [Claude API 错误说明](https://platform.claude.com/docs/en/api/errors) · [Claude 服务状态](https://status.claude.com/)

## 只有远程终端报错时

从报错的终端确认 `hostname`、`whoami` 和 `claude --version`。如果终端提示命令找不到，用 `command -v claude` 检查当前 shell 是否能找到它。工具能启动时，可按官方说明使用 `claude doctor` 查看安装诊断。分享日志时去掉邮箱、授权链接、令牌和机器地址，只保留相关报错和版本信息。[官方 Claude Code 诊断](https://code.claude.com/docs/en/troubleshoot-install)

如果已收到明确停用通知，查看[官方申诉步骤](appeal.md)。如果核心问题是地区资格，查看[地区政策和网络出口](regions-and-ip.md)。

[返回问题索引](../README.md)

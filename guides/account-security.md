# Claude 陌生会话、验证码和 API key 泄露怎么处理

若确认凭据泄露，先控制登录方式和受影响的凭据。只看到陌生地区时，也核对会话的设备、浏览器和上次活跃时间。Claude 的会话列表显示的是按 IP 估算的区域。[Claude 官方会话管理](https://support.claude.com/en/articles/13124001-manage-your-active-sessions)

## 按你还掌握的访问方式处理

1. **先保护登录入口。** 邮箱或 Google 账号出现异常就先核对它们的访问安全。使用公司 SSO 时联系 IT，看是否需要撤销组织会话或检查登录记录。
2. **确认还能重新登录。** 如果怀疑手机号无法接收验证码或原邮箱失去访问，而手边还有有效会话，先用它确认可恢复的邮箱、短信或组织登录方式。官方的短信两步验证帮助也建议仍有访问时保留现有会话。
3. **核对陌生会话。** Claude 网页的 Settings → Account 可查看活跃设备。记下设备类别、浏览器、最后活跃时间和你能认出的匹配记录。对已经确认不属于你的会话，可以按官方界面结束会话。
4. **看是否还要处理 Claude Code 或 API 授权。** 根据下面的凭据范围，选择对应的撤销或轮换入口。
5. **记录异常费用和支持信息。** 保留首次发现时间和脱敏后的消费记录。无法重新登录或发现没有设置过的两步验证时，走官方帮助中心的无法登录或账号支持入口。

[官方短信两步验证帮助](https://support.claude.com/en/articles/18927075-use-two-step-verification-by-text-message) · [官方支持入口](https://support.claude.com/en/articles/9015913-how-to-get-support)

## 结束会话或撤销哪类凭据

| 你要处理的对象 | 入口和影响范围 |
| --- | --- |
| 一个陌生的网页或桌面会话 | 在会话列表结束对应项。Claude Code 的授权按下面的 CLI 流程处理。 |
| 当前 Claude 账号在多个设备上的个人会话 | 在网页版 Settings → Account 发起登出所有设备。官方说明覆盖 Claude Code 的 Claude 账号授权。执行前确认仍能重新登录。 |
| 单独的 Claude Code 账号授权 | 在账号设置里查找该 CLI 登录或令牌，从相应的 Claude Code 或会话页面移除。 |
| Console API key | 到实际持有该密钥的组织或工作区撤销并轮换，核对它的使用记录。账号登出操作与 API key 管理是两套控制。 |

[官方会话管理](https://support.claude.com/en/articles/13124001-manage-your-active-sessions) · [全部登出与 Claude Code 授权说明](https://support.claude.com/en/articles/10310342-how-do-i-log-out-of-all-active-sessions) · [Claude Platform API keys](https://platform.claude.com/docs/en/manage-claude/api-keys)

## 平时可以做什么

- 使用本人或组织授权的账号，保护邮箱、SSO 和 API key。Anthropic 消费者条款要求准确的账户信息，并对共享账号、登录信息和密钥作出限制。
- 用组织成员权限协作，按需要给每个使用者开通适当角色。遇到拼车、代充或代申诉的请求时，先明确对方会不会接触登录凭据、验证材料或付款权限。订阅管理和账号申诉可以自行在官方入口办理。
- 养成对照官方收据、会话列表和 Console 用量的习惯。迁移远程机器或退租时，核对项目中的凭据和已授权会话，再按需要逐项退出或撤销。

[Anthropic 消费者条款](https://www.anthropic.com/legal/consumer-terms) · [账号申诉](appeal.md) · [返回问题索引](../README.md)

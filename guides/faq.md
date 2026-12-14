# Claude 封号、登录、住宅 IP 与订阅常见问题

## 账号和申诉

### 1. Claude 封号看哪里最准确？

看原账号的停用通知或受限页面。记录影响范围和时间。单凭 403、网页打不开或支付失败，只能确定当前出现了某种错误，应继续按原提示排查。[按症状排查](../README.md#1-按提示找处理入口)

### 2. 我收到警告，但还能发消息，要怎么处理？

保留警告内容和时间，阅读它指向的使用政策。认为收到的警告有误时，按官方页面的警告部分走核查入口。[官方警告与申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

### 3. 申诉表单为什么要求登录原来的 Claude 账号？

官方表单以被限制的账号为对象，要求先登录。若连原邮箱或身份验证都过不了，先从帮助中心的无法登录入口查看可获得的协助。[申诉和无法登录处理](appeal.md)

### 4. 团队组织被暂停，谁应该提交复核？

请有权限的组织管理员在受限页面发起请求。成员可先提供受影响组织、首次发现时间和错误原文。[组织被暂停时](appeal.md#组织被暂停时)

### 5. 封号后还有机会导出聊天吗？

登录原账号，查看受限页面是否提供导出选项。官方说明对部分用户提供自助导出，能够恢复的数据范围按实际提示判断。[官方数据导出说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

### 6. Claude 申诉多久有结果？成功率是多少？

官方帮助说明回复可能延迟。处理状态以原申诉入口和官方通知为准。单次经历、论坛帖子或仓库评论缺少可比样本，很难据此预估个人结果。[官方账号复核帮助](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

## 登录、403 和 429

### 7. 网页 Claude 正常，为什么 Claude Code 返回 403？

确认 CLI 使用的账号、订阅或组织角色。终端曾使用 API key 时要核对当前凭据来源。组织里 CLI 权限也可能独立配置。[Claude Code 登录排查](login-errors.md#claude-code-登录后报错)

### 8. Claude Code 报 `command not found`，先做什么？

在真正运行命令的机器和用户下执行 `command -v claude`。交互终端能找到而非交互 SSH 找不到时，先比较两个 shell 的 `PATH`。[远程终端最小检查](login-errors.md#远程终端最小检查)

### 9. 收不到 Claude 登录邮件怎么办？

核对原账号邮箱，并检查垃圾邮件和企业邮箱隔离。如果此前使用 Apple 或 Google 登录，先确认选的是原来的身份。Claude 官方帮助提醒，误选 Apple 登录可能进入新账号。[官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

### 10. Claude API 的 401、402、403 分别查什么？

401 先查凭据，402 先查账单，403 先查对所请求资源的权限。保留错误类型与 `request-id`，再核对实际发送请求的组织。[API 状态码表](login-errors.md#api-状态码怎么读)

### 11. Claude API 429 要一直重试吗？

先读错误细节。暂时限流时遵循等待提示。达到花费上限时，等组织或预算管理员处理相关设置。相同的 429 状态码可以覆盖两种情形。[API 限流和花费上限](login-errors.md#api-状态码怎么读)

### 12. 对话进行到一半断掉，怎么区分服务故障和本地问题？

记录准确时间、产品和报错。看 Claude 状态页是否列出同一时段和产品的故障，再对照已知正常的客户端或网络。若是 API 流式调用，也记录流里的错误事件。[Claude 状态页](https://status.claude.com/) · [API 错误](https://platform.claude.com/docs/en/api/errors)

## 用量和账单

### 13. Claude 网页和 Claude Code 的套餐用量会加在一起吗？

在使用同一个订阅账号的情况下，官方说明不同客户端的套餐使用量合并。若 Claude Code 是用 Console API key 登录，先确认 API 组织的实际计费方式。[订阅与 API 用量](billing-and-usage.md)

### 14. 只有一段长对话提示达到限制，应该怎么看？

保留必要上下文，用一段更短的输入测试。对比同一时段的 Usage 页面，区分单个会话的长度和整个账号的使用配额。[官方用量和长度帮助](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)

### 15. Pro、Max、Ultra 用量上限什么时候重置？

以账号 **Settings → Usage** 显示的重置时间为准。不同套餐和模型可能显示不同窗口。[用量排查表](billing-and-usage.md#先分清限制在哪一层)

### 16. 已付费但显示 Free，最先找什么？

先找原购买渠道的收据，核对对应邮箱、付款状态与当前正在登录的账号。网页、App Store 与 Google Play 的订阅记录各自处理。[已付款却显示 Free](billing-and-usage.md#已付款却显示-free)

### 17. 额外用量和月度 API credits 是一回事吗？

额外用量对应支持套餐的继续使用与附加账单。月度 API credits 则按符合资格的计划和关联的 Console 组织核对。[两种 credits 的区别](billing-and-usage.md#套餐里的额外用量和每月-api-credits)

### 18. 被限制后还能取消续费或申请退款吗？

按照最初的购买渠道查看取消和退款选项。无法进入原账号时，从官方支持的无法登录路径描述订阅问题，并准备购买记录。[取消与退款](billing-and-usage.md#取消退款和已经发生的扣款)

## 地区、住宅 IP 与验证

### 19. 住宅 IP、机房 IP 或固定 IP 能用来预测封号概率吗？

这些词描述接入网络和地址条件。公开的官方资料没有可用来按 IP 类型估算停用概率的对照数据。[IP 类型和使用资格](regions-and-ip.md)

### 20. IP 显示加拿大，是否符合 Claude 地区要求？

以官方支持地区政策判断用户实际所在地及组织条件。IP 查询给出的是对网络地址归属的估计。[Anthropic 支持地区政策](https://www.anthropic.com/legal/supported-regions)

### 21. 用远程 Mac 时，Claude 的账号资格怎么判断？

先按官方政策核对使用者实际所在地与适用组织的资格。远程 Mac 的地理位置和住宅宽带属于机器的交付信息。[地区政策与机器网络](regions-and-ip.md)

### 22. 收到 KYC、年龄核验或短信验证提示怎么办？

保留提示原文，查清通知具体要求哪一种验证，按照官方流程使用真实资料。只有官方验证入口需要相关验证码或材料。[四类验证的区别](regions-and-ip.md#手机号两步验证身份验证年龄核验)

## 陌生会话、共享与账号安全

### 23. 账号会话列表出现陌生城市，是否能确认账号被盗？

会话列表的城市是 IP 估计值。先核对设备、浏览器和最近活动时间。如果仍发现无法识别的会话，按官方说明结束并核对登录入口。[账号安全步骤](account-security.md)

### 24. Claude 出现陌生验证码，要告诉客服或代申诉的人吗？

验证码只应输进自己发起、确认为官方的流程。未请求却收到验证码时，检查邮箱或 SSO 的安全和现有会话。收到的验证码本身不足以确认有人已成功登录。[陌生会话和验证码应对](account-security.md)

### 25. 我退出所有设备后，还要处理 API key 吗？

需要分别判断。官方全设备登出覆盖 Claude 账号会话与相关 Claude Code 登录，API key 则由 Console 的密钥管理控制。怀疑泄露时在实际所属的组织或工作区撤销并轮换。[会话和凭据的撤销范围](account-security.md#结束会话或撤销哪类凭据)

### 26. 拼车或把个人 Claude 登录给同事用，有什么规则？

Anthropic 消费者条款限制共享账户、登录资料和凭据。团队有多人需要访问时，由组织管理人员按各人的身份安排席位和权限。[消费者条款](https://www.anthropic.com/legal/consumer-terms) · [保护账户凭据](account-security.md#平时可以做什么)

[返回问题索引](../README.md)

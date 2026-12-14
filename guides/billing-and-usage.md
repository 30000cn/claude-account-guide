# Claude Pro、Max、Ultra 与 Console 的用量和账单排查

先回答两个问题。**你在哪里看到提示？这次是用 Claude 订阅账号，还是通过 Console API key 请求？** 同一位用户可能同时有个人订阅、组织席位和 API 组织，收据与用量会分别记到对应渠道。[Claude 订阅和 API 帐单说明](https://support.claude.com/en/articles/9876003-why-is-claude-api-usage-billed-separately-from-my-paid-claude-plan)

## 先分清限制在哪一层

| 层次 | 常见现象 | 查看位置 |
| --- | --- | --- |
| 套餐用量 | 页面明确显示用量上限和重置时间，其他对话也受影响 | Claude 的 **Settings → Usage**。以账号显示的窗口和时间为准。 |
| 对话或输入长度 | 一段长对话、长日志或大附件失败，较小的测试请求能完成 | 检查单个对话或请求的上下文、附件和工具输出。 |
| 额外用量（usage credits） | 到达套餐用量后继续使用，形成单独费用 | 套餐的额外用量余额、花费上限和自动补充设置。 |
| Console 限流 | API 返回 429，并显示请求速率或短时流量限制 | Console 的限制页、响应里的错误详情及可选的 `retry-after`。 |
| Console 花费上限或余额 | 错误明确提到花费或付款，过一段时间仍失败 | 实际计费组织的 Billing、Usage 和限额设置。 |

同一订阅下，Claude 网页、桌面和 Claude Code 的正常套餐用量可合并计算。用量消耗会受到模型、输入长度、对话、输出和工具使用影响。读数以当前账户的 Usage 页面为准。调整项目测试时，一次只改一个输入条件，方便识别是长输入、批量调用还是会话额度耗尽。[用量与长度限制](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) · [Claude API 错误](https://platform.claude.com/docs/en/api/errors)

## 套餐里的额外用量和每月 API credits

- **额外用量（usage credits）**是在支持的套餐上，用完包含的额度后继续使用所对应的额外消费。先确认功能是否开启、是否设置每月花费上限、是否启用自动补充，以及新账单属于哪个消费窗口。
- **月度 API credits**是部分计划提供的 Console API 优惠。是否符合资格、要在哪个组织领取以及何时到期，以官方说明和关联 Console 组织的 Billing 为准。
- **自有 Console API 用量**按实际发出请求的组织和凭据核对。Claude Code 的认证方式会影响请求计入订阅还是 API 组织。

排查突然出现的额外费用时，先把收据中的项目和页面用量时间对齐，再决定需要哪些消费设置。不确定某个组织的设置时，交给其拥有账单权限的管理员核对。[套餐额外用量](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) · [月度 API credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans) · [Claude Code 计费方式](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)

## 已付款却显示 Free

1. **先找原购买渠道的收据。** 网页端查看 Claude 的 Billing。iOS 在 Apple 的订阅和购买记录查。Android 在 Google Play 的订阅和订单查。
2. **核对账号。** 对照当前 Claude 邮箱、收据关联的账号、订阅和组织。用 Apple 或 Google 付款时，也核对是否打开了付款时使用的商店账号。
3. **核对实际状态。** 看订单是付款成功、付款失败、待处理、已到期或已取消。银行交易记录可用于比对时间与金额，订阅是否生效仍应看购买渠道和账户权益。
4. **联系对应支持。** 附上购买渠道、日期、金额与币种、权益页面所见、必要的订单编号和工单编号。保留完整银行卡号和验证码在自己掌控的支付渠道。

[官方付费方案账单 FAQ](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [官方账单明细说明](https://support.claude.com/en/articles/16607638-understanding-your-pro-max-or-ultra-plan-invoices)

## 取消退款和已经发生的扣款

| 原购买渠道 | 取消续费 | 核对已扣款和退款资格 |
| --- | --- | --- |
| Claude 网页或桌面购买 | 查看 Claude 账号 Billing 中的取消入口 | 按 Claude 官方支持的退款流程提交具体订单。 |
| iOS App Store | 在购买使用的 Apple 账号查看 Claude 订阅 | 使用 Apple 的退款入口，并以 Apple 审核结果为准。 |
| Android Google Play | 在购买使用的 Google Play 账号查看 Claude 订阅 | 按官方退款页针对 Android 的说明提供对应订单。 |
| 团队或公司账户 | 由有权限的组织所有者查看组织账单 | 将订单和费用疑问交给组织的账单联系人。 |

取消确认、退款申请和退款到账是三个不同的状态。若已发起申诉、退款或付款争议，后续沟通请说明目前进展，带上原订单或已建立的登记记录。[Claude 官方取消说明](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription) · [Claude 官方退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)

[报错和请求编号](login-errors.md) · [账单工单模板](support-checklist.md#支持工单通用模板) · [返回问题索引](../README.md)

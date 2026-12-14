# Claude 问题记录与工单模板

把**观察到了什么**和**自己猜测的原因**分开。先记录一次失败足以定位的信息，向对应官方入口发出一份简明报告。除非确实需要，在公开仓库的 Issues 里只讨论指南勘误或分享脱敏的复现步骤。

## 先选正确的提交渠道

| 问题 | 对应渠道 |
| --- | --- |
| 个人账号明确停用 | 从原账号的官方申诉入口提交。 |
| 团队组织暂停，或对 Claude Code 没有组织授权 | 联系该组织管理员或所有者，由有权限的人处理。 |
| 无法登录原账号 | 通过 Claude 帮助中心右下角的支持入口，选择无法登录，查看可提供的协助。 |
| Web、桌面或手机的正常产品报错 | 从实际受影响的 Claude 账号打开帮助入口。 |
| Console 或 API 请求异常 | 在对应 Console 组织的支持入口提交，准备好 `request-id`。 |
| 网页订阅或商店购买问题 | 先核实购买渠道，再按账单、商店或退款入口提交。 |

[官方支持路径](https://support.claude.com/en/articles/9015913-how-to-get-support) · [官方账号申诉](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [账单渠道](billing-and-usage.md)

## 支持工单通用模板

按适用范围填写。用一到两段说明，先写希望支持方确认的问题。请在自己的工单里替换下面的占位提示。

```text
主题：产品或界面 + 具体错误
首次发生时间和时区：
使用的产品与版本：网页 / Desktop / Claude Code / Console API
账号类型或受影响组织：
复现操作：第 1 步 …，第 2 步 …
实际提示原文：
预期结果：
哪些界面仍然正常：
请求编号或已有工单编号（如有）：
希望检查的事项：
```

API 请求通常只需提供请求编号、失败时间、错误类型及必要的场景说明。账单问题补充原购买渠道、付款日期、金额与币种，具体订单记录通过官方渠道提供。[Claude API 请求编号说明](https://platform.claude.com/docs/en/api/errors) · [官方账单帮助](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs)

## 个人账号复核模板

选择合适的语言，按真实发生的情况填写。使用官方表单自己的字段时，按页面提示填报。

```text
您好，我希望申请复核这个 Claude 账号的访问限制。

我在 [日期、时间、时区] 于 [Claude 网页 / Claude Code / 其他] 看到以下提示：
[通知原文中的有关部分]

此前我进行了 [实际操作]。限制出现后，我仍可访问 [界面]，但无法 [受到影响的功能]。
烦请复核这项限制，并告知我需要补充哪些资料。
```

```text
Subject: Request to review a Claude account restriction

I am requesting a review of the restriction on my Claude account.
At [date, time, and time zone], I saw the following notice in [product or screen]:
[Relevant text from the notice]

Before the notice appeared, I [describe what you actually did].
I can still access [available features], but I cannot [affected feature].
Please let me know whether additional information is needed for the review.
```

[查看官方账号复核入口](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) · [个人或组织的复核步骤](appeal.md)

## 公开发 Issue 前怎么脱敏

| 可以公开提供 | 适用于官方或组织支持 | 应删掉或遮住 |
| --- | --- | --- |
| 已脱敏的错误文字、复现步骤、客户端版本、时间范围 | 原账号邮箱、组织或工作区、请求编号、必要的订单编号 | Cookie、API key、授权链接、一次性验证码、证件、完整付款信息、内部项目地址 |

对截图使用不可逆的裁剪或像素覆盖，导出后重新打开确认。日志先复制一份再删减，搜索 `Authorization`、`Cookie`、`token`、`api_key` 和自己的邮箱，检查剩下的行是否还含凭据。

[账号安全与凭据处理](account-security.md) · [返回问题索引](../README.md)

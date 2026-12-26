---
title: 指南
sidebar_position: 6
description: 常见 Nodemailer 使用场景的分步指南。
---

# 指南

常见邮件发送场景的分步指南。

- **[使用 Ethereal 测试](/guides/testing-with-ethereal)**可通过 Ethereal.email 测试发送流程，无需投递给真实收件人。可以自动生成测试账户并在网页界面预览邮件。

- **[使用 Gmail](/guides/using-gmail)**介绍了如何通过 OAuth2 或应用密码使用 Gmail 发送邮件，以及认证方式、发送限制和常见问题。

- **[接收邮件](/guides/receiving-email)**介绍了如何用 smtp-server 接收入站邮件，或用 ImapFlow 和 mailparser 读取现有邮箱。Nodemailer 本身只负责发送。

- **[使用 Deno](/guides/using-deno)**介绍了如何通过 npm 说明符在 Deno 中运行 Nodemailer，包括各项功能所需的权限标志和与 Node.js 的差异。

- **[取消发送](/guides/cancelling-a-send)**介绍了如何使用 `AbortSignal` 取消单次 `sendMail()` 调用或限制其时长，同时保持传输器和连接池可用。涵盖各阶段的中止行为、`EABORT` 错误和传输支持。

- **[Node.js 权限模型](/guides/node-permission-model)**介绍了如何在 `node --permission` 下运行 Nodemailer，各项功能所需的授权、不同 Node.js 版本的差异，以及如何识别被拒绝的操作。

- **[升级到 v11](/guides/upgrading-to-v11)**列出了 Nodemailer 11 更严格的邮件地址规则、无效地址的报告方式和代码检查事项。

## 另请参阅

- [Nodemailer](/)介绍了安装、运行要求和如何发送第一封邮件。
- [SMTP 传输](/smtp/)提供这些指南中所用配置项的完整参考。
- [邮件配置](/message/)列出了邮件可以携带的所有字段。
- [错误参考](/errors)提供了配置失败时的处理方法。

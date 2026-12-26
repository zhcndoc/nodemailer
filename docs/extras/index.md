---
title: 额外模块
sidebar_position: 8
description: 用于接收、构建、解析和预览电子邮件的辅助库。
---

除了 Nodemailer 本身之外，还有几个辅助库扩展了你在 Node.js 中处理电子邮件的能力。这些工具帮助你接收来信，程序化地构建邮件，解析原始邮件内容，以及在开发过程中预览邮件。

## 官方辅助库

这些包由 Nodemailer 团队维护，设计上与 Nodemailer 无缝协作。

1. [smtp-server](/extras/smtp-server) - 构建你自己的 SMTP 服务器以接受传入的邮件连接。适用于创建自定义邮件服务器、测试邮件流程或构建邮件接收应用。
2. [smtp-connection](/extras/smtp-connection) - 一款底层的 SMTP 客户端，用于与邮件服务器建立连接。这是 Nodemailer 的 [SMTP 传输](/smtp/) 的基础组件，单独暴露用于高级用例，即需要直接控制 SMTP 协议时使用。
3. [mailparser](/extras/mailparser) - 将原始邮件消息（RFC 822 格式）解析为结构化的 JavaScript 对象。流式解析器高效处理大型邮件，提取头部、正文内容和附件，转换为易于使用的格式。
4. [mailcomposer](/extras/mailcomposer) - 从 JavaScript 对象生成符合 RFC 822 的邮件消息。当你需要创建格式正确的 [MIME 消息](/message/)，但不立即发送时，例如存储草稿或传递给其他系统，该工具非常有用。

## Nodemailer 团队的项目

这些项目与 Nodemailer 由同一个团队开发和维护。

5. [EmailEngine](https://emailengine.app/?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=extras) 是自托管电子邮件 API，可将 Gmail、Microsoft 365 或 IMAP 账户转换为 REST 端点。它处理 OAuth2 和令牌刷新，通过 SMTP 发送邮件，并通过 Webhook 实时推送更新。EmailEngine 是源代码可用的商业软件，其许可收入支持 Nodemailer 开发。
6. [ImapFlow](https://imapflow.com/) 是基于 Promise 的现代 Node.js IMAP 客户端。它是 EmailEngine 的 IMAP 引擎，也可以独立使用，在任意 IMAP 服务器上读取和管理邮件。
7. [mailauth](https://github.com/postalsys/mailauth) 是一套电子邮件认证库，可验证和生成 SPF、DKIM、DMARC、ARC 和 BIMI 记录，帮助验证邮件真实性并提高投递成功率。

## 社区项目

以下是独立开源项目，可根据场景与 Nodemailer 搭配使用。

8. [email-templates](https://github.com/forwardemail/email-templates) - 一个完整的邮件模板管理框架。支持模板渲染、浏览器及 iOS 模拟器预览，并直接集成 Nodemailer 进行发送。
9. [preview-email](https://github.com/forwardemail/preview-email) - 一个开发工具，能自动在浏览器中打开邮件进行预览。它与 Nodemailer 配合使用，帮助你在发送给真实收件人前检查和调试邮件内容。

---

:::note
smtp-connection 和 mailcomposer 随 Nodemailer 打包，与已安装的 Nodemailer 版本一致。smtp-server 和 mailparser 由 Nodemailer GitHub 组织维护，以独立软件包发布。EmailEngine、ImapFlow 和 mailauth 来自同一个团队，EmailEngine 是源代码可用的商业软件，其余两个是开源项目。email-templates 和 preview-email 则由开源社区维护。
:::

## 另请参阅

- [接收邮件](/guides/receiving-email)介绍了如何按场景选择入站邮件模块。
- [SMTP Server](/extras/smtp-server) 可在自己的进程中接收 SMTP 邮件。
- [MailParser](/extras/mailparser) 将原始 RFC 822 邮件解析为结构化字段。
- [Mailcomposer](/extras/mailcomposer) 可只构建邮件而不发送。
- [SMTP Connection](/extras/smtp-connection) 可直接驱动 SMTP 会话。

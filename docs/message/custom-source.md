---
title: 自定义源
sidebar_position: 9
description: 提供您自己的预构建 RFC 822/EML 源，而不是让 Nodemailer 生成它。
---

有时您已经有一个格式完整的 RFC 822/EML 消息准备发送。这种情况可能出现在消息由其他系统创建、从存储中检索、使用 [MailParser](../extras/mailparser) 从 EML 文件解析，或使用 [Mailcomposer](../extras/mailcomposer) 生成。在这些情况下，您可以使用 **raw** 选项直接将预构建内容传递给 Nodemailer，Nodemailer 将发送它而不修改结构。

**raw** 选项可以在三个不同层级使用：

1. **整封消息** - 提供包含所有头部和正文内容的完整 RFC 822 文档。
2. **每个替代内容** - 提供预构建的 MIME 部分，如 `text/plain`、`text/html` 或其他替代内容类型。
3. **每个附件** - 提供完整的附件，包括其 MIME 头部和正文。

在各层级，`raw` 支持与附件内容相同的来源形式，包括字符串、`Buffer`、可读流、`{ path: "/path/to/message.eml" }` 或 `{ href: "https://example.com/message.eml" }`。

:::tip 始终设置信封
当您对整封消息使用 **raw** 时，必须明确提供 `envelope.from` 和 `envelope.to`。Nodemailer 不会从原始消息内容中解析这些值。信封告诉 [SMTP](../smtp/) 服务器在邮件传输过程中的发件人与收件人信息。
:::

## 示例

### 1. 字符串作为整封消息

```javascript
const message = {
  envelope: {
    from: "sender@example.com",
    to: ["recipient@example.com"],
  },
  raw: `From: sender@example.com
To: recipient@example.com
Subject: 你好，世界

你好，世界！`,
};
```

> 生成邮件时会保留原始内容中的换行符。SMTP 传输在发送时会将单独的 `\n` 统一为 `\r\n`。流传输、SES 等其他传输会保留原始内容。如需保证它们输出 CRLF，请设置邮件选项 `newline: 'windows'`。

### 2. EML 文件作为整封消息

您可以通过提供 `path` 属性（而非字符串）从磁盘文件中读取消息内容。

```javascript
const message = {
  envelope: {
    from: "sender@example.com",
    to: ["recipient@example.com"],
  },
  raw: {
    path: "/path/to/message.eml",
  },
};
```

路径可以是绝对路径，也可以是相对于当前工作目录（`process.cwd()`）的相对路径。

:::warning 不要根据不可信输入构建 `raw`
`raw` 的内容会原样投递。若允许用户控制 `{ path }` 或 `{ href }`，有可能在邮件中泄露本地文件或造成服务器端请求伪造。

处理不可信邮件数据时，请设置 [`disableFileAccess` 和 `disableUrlAccess`](./#security-options)。这两个选项与对附件的处理相同，也适用于 `raw`，分别以 `EFILEACCESS` 或 `EURLACCESS` 错误阻止发送。
:::

### 3. 字符串作为附件

当在 `attachments` 数组内使用 **raw** 时，您必须自行包含所有 MIME 头部。Nodemailer 不会自动添加 `Content-Type`、`Content-Disposition` 或其他任何头部。

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "自定义附件",
  attachments: [
    {
      raw: `Content-Type: text/plain
Content-Disposition: attachment; filename="notes.txt"

附加文本文件`,
    },
  ],
};
```

## 另请参阅

- [邮件配置](/message/)列出了自行提供原始邮件源时会被忽略的字段。
- [Mailcomposer](/extras/mailcomposer) 可生成你要发送的邮件源。
- [DKIM](/dkim/)介绍了如何签署自行构建的邮件。
- [SMTP 信封](/smtp/envelope)介绍了如何设置原始邮件源无法提供的信封地址。
- [流传输](/transports/stream)可用于检查实际发送的字节。

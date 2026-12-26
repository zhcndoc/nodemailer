---
title: SMTP 信封
sidebar_position: 4
description: 独立控制 MAIL FROM 和 RCPT TO 命令，与可见的邮件头信息分开。
---

当 Nodemailer 通过 SMTP 发送邮件时，它发送 **两层不同的信息**：

1. **邮件头** —— 收件人邮件客户端显示的可见元数据（`From:`，`To:`，`Subject:` 等）。
2. **SMTP 信封** —— 邮件服务器用来投递邮件和处理退信的路由指令（`MAIL FROM`，`RCPT TO`）。这些指令与邮件头分离，收件人不可见。

默认情况下，Nodemailer 会从 `from`、`to`、`cc` 和 `bcc` 字段提取邮件地址，**自动构建信封**。如果没有 `from`，则使用 `replyTo` 或 `sender` 地址执行 `MAIL FROM`。如果提供了 `from` 但地址无效，发送会失败。自动生成的信封适用于多数场景。

但是，如果你需要对信封进行精确控制，可以通过 `envelope` 属性来覆盖默认值。常见的使用场景包括：

- 实现 [VERP](https://en.wikipedia.org/wiki/Variable_envelope_return_path)（可变信封返回路径）以实现对每个收件人的退信跟踪
- 设置一个专门用于退信的地址，区别于可见的 `From:` 邮件头
- 发送邮件给不应该出现在可见邮件头中的收件人

## `envelope` 属性

```js
{
  envelope: {
    from: 'bounce+12345@example.com',          // 变为 MAIL FROM:
    to:   [                                    // 变为 RCPT TO:
      'alice@example.com',
      'Bob <bob@example.net>'
    ],
    requireTLSExtensionEnabled: true
  }
}
```

| 字段                         | 类型                      | 描述                                                                    |
| ------ | -------------------- | ---------------------------------------------------------------- |
| `from` | `string \| false` | **`MAIL FROM`** 命令使用的地址，即用于接收退信的回退路径。 |
| `to`                         | `string \| string[]`      | 添加到 **`RCPT TO`** 列表中的地址（实际投递的目标地址）。              |
| `cc`                         | `string \| string[]`      | _可选_。这些地址在生成信封时会合并进 `to` 列表。                        |
| `bcc`                        | `string \| string[]`      | _可选_。这些地址在生成信封时会合并进 `to` 列表。                        |
| `requireTLSExtensionEnabled` | `boolean` | _可选。_ 设为 `true` 时，将 `REQUIRETLS` 参数（RFC 8689）添加到 `MAIL FROM`。只有连接已加密，**且**服务器声明支持 `REQUIRETLS` 扩展时，发送才会成功，否则返回 `EREQUIRETLS`。 |

Nodemailer 接受所有受支持的[地址格式](../message/addresses)，包括 `user@example.com` 这样的纯地址、`Name <address>` 这样的名称与地址组合，或域名使用 UTF-8 的国际化地址。信封也可使用 `root` 这类无域名的本地用户名。

收件人[地址无效](/message/addresses#addresses-that-are-not-valid)时会从信封中剔除，并列入 `info.rejected`。若 `from` 无效，则发送失败。若要使用空回退路径（`MAIL FROM:<>`），例如发送退信，可将 `from` 设为 `false` 或空字符串。

### 完整示例

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```js
const nodemailer = require("nodemailer");

async function main() {
  // 创建传输方式（请替换为你自己的传输选项）
  const transport = nodemailer.createTransport({
    sendmail: true,
  });

  const info = await transport.sendMail({
    from: "Mailer <mailer@example.com>", // 可见的 From: 邮件头
    to: "Daemon <daemon@example.com>",   // 可见的 To: 邮件头
    envelope: {
      from: "bounce+12345@example.com",  // 实际的 MAIL FROM（用于退信）
      to: [
        // 实际的 RCPT TO 收件人（真正接收邮件的地址）
        "daemon@example.com",
        "mailer@example.com",
      ],
    },
    subject: "Custom SMTP envelope",
    text: "你好！",
  });

  console.log("Envelope used:", info.envelope);
  // => { from: 'bounce+12345@example.com', to: [ 'daemon@example.com', 'mailer@example.com' ] }
}

main().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```js
import nodemailer from "nodemailer";

async function main() {
  // Create a transport (replace with your own transport options)
  const transport = nodemailer.createTransport({
    sendmail: true,
  });

  const info = await transport.sendMail({
    from: "Mailer <mailer@example.com>", // Visible From: header
    to: "Daemon <daemon@example.com>",   // Visible To: header
    envelope: {
      from: "bounce+12345@example.com",  // Actual MAIL FROM (for bounces)
      to: [
        // Actual RCPT TO recipients (who really receive the email)
        "daemon@example.com",
        "mailer@example.com",
      ],
    },
    subject: "Custom SMTP envelope",
    text: "Hello!",
  });

  console.log("Envelope used:", info.envelope);
  // => { from: 'bounce+12345@example.com', to: [ 'daemon@example.com', 'mailer@example.com' ] }
}

main().catch(console.error);
```

</TabItem>
</Tabs>

:::tip
`sendMail()` 返回的对象总是包含一个 `envelope` 属性，显示实际发送的信封内容。它包含 `from`（发送者地址字符串）和 `to`（收件人地址数组）。生成信封时，Nodemailer 会将 `to`、`cc` 和 `bcc` 中的 **所有** 收件人合并到一个 `to` 数组中。
:::

---

### 什么时候应该覆盖信封？

- **VERP 或退信管理**。让每封邮件或每个收件人使用独立的退信地址，以追踪具体哪封邮件被退回。有关自动退信通知，另请参阅[投递状态通知（DSN）](../message/dsn)。
- **邮件列表** — 将同一封邮件发送给多个收件人，同时隐藏他们的地址（不显示在邮件头中）。
- **不同的返回路径** — 邮件头显示一个地址（`From:`），但退信转发到另一个地址，以实现集中退信处理。

如果没有特定理由自定义信封，建议让 Nodemailer 从邮件头自动生成信封。

## 另请参阅

- [地址](/message/addresses)介绍了邮件头地址，这些地址可以与信封地址不同。
- [邮件配置](/message/)介绍了 `envelope` 选项在邮件对象中的位置。
- [投递状态通知](/message/dsn)介绍了附加到信封命令上的 DSN 参数。
- [SMTP 传输](/smtp/)负责发出 `MAIL FROM` 和 `RCPT TO` 命令。
- [错误参考](/errors)解释了信封被拒时产生的 `EENVELOPE` 错误。

---
title: 使用 Ethereal 测试
sidebar_position: 1
description: 用 Ethereal.email 测试邮件发送，无需投递给真实收件人。
---

# 使用 Ethereal 测试

[Ethereal](https://ethereal.email/) 是免费的模拟 SMTP 服务，用于测试 Nodemailer 和其他邮件发送应用。发送到 Ethereal 的邮件会被捕获并显示在网页上，**绝不会投递**给真实收件人，适用于开发、测试和调试。

## 为什么使用 Ethereal？

- **无需发送真实邮件**，可以放心测试，避免误发给客户或同事
- **即时预览**，发送后可立即通过网页收件箱查看邮件
- **配置简单**，Nodemailer 可以自动生成凭据
- **免费使用**，无需注册，并提供适合开发的使用频率限制

## 自动创建测试账户

Nodemailer 内置了按需创建 Ethereal 测试账户的功能。调用 `nodemailer.createTestAccount()` 生成临时凭据：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// Create a test account automatically
const testAccount = await nodemailer.createTestAccount();

// Create a transporter using the test account
const transporter = nodemailer.createTransport({
  host: testAccount.smtp.host,
  port: testAccount.smtp.port,
  secure: testAccount.smtp.secure,
  auth: {
    user: testAccount.user,
    pass: testAccount.pass,
  },
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// Create a test account automatically
const testAccount = await nodemailer.createTestAccount();

// Create a transporter using the test account
const transporter = nodemailer.createTransport({
  host: testAccount.smtp.host,
  port: testAccount.smtp.port,
  secure: testAccount.smtp.secure,
  auth: {
    user: testAccount.user,
    pass: testAccount.pass,
  },
});
```

</TabItem>
</Tabs>

返回的 `testAccount` 对象包含：

| 属性 | 说明 |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| `user` | 生成的电子邮件地址 |
| `pass` | SMTP、IMAP 和 POP3 共用的密码 |
| `smtp.host` / `smtp.port` / `smtp.secure` | SMTP 连接设置（`smtp.ethereal.email:587`，STARTTLS） |
| `imap.host` / `imap.port` / `imap.secure` | IMAP 连接设置（`imap.ethereal.email:993`，隐式 TLS），供程序读取已发送的邮件 |
| `pop3.host` / `pop3.port` / `pop3.secure` | POP3 连接设置（`pop3.ethereal.email:995`，隐式 TLS） |
| `web` | Ethereal 网页界面的 URL |
| `mxEnabled` | 此地址能否接收来自 Ethereal 之外的邮件。以此方式创建的账户为 `false` |

:::note 邮件去了哪里？
Ethereal 账户不会向外投递。无论收件地址是什么，邮件都会回到发送该邮件的账户自己的收件箱，所以测试时可以使用虚构地址。`mxEnabled: false` 控制的是接收方向，该地址不接受外部服务器送来的邮件。
:::

:::tip 复用凭据
单个进程内，多次调用 `createTestAccount()` 默认会返回同一个缓存的账户，可设置环境变量 `ETHEREAL_CACHE=no` 禁用缓存。每次启动新进程都会生成新账户。如果想在同一个收件箱中查看多次运行产生的测试邮件，请保存并复用凭据。
:::

## 预览已发送的邮件

通过 Ethereal 发送邮件后，用 `nodemailer.getTestMessageUrl(info)` 取得浏览器预览链接：

```javascript
const info = await transporter.sendMail({
  from: '"Test Sender" <test@example.com>',
  to: "recipient@example.com",
  subject: "Test Email",
  text: "This is a test email sent via Ethereal!",
  html: "<p>This is a <b>test email</b> sent via Ethereal!</p>",
});

console.log("Message sent: %s", info.messageId);

// Get the Ethereal URL to preview this email
const previewUrl = nodemailer.getTestMessageUrl(info);
console.log("Preview URL: %s", previewUrl);
// Output: https://ethereal.email/message/...
```

在浏览器中打开预览 URL，即可查看邮件的实际效果，包括：

- 邮件头（From、To、Subject、Date 等）
- 纯文本和 HTML 正文
- 附件
- 原始邮件源

## 完整示例

下面是完整示例，将创建测试账户、发送邮件并输出预览链接：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

async function sendTestEmail() {
  // Generate a test account
  const testAccount = await nodemailer.createTestAccount();

  console.log("Test account created:");
  console.log("  User: %s", testAccount.user);
  console.log("  Pass: %s", testAccount.pass);

  // Create a transporter
  const transporter = nodemailer.createTransport({
    host: testAccount.smtp.host,
    port: testAccount.smtp.port,
    secure: testAccount.smtp.secure,
    auth: {
      user: testAccount.user,
      pass: testAccount.pass,
    },
  });

  // Send a test message
  const info = await transporter.sendMail({
    from: `"Test App" <${testAccount.user}>`,
    to: "recipient@example.com",
    subject: "Hello from Ethereal!",
    text: "This message was sent using Ethereal.",
    html: "<p>This message was sent using <b>Ethereal</b>.</p>",
  });

  console.log("Message sent: %s", info.messageId);
  console.log("Preview: %s", nodemailer.getTestMessageUrl(info));
}

sendTestEmail().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

async function sendTestEmail() {
  // Generate a test account
  const testAccount = await nodemailer.createTestAccount();

  console.log("Test account created:");
  console.log("  User: %s", testAccount.user);
  console.log("  Pass: %s", testAccount.pass);

  // Create a transporter
  const transporter = nodemailer.createTransport({
    host: testAccount.smtp.host,
    port: testAccount.smtp.port,
    secure: testAccount.smtp.secure,
    auth: {
      user: testAccount.user,
      pass: testAccount.pass,
    },
  });

  // Send a test message
  const info = await transporter.sendMail({
    from: `"Test App" <${testAccount.user}>`,
    to: "recipient@example.com",
    subject: "Hello from Ethereal!",
    text: "This message was sent using Ethereal.",
    html: "<p>This message was sent using <b>Ethereal</b>.</p>",
  });

  console.log("Message sent: %s", info.messageId);
  console.log("Preview: %s", nodemailer.getTestMessageUrl(info));
}

sendTestEmail().catch(console.error);
```

</TabItem>
</Tabs>

运行此脚本后，输出类似：

```
Test account created:
  User: abc123@ethereal.email
  Pass: XyZ789AbCdEf
Message sent: <abc123@ethereal.email>
Preview: https://ethereal.email/message/AbCdEfGhIjKl
```

## 使用服务预设

如果已有 Ethereal 凭据，可以使用 `service: "Ethereal"` 服务预设，无需调用 `createTestAccount()`：

```javascript
const transporter = nodemailer.createTransport({
  service: "Ethereal",
  auth: {
    user: "existing-user@ethereal.email",
    pass: "existing-password",
  },
});
```

## 集成测试框架

Ethereal 可以配合 Jest、Mocha 等测试框架。请在测试的初始化阶段创建一次测试账户，随后复用：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

let transporter;
let testAccount;

beforeAll(async () => {
  testAccount = await nodemailer.createTestAccount();
  transporter = nodemailer.createTransport({
    host: testAccount.smtp.host,
    port: testAccount.smtp.port,
    secure: testAccount.smtp.secure,
    auth: {
      user: testAccount.user,
      pass: testAccount.pass,
    },
  });
});

test("sends welcome email", async () => {
  const info = await transporter.sendMail({
    from: "app@example.com",
    to: "newuser@example.com",
    subject: "Welcome!",
    text: "Thanks for signing up.",
  });

  expect(info.messageId).toBeDefined();
  expect(info.accepted).toContain("newuser@example.com");

  // Optionally log the preview URL for manual inspection
  console.log("Preview:", nodemailer.getTestMessageUrl(info));
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

let transporter;
let testAccount;

beforeAll(async () => {
  testAccount = await nodemailer.createTestAccount();
  transporter = nodemailer.createTransport({
    host: testAccount.smtp.host,
    port: testAccount.smtp.port,
    secure: testAccount.smtp.secure,
    auth: {
      user: testAccount.user,
      pass: testAccount.pass,
    },
  });
});

test("sends welcome email", async () => {
  const info = await transporter.sendMail({
    from: "app@example.com",
    to: "newuser@example.com",
    subject: "Welcome!",
    text: "Thanks for signing up.",
  });

  expect(info.messageId).toBeDefined();
  expect(info.accepted).toContain("newuser@example.com");

  // Optionally log the preview URL for manual inspection
  console.log("Preview:", nodemailer.getTestMessageUrl(info));
});
```

</TabItem>
</Tabs>

## 按环境切换传输方式

一种常见做法是集中管理传输配置。这样可以轻松地在开发和测试时使用 Ethereal，部署时切换到生产邮件服务：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

function createTransport() {
  if (process.env.NODE_ENV === "production") {
    // Production: send real emails
    return nodemailer.createTransport({
      host: "smtp.sendgrid.net",
      port: 587,
      secure: false,
      auth: {
        user: process.env.SMTP_USERNAME,
        pass: process.env.SMTP_PASSWORD,
      },
    });
  }

  // Development/Testing: capture emails with Ethereal
  return nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false,
    auth: {
      user: process.env.ETHEREAL_USERNAME,
      pass: process.env.ETHEREAL_PASSWORD,
    },
  });
}

module.exports = createTransport;
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

function createTransport() {
  if (process.env.NODE_ENV === "production") {
    // Production: send real emails
    return nodemailer.createTransport({
      host: "smtp.sendgrid.net",
      port: 587,
      secure: false,
      auth: {
        user: process.env.SMTP_USERNAME,
        pass: process.env.SMTP_PASSWORD,
      },
    });
  }

  // Development/Testing: capture emails with Ethereal
  return nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false,
    auth: {
      user: process.env.ETHEREAL_USERNAME,
      pass: process.env.ETHEREAL_PASSWORD,
    },
  });
}

export default createTransport;
```

</TabItem>
</Tabs>

其他测试方法包括通过[流传输](/transports/stream)获取生成的邮件，无需建立网络连接，或使用 [smtp-server](/extras/smtp-server) 在本地运行邮件服务器。

## 与其他测试方案对比

| 方案 | 真实投递 | 收件箱预览 | 所需设置 |
| ------ | ------------- | ------------- | -------------- |
| **Ethereal** | 否 | 是 | 无，自动生成 |
| [Mailtrap](https://mailtrap.io/) | 否 | 是 | 注册账户 |
| [Mailhog](https://github.com/mailhog/MailHog) | 否 | 是 | 本地安装 |
| 真实 SMTP 服务 | 是 | 不适用 | 服务商账户 |

Ethereal 适合快速开发和测试。团队协作或 CI/CD 流水线可考虑 Mailtrap 或 Mailhog 等自托管方案。

## 另请参阅

- [流传输](/transports/stream)可以在无网络的环境中检查生成的邮件。
- [SMTP 传输](/smtp/)可以在测试结束后将同一份代码指向真实服务器。
- [邮件配置](/message/)列出了测试时可填写的字段。
- [邮件演示场](/message/playground)可在浏览器中预览邮件对象。
- [错误参考](/errors)解释了测试发送失败时的错误。

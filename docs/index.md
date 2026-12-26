---
title: Nodemailer 介绍
sidebar_position: 1
description: 使用 Node.js 轻松发送电子邮件，无运行时依赖。
---

# Nodemailer

**使用 Node.js 轻松发送电子邮件！**

Nodemailer 是 Node.js 中最流行的电子邮件发送库。它使发送电子邮件变得简单且安全，无需管理任何运行时依赖。

```bash title="Install with npm"
npm install nodemailer
```

:::tip 来自 Nodemailer 团队
[**EmailEngine**](https://emailengine.app/?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=index) 是自托管电子邮件 API，可将 Gmail、Microsoft 365 或 IMAP 账户转换为 REST 端点，支持托管 OAuth2、入站邮件 Webhook 和内置发送。EmailEngine 的许可收入支持 Nodemailer 的开发。
:::

## 为什么选择 Nodemailer？

- **零运行时依赖** - 所有所需功能都包含在一个维护良好的单一包中。
- **安全为重** - 设计避免了影响其他 Node.js 邮件库的远程代码执行漏洞。
- **完整支持 Unicode**，可以发送含任意字符的邮件，包括表情符号。
- **跨平台支持** - 在 Linux、macOS 和 Windows 上表现一致，无需本地插件（适合 Azure 等云环境）。
- **HTML 和纯文本邮件**。同时提供 `html` 和 `text`，Nodemailer 会自动构建合适的多部分邮件。
- **[附件](./message/attachments/)**和**[内嵌图像](./message/embedded-images/)**，可在邮件中附加文件或内嵌图片。
- **内建 TLS/STARTTLS 加密** - 自动处理安全连接。
- **多种 [传输方式](./transports/)** - 通过 [SMTP](./smtp/)、[Sendmail](./transports/sendmail/)、[Amazon SES](./transports/ses/)、[流传输](./transports/stream/) 等多种方式发送。
- **[DKIM 签名](./dkim/)** 与 **[OAuth2 认证](./smtp/oauth2/)** - 企业级邮件认证。
- **[代理支持](./smtp/proxies/)** - 通过代理路由邮件，适用于受限网络环境。
- **[插件 API](./plugins/)** - 通过 [自定义插件](./plugins/create/) 扩展功能，实现高级邮件处理。
- **集成 [Ethereal.email](https://ethereal.email)**，可立即生成供[本地开发和测试](./guides/testing-with-ethereal)使用的测试账户。

## 要求

Nodemailer 10 需要 **Node.js 20 或更高版本**。使用更早版本的 Node.js 时，请使用 Nodemailer 9.x。无需安装额外的系统库、服务或构建工具。Nodemailer 也支持 Deno 2，参见[使用 Deno](./guides/using-deno)。如需在 Node.js 权限模型（`node --permission`）下运行，参见 [Node.js 权限模型](./guides/node-permission-model)。

软件包同时提供 ES 模块和 CommonJS 构建，可使用任一种导入方式：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";
```

</TabItem>
</Tabs>

软件包自带 TypeScript 类型定义。`@types/nodemailer` 仅适用于 Nodemailer 9 及更早版本，与 Nodemailer 10 同时安装会导致类型声明冲突，请在升级时卸载。

本站的所有代码示例均提供 **CommonJS** 和 **ESM** 选项卡。选择与你的项目匹配的一项后，本站其他页面也会沿用这一选择。

## 快速开始

使用 Nodemailer 发送邮件分为三个步骤：

1. **创建传输器** —— 配置你的 [SMTP 服务器](./smtp/)或其他支持的[传输方式](./transports/)。
2. **编写邮件** —— 定义发件人、收件人、主题及[内容](./message/)。
3. **发送邮件** —— 调用 `transporter.sendMail()` 并传入邮件选项。

## 创建传输器

**传输器**是负责连接邮件服务并发送邮件的对象。创建一个传输器后，可以用它发送多封邮件。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// Create a transporter using SMTP
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // use STARTTLS (upgrade connection to TLS after connecting)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// Create a transporter using SMTP
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // use STARTTLS (upgrade connection to TLS after connecting)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
</Tabs>

`createTransport(transport[, defaults])` 函数返回一个可复用的传输器实例。

| 参数 | 类型或说明 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **transport** | **对象、字符串或插件**。可传入配置对象（如上所示）、连接 URL（例如 `"smtp://user:pass@smtp.example.com:587"`）或已配置的传输插件。 |
| **defaults** | _对象（可选）_。通过该传输器发送邮件时自动合并的默认值，可用于统一设置 `from` 地址或自定义邮件头。 |

:::tip 复用传输器
在应用启动时创建传输器**一次**，并用它发送所有邮件。为每封邮件重新创建传输器会浪费资源，每个传输器都会建立网络连接，并且可能执行认证。
:::

### 其他传输方式

- **SMTP**。参见 [SMTP 指南](./smtp/)中的完整配置选项列表。
- **SES**。使用 [SES 传输](./transports/ses/)通过 Amazon Simple Email Service 发送邮件。
- **Sendmail**。使用 [sendmail 传输](./transports/sendmail/)将邮件传给本地 sendmail 可执行文件。
- **流或 JSON**。使用[流传输](./transports/stream/)生成流式或 JSON 格式的 RFC 822 邮件，便于测试。
- **插件**。Nodemailer 可以通过任何实现 `send(mail, callback)` 接口的传输器发送邮件，详见[传输插件文档](./plugins/create/#transports)。

## 验证连接（可选）

在发送邮件前，可以先确认 Nodemailer 能否连接到 SMTP 服务器，以便尽早发现配置错误。

```javascript
try {
  await transporter.verify();
  console.log("Server is ready to take our messages");
} catch (err) {
  console.error("Verification failed:", err);
}
```

## 发送邮件 {#send-a-message}

创建传输器后，调用 `transporter.sendMail(message[, callback])` 即可发送邮件。

```javascript
try {
  const info = await transporter.sendMail({
    from: '"Example Team" <team@example.com>', // sender address
    to: "alice@example.com, bob@example.com", // list of recipients
    subject: "Hello", // subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // HTML body
  });

  console.log("Message sent: %s", info.messageId);
  // Preview URL is only available when using an Ethereal test account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
} catch (err) {
  console.error("Error while sending mail:", err);
}
```

### 参数

| 参数 | 说明 |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| **message** | 包含邮件内容和邮件头的对象，详见[邮件配置](./message/)。 |
| **callback** | _可选_。函数签名为 `(err, info) => {}`。省略时，`sendMail` 返回 Promise。 |

### 响应对象

成功时返回的 `info` 对象包含：

| 属性 | 说明 |
| ---------------- | ---------------------------------------------------------------------------------- |
| `messageId` | 分配给邮件的 **Message-ID** 邮件头值。 |
| `envelope` | 包含 [SMTP 信封](./smtp/envelope)地址（`from` 和 `to`）的对象。 |
| `accepted` | 服务器已接受的收件人地址数组。 |
| `rejected` | 服务器拒绝的收件人和[地址无效](./message/addresses#addresses-that-are-not-valid)的收件人组成的数组。 |
| `rejectedErrors` | 每个被拒收件人对应的错误对象数组，包含拒绝原因。仅在至少有一个收件人被拒时提供。 |
| `response` | 从 SMTP 服务器收到的最终响应字符串。 |
| `serverMessageId` | 服务器在最终响应中用已知格式返回邮件标识时，这是服务器分配的 **Message-ID**，例如 Microsoft 365、Outlook.com 和 Amazon SES。使用这些服务器时，实际投递的邮件头采用这一值。其他格式的响应不会设置该字段，邮件仍使用 `messageId`。 |
| `ehlo` | 服务器在 `EHLO` 响应中返回的能力列表，例如 `['PIPELINING', '8BITMIME', 'SMTPUTF8', 'AUTH LOGIN PLAIN']`。可用来检查服务器是否支持 `DSN` 等扩展。 |
| `envelopeTime` | 交换信封（`MAIL FROM` 和 `RCPT TO`）所耗的毫秒数。 |
| `messageTime` | 信封被接受后，以流式方式发送邮件正文所耗的毫秒数。 |
| `messageSize` | 实际传输的邮件大小，单位为字节。 |

上述属性由 SMTP 传输提供。其他传输方式会返回各自适用的属性，例如[流传输](./transports/stream/)会添加 `message`，省略 SMTP 专用字段。无论使用哪种传输方式，收件人地址无效时都会设置 `rejected` 和 `rejectedErrors`。

:::info 部分成功
邮件有多个收件人时，只要**至少有一个**有效地址被服务器接受，就视为**已发送**。通过 `rejected` 数组查看哪些地址失败。
:::

### 错误处理

```javascript
try {
  const info = await transporter.sendMail(message);
  console.log("Message sent:", info.messageId);

  if (info.rejected.length > 0) {
    console.warn("Some recipients were rejected:", info.rejected);
  }
} catch (err) {
  switch (err.code) {
    case "ECONNECTION":
    case "ETIMEDOUT":
      console.error("Network error - retry later:", err.message);
      break;
    case "EAUTH":
      console.error("Authentication failed:", err.message);
      break;
    case "EENVELOPE":
      // err.rejected is only present when every recipient was refused
      console.error("Invalid envelope:", err.message, err.rejected || []);
      break;
    default:
      console.error("Send failed:", err.message);
  }
}
```

完整错误代码表见[错误参考](./errors)。

## 传输器事件

可以监听传输器发出的事件：

| 事件 | 说明 |
| ------- | --------------------------------------------------------------------------------------------------- |
| `idle` | [池化](./smtp/pooled)传输器还有容量接收更多邮件时触发。 |
| `error` | 发生传输级错误时触发，例如连接失败。 |
| `token` | 生成新的 [OAuth2](./smtp/oauth2) 访问令牌时触发，可用于持久保存令牌。 |

```javascript
// Listen for OAuth2 token updates
transporter.on("token", (token) => {
  console.log("New access token for %s:", token.user, token.accessToken);
});
```

## 源代码与许可证

Nodemailer 是开源软件，采用 [MIT 无归属许可证 (MIT-0)](./license) 授权。这意味着你可以自由在任何项目中使用，无需注明出处。在 [GitHub](https://github.com/nodemailer/nodemailer) 浏览源代码。

## 另请参阅

- [SMTP 传输](./smtp/)列出了默认传输支持的连接、认证和 TLS 选项。
- [邮件配置](./message/)完整列出了从 `from` 和 `to` 到附件和自定义邮件头的所有字段。
- [使用 Ethereal 测试](./guides/testing-with-ethereal)介绍了如何将邮件发到测试收件箱，避免投递给真实收件人。
- [错误参考](./errors)介绍了各个 `err.code` 的含义和处理方法。
- [常用服务](./smtp/well-known-services)介绍了如何用服务商名称省去设置主机和端口。

---

由 [Andris Reinman](https://github.com/andris9) 用心打造，标志由 Sven Kristjansen 设计。

---
title: 自定义认证
sidebar_position: 6
description: 使用自定义认证机制（如 NTLM 或 CRAM-MD5）扩展 SMTP 传输。
---

Nodemailer 的 [SMTP 传输](./index.md)开箱即支持 LOGIN、PLAIN、CRAM-MD5 和 [XOAUTH2](./oauth2) 等常见认证机制。对于使用专有或少见认证方法的 SMTP 服务器，可以创建自定义认证处理程序。

## 何时需要自定义处理器？

连接到 SMTP 服务器时，服务器会声明它支持哪些认证方法。例如，服务器可能返回：

```
250-AUTH LOGIN PLAIN MY-CUSTOM-METHOD
```

在这个响应中，服务器列出了三种可用的认证方法。Nodemailer 已经知道如何处理 **LOGIN** 和 **PLAIN**，但无法识别 **MY-CUSTOM-METHOD**。如果没有自定义处理器，Nodemailer 无法使用此方法进行认证。

通过提供一个与方法名称完全匹配的处理器，你可让 Nodemailer 完成认证过程。

Nodemailer 只会自动选择自己能识别的机制（PLAIN、LOGIN、CRAM-MD5、XOAUTH2）。即使服务器声明支持某个自定义机制，也需要将 `auth.method` 设为对应的处理程序名称。此方式也可用来替换内置机制。

---

## 定义处理器

要创建自定义认证处理器，请在你的 transporter 选项中添加一个 `customAuth` 对象。该对象的每个键是认证方法名称（不区分大小写，但通常使用大写），对应的值是一个执行认证流程的函数。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// Define the custom authentication handler
async function myCustomMethod(ctx) {
  // Build and send the AUTH command with your custom data
  // This example sends a base64-encoded password (adapt to your server's requirements)
  const response = await ctx.sendCommand(
    "AUTH MY-CUSTOM-METHOD " + Buffer.from(ctx.auth.credentials.pass).toString("base64")
  );

  // Check if the server accepted the authentication
  // SMTP success codes are in the 2xx range (typically 235 for successful auth)
  if (response.status < 200 || response.status >= 300) {
    throw new Error("Authentication failed: " + response.text);
  }
}

const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  auth: {
    type: "custom",                // any value other than "OAuth2" works; the handler is selected via "method" below
    method: "MY-CUSTOM-METHOD",    // specifies which handler to use
    user: "username",
    pass: "verysecret",
  },
  customAuth: {
    "MY-CUSTOM-METHOD": myCustomMethod,
  },
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// Define the custom authentication handler
async function myCustomMethod(ctx) {
  // Build and send the AUTH command with your custom data
  // This example sends a base64-encoded password (adapt to your server's requirements)
  const response = await ctx.sendCommand(
    "AUTH MY-CUSTOM-METHOD " + Buffer.from(ctx.auth.credentials.pass).toString("base64")
  );

  // Check if the server accepted the authentication
  // SMTP success codes are in the 2xx range (typically 235 for successful auth)
  if (response.status < 200 || response.status >= 300) {
    throw new Error("Authentication failed: " + response.text);
  }
}

const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  auth: {
    type: "custom",                // any value other than "OAuth2" works; the handler is selected via "method" below
    method: "MY-CUSTOM-METHOD",    // specifies which handler to use
    user: "username",
    pass: "verysecret",
  },
  customAuth: {
    "MY-CUSTOM-METHOD": myCustomMethod,
  },
});
```

</TabItem>
</Tabs>

### 处理器函数签名

```ts
(ctx: HandlerContext) => Promise<void> | void
```

你的处理器函数接收一个上下文对象 (`ctx`)，并可以通过两种方式表示完成状态：

1. **使用 Promise（推荐）**：返回一个 Promise，成功时 resolve，失败时 reject。你也可以用 async 函数，其本身返回 Promise。

2. **使用回调方式**：调用 `ctx.resolve()` 表示成功，调用 `ctx.reject(err)` 表示失败。适用于回调驱动的代码场景。

### 上下文对象属性

上下文对象 (`ctx`) 提供了完成认证所需的所有信息：

#### `ctx.auth`

规范化的认证对象，包含 `type`、`user`、`credentials` 和 `method`。`auth` 对象的自定义顶层属性**不会**被保留。额外的值应放在 `auth.options`，可通过 `ctx.auth.credentials.options` 访问，参见下文。

#### `ctx.auth.credentials`

身份验证凭据的便捷别名：

| 属性       | 描述                                  |
| --------- | -------------------------------------------------- |
| `user`     | 来自 `auth.user` 的用户名             |
| `pass`     | 来自 `auth.pass` 的密码               |
| `options`  | 来自 `auth.options` 的其他附加选项    |

#### `ctx.method`

所使用的认证方法名称，即转换为大写的 `auth.method` 值。

#### `ctx.extensions`

由 Nodemailer 在服务器问候中识别出的 SMTP 扩展数组。可能的值包括 `SMTPUTF8`、`DSN`、`8BITMIME`、`REQUIRETLS`、`PIPELINING` 和 `SIZE`。如果认证方法依赖某项服务器功能，可以检查此数组。`STARTTLS` 不会出现在数组中，因为它会触发 TLS 升级。

#### `ctx.authMethods`

Nodemailer 在服务器问候中识别出的认证方法数组，只会识别 `PLAIN`、`LOGIN`、`CRAM-MD5` 和 [`XOAUTH2`](./oauth2)。服务器声明的自定义方法名**不会**出现在这里，不能用此列表检查自定义方法。

#### `ctx.maxAllowedSize`

服务器接受的最大消息大小（字节为单位），若服务器未声明限制，则为 `false`。

### `ctx.sendCommand(command)`

向服务器发送原始 SMTP 命令，返回一个 Promise，resolve 时带服务端响应。这是你实现认证协议的主要手段。

**响应对象属性：**

| 属性        | 示例                                | 描述                                  |
| ---------- | ------------------------------------- | ------------------------------------------- |
| `status`    | `235`                             | SMTP 状态码（数字类型）               |
| `code`      | `2.7.0`                           | 增强状态码（如果有）                  |
| `text`      | `Authentication successful`       | 服务器的人类可读消息                  |
| `response`  | `235 2.7.0 Authentication successful` | 服务器完整响应行                     |
| `command`   | `AUTH MY-CUSTOM-METHOD ...`       | 发送的命令                           |

**回调风格：**

若你偏好回调，可以为 `sendCommand` 提供一个可选回调：

```javascript
ctx.sendCommand(command, (err, response) => {
  if (err) {
    return ctx.reject(err);
  }
  // 处理响应...
  ctx.resolve();
});
```

### `ctx.resolve()` 和 `ctx.reject(err)`

不使用 Promise 时，用这两个方法标示认证结果：

- **`ctx.resolve()`**：认证成功时调用。
- **`ctx.reject(err)`**：认证失败时调用，参数为 Error 对象或错误消息。

如果你使用 async 函数或 Promise，一般不需要直接调用它们。

---

## 传递额外参数

如果认证方法需要不仅仅是用户名和密码，还可在 `auth` 配置中包含一个 `options` 对象。这些额外参数可通过 `ctx.auth.credentials.options` 访问。

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  auth: {
    type: "custom",
    method: "MY-CUSTOM-METHOD",
    user: "username",
    pass: "verysecret",
    options: {
      clientId: "my-client-id",
      applicationId: "my-app",
    },
  },
  customAuth: {
    "MY-CUSTOM-METHOD": async (ctx) => {
      // 通过 ctx.auth.credentials.options 访问额外参数
      const { clientId, applicationId } = ctx.auth.credentials.options;

      // 使用自定义逻辑生成令牌
      const token = await generateSecretToken(clientId, applicationId);

      // 发送认证命令
      const response = await ctx.sendCommand("AUTH MY-CUSTOM-METHOD " + token);

      if (response.status < 200 || response.status >= 300) {
        throw new Error("认证失败: " + response.text);
      }
    },
  },
});
```

---

## 社区提供的处理器

以下包提供了针对特定认证方法的现成处理器：

| 机制      | 包名                                                                        | 备注                             |
| --------- | ---------------------------------------------------------------------------- | ------------------------------------------ |
| NTLM      | [`nodemailer-ntlm-auth`](https://github.com/nodemailer/nodemailer-ntlm-auth) | Windows 集成认证 (NTLM)          |
| CRAM-MD5 | [`nodemailer-cram-md5`](https://github.com/nodemailer/nodemailer-cram-md5) | 旧版插件。新版 Nodemailer 已原生支持 CRAM-MD5，无需此插件。 |

## 另请参阅

- [SMTP 传输](/smtp/)介绍了自定义处理程序所替代的 `auth` 选项。
- [OAuth2](/smtp/oauth2)介绍了内置令牌机制，可作为实现自定义认证的参考。
- [SMTP Connection](/extras/smtp-connection) 是运行处理程序的客户端。
- [错误参考](/errors)介绍了如何正确报告认证失败。
- [创建插件](/plugins/create)介绍了其他扩展点。

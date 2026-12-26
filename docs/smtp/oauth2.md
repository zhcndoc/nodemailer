---
title: OAuth2
sidebar_position: 2
description: 使用 OAuth2 访问令牌代替密码进行安全的 SMTP 身份验证。
---

OAuth2 允许您的应用使用短期有效的访问令牌，而不是存储密码，与邮件服务器进行身份验证。这种方法更加安全，因为令牌具有特定权限范围，可以随时撤销，并且在泄露时可以重新生成。如果令牌泄露，潜在的损害是有限且受控的，而泄露的密码则可能允许更广泛的访问权限。

1. [与提供商无关的 OAuth2 身份验证](#oauth-token)
2. [Gmail 专用助手](#oauth-gmail)

:::tip

管理 OAuth2 凭据需要配置多个环节。Nodemailer 团队的 [**EmailEngine**](https://emailengine.app/sending-emails?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=oauth2) 可注册账户、运行 OAuth2 流程并刷新令牌，Nodemailer 可直接通过它发送邮件而无需单独配置认证。

:::

### 与提供商无关的 OAuth2 身份验证 {#oauth-token}

当您的 SMTP 服务器接受标准的用户名和访问令牌对进行身份验证时，请使用此方法。这是最简单的 OAuth2 方式，因为您直接向 Nodemailer 提供预生成的令牌，无需涉及客户端密钥或刷新令牌。

- **auth** - 身份验证对象

  - **type** - 必须设置为 `'OAuth2'`
  - **user** - 要认证的电子邮件地址（必填）
  - **accessToken** - 有效的 OAuth2 访问令牌（必填）
  - **expires** - 以毫秒为单位的 UNIX 时间戳，表示访问令牌的过期时间（可选）

> **令牌权限范围**
> 不同的邮件提供商要求不同的 OAuth 权限才能允许 SMTP 访问：
>
> - **Gmail** 要求令牌包含 `https://mail.google.com/` 作用域，完整配置步骤见[使用 Gmail](../guides/using-gmail)
> - **Outlook** - 您的令牌必须包含 `https://outlook.office.com/SMTP.Send` 权限范围

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    user: "user@example.com",
    accessToken: "ya29.Xx_XX0xxxxx-xX0X0XxXXxXxXXXxX0x",
  },
});
```

:::tip

当使用非连接池方式的传输（默认方式）时，可以在每条邮件中覆盖身份验证凭据。这意味着您可以创建一个传输器，并针对每条邮件在 `sendMail` 选项中传递不同的令牌。有关连接池与非连接池传输的详细信息，请参见[连接池 SMTP 连接](./pooled)。

:::

### Gmail 专用助手 {#oauth-gmail}

Nodemailer 内置了专用于 Gmail 的 OAuth2 令牌管理辅助工具，可以自动刷新过期令牌、通过服务账户生成新令牌，或接入自定义令牌提供方。有关常规 Gmail 配置以及使用应用密码的认证方式，请参阅[使用 Gmail](../guides/using-gmail)。

#### 三方授权的 OAuth2 身份验证 {#oauth-3lo}

三方授权 OAuth2（也称为“3LO”）中，您的应用通过交互式授权流程请求用户授权。用户授权后，您的应用会获得一个 _刷新令牌_。Nodemailer 会存储此刷新令牌，并在当前访问令牌过期时自动生成新的访问令牌，因此您无需自己处理令牌刷新逻辑。

- **auth** - 身份验证对象

  - **type** - 必须设置为 `'OAuth2'`
  - **user** - 发送邮件的邮箱地址（必填）
  - **clientId** - 从 Google Cloud 控制台获得的 OAuth2 客户端 ID（必填）
  - **clientSecret** - 从 Google Cloud 控制台获得的 OAuth2 客户端密钥（必填）
  - **refreshToken** - 用户授权流程中获得的刷新令牌（必填）
  - **accessToken** - 当前访问令牌（可选；如未提供或已过期，Nodemailer 会自动生成）
  - **expires** - 以毫秒为单位的 UNIX 时间戳，表示访问令牌的过期时间（可选）
  - **accessUrl** 是自定义令牌端点 URL（可选，默认为 Google 的 OAuth2 令牌端点 `https://accounts.google.com/o/oauth2/token`）。该 URL 必须直接响应，自 v11.0.2 起，重定向会报错
  - **timeout** - 访问令牌有效期（秒）（可选；当知道令牌有效时长但不确切知道过期时间戳时使用）
  - **customHeaders** - 令牌刷新请求中附加的 HTTP 头（可选）
  - **customParams** - 令牌刷新请求中附加的参数（可选）
  - **tls** 是 HTTPS 令牌请求的可选 TLS 设置，默认严格验证证书。如果端点使用私有 CA，请通过 `tls.ca` 配置受信任的 CA。

:::note 令牌被拒时自动重试
如果 SMTP 服务器在认证期间拒绝当前访问令牌，Nodemailer 会自动获取新令牌，可以使用刷新令牌、服务账户，或用 `renew = true` 调用令牌提供回调，随后重新尝试认证一次。
:::

#### 两方认证（服务账户） {#oauth-2lo}

两方认证 OAuth2（也称为“2LO”）利用 Google 服务账户来模拟用户，无需交互式授权。此方法适用于服务器到服务器通信或无法进行用户交互的自动化系统。服务账户必须在 Google Workspace 中启用域范围委派，才能模拟用户。

- **auth** - 身份验证对象

  - **type** - 必须设置为 `'OAuth2'`
  - **user** - 要模拟并发送身份的邮箱地址（必填）
  - **serviceClient** - 来自服务账户 JSON 密钥文件的 `client_id`（必填）
  - **privateKey** - 服务账户私钥（PEM 格式，来自服务账户 JSON 密钥文件）（必填）
  - **scope** - 请求的 OAuth 权限范围（可选；默认 `'https://mail.google.com/'`）
  - **serviceRequestTimeout** 指生成的令牌所请求的有效期，以秒为单位，用作 JWT 的过期声明。可选，默认 300 秒，最长 3600 秒

上文为三方 OAuth2 流程介绍的 `customHeaders` 和 `customParams` 选项，也可用于服务账户的令牌请求。

#### 使用自定义令牌处理 {#custom-handling}

如果您有自己的令牌管理系统，可以注册一个回调函数，Nodemailer 在需要访问令牌时会调用此函数。您可以完全控制令牌的获取和管理。

通过 `transporter.set('oauth2_provision_cb', callback)` 注册回调，也可在传输选项中将其作为 `auth.provisionCallback` 提供。回调接收三个参数：

- `user` - 需要令牌的电子邮件地址
- `renew` - 布尔值，表示之前的令牌是否失效，需要刷新
- `cb` 是接收结果的回调函数，签名为 `cb(error, accessToken, expires)`。`expires` 为可选的绝对过期时间，以毫秒为单位的 UNIX 时间戳表示。省略它会禁用令牌缓存

```js
transporter.set("oauth2_provision_cb", (user, renew, cb) => {
  const token = userTokens[user];
  if (!token) return cb(new Error("未知用户"));
  cb(null, token);
});
```

回调在发送时解析，适用于每个连接，无论是否启用了连接池，以及是否为单封邮件提供了 `auth` 对象。可在 `createTransport()` 后注册回调。

#### 令牌更新通知 {#update-notification}

当 Nodemailer 生成新的访问令牌（无论是通过刷新令牌还是服务账户）时，会触发 `token` 事件。您可以监听此事件以保存新令牌，减少令牌刷新请求次数。

```js
transporter.on("token", (t) => {
  console.log("用户:", t.user);
  console.log("新访问令牌:", t.accessToken);
  console.log("过期时间:", new Date(t.expires));
});
```

#### 示例 {#examples}

:::tip
以下示例都使用了明确的 `host`、`port` 和 `secure` 设置。对于 Gmail 和其他常用提供商，您可以使用 `service: "gmail"` 来简化配置。完整支持的服务列表请见[知名服务](./well-known-services)。
:::

<Tabs groupId="oauth2-setup">
<TabItem value="token" label="Existing token">

当已有有效的访问令牌并希望用它认证时，使用此方式。Nodemailer 不会自动刷新令牌，令牌过期后发送将失败。

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    user: "user@example.com",
    accessToken: "ya29.Xx_XX0xxxxx-xX0X0XxXXxXxXXXxX0x",
  },
});
```

</TabItem>
<TabItem value="callback" label="Custom handler">

当独立的令牌服务或数据库按需发放令牌时，使用此方式。每个连接都会查询回调，无需为单封邮件提供 `auth`。

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: { type: "OAuth2", user: "user@example.com" },
});

transporter.set("oauth2_provision_cb", (user, renew, cb) => {
  cb(null, userTokens[user]);
});

transporter.sendMail({
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "Message",
  text: "Token provided by the custom handler",
});
```

</TabItem>
<TabItem value="3lo" label="Refresh token (3LO)">

当已有 OAuth2 客户端凭据和通过用户授权流程取得的刷新令牌时，使用此方式。Nodemailer 会在访问令牌过期时自动刷新，每次刷新都会触发 [`token` 事件](#update-notification)。

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    user: "user@example.com",
    clientId: "000000000000-xxx.apps.googleusercontent.com",
    clientSecret: "XxxxxXXxX0xxxxxxxx0XXxX0",
    refreshToken: "1/XXxXxsss-xxxXXXXXxXxx0XXXxxXXx0x00xxx",
    accessToken: "ya29.Xx_XX0xxxxx-xX0X0XxXXxXxXXXxX0x",
    expires: 1484314697598,
  },
});
```

</TabItem>
<TabItem value="2lo" label="Service account (2LO)">

在无需用户交互的服务器间发送中使用此方式。服务账户以 `user` 的身份操作，Nodemailer 按需生成令牌。

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    user: "user@example.com",
    serviceClient: "113600000000000000000",
    privateKey: "-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBg...",
    accessToken: "ya29.Xx_XX0xxxxx-xX0X0XxXXxXxXXXxX0x",
    expires: 1484314697598,
  },
});
```

</TabItem>
<TabItem value="per-message" label="Per-message auth">

如需通过一个传输器代表多个用户发送邮件，可用此方式。在传输配置中保留客户端凭据，每封邮件携带自己的用户和令牌。

```js
let transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 465,
  secure: true,
  auth: {
    type: "OAuth2",
    clientId: "000000000000-xxx.apps.googleusercontent.com",
    clientSecret: "XxxxxXXxX0xxxxxxxx0XXxX0",
  },
});

transporter.sendMail({
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "消息",
  text: "希望这封邮件能成功送达！",
  auth: {
    user: "user@example.com",
    refreshToken: "1/XXxXxsss-xxxXXXXXxXxx0XXXxxXXx0x00xxx",
    accessToken: "ya29.Xx_XX0xxxxx-xX0X0XxXXxXxXXXxX0x",
    expires: 1484314697598,
  },
});
```

</TabItem>
</Tabs>

:::info

每条邮件身份验证仅适用于非连接池传输。如果您使用的是[连接池传输](./pooled)（`pool: true` 创建），则无法在每条邮件覆盖身份验证。

:::

---

#### 故障排查 {#troubleshooting}

- **Gmail 返回“Invalid grant”或身份验证错误**：确保您的访问令牌是带有 `https://mail.google.com/` 权限范围请求的。使用其他权限的令牌无法用于 SMTP 访问。
- **“Access Not Configured” 错误**：请确认在 Google Cloud 控制台的 API 与服务中已启用 Gmail API。
- **令牌迅速过期**：访问令牌通常一小时后过期。如果您使用刷新令牌，Nodemailer 会自动续期。如果您直接提供令牌，请确保在过期前刷新令牌。

## 另请参阅

- [使用 Gmail](/guides/using-gmail)提供从头到尾的 Gmail 配置示例。
- [SMTP 传输](/smtp/)介绍了 OAuth2 使用的底层连接选项。
- [自定义认证](/smtp/customauth)介绍了如何处理 Nodemailer 尚未实现的认证机制。
- [常用服务](/smtp/well-known-services)列出了需要 OAuth2 的服务商预设。
- [错误参考](/errors)解释了 `EAUTH` 以及令牌被拒时的错误信息。

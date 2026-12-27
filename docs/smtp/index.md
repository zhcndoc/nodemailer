---
title: SMTP 传输
sidebar_position: 3
description: Nodemailer 中通过 SMTP 协议发送邮件的主要传输方式。
---

SMTP 是 Nodemailer 用于投递邮件的主要传输方式。SMTP（简单邮件传输协议）是邮件服务器之间通信的通用标准。几乎所有邮件投递服务商都支持通过 SMTP 发送，即使它们主推 API。API 可提供额外功能，但会增加对特定服务商的依赖。使用 SMTP 时，更新配置对象或连接 URL 即可切换服务商。

## 创建传输对象

要通过 SMTP 发送邮件，请调用 `nodemailer.createTransport()` 创建一个传输对象：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport(options[, defaults]);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport(options[, defaults]);
```

</TabItem>
</Tabs>

- **`options`** - 定义 SMTP 连接设置的对象（详见下文各节）。
- **`defaults`** - 可选对象，其属性会合并到您发送的每条 [消息](/message/) 中。适用于设置统一的 **from** 地址或其他重复使用的值。

也可以传入连接 URL。普通连接使用 **smtp:**，从一开始便使用 TLS 的连接（通常为 465 端口）用 **smtps:**。URL 也可作为配置对象中的 `url` 属性，此时其余选项会与从 URL 解析出的值合并。

```javascript
// Pooled connection via TLS
const transporter = nodemailer.createTransport(
  "smtps://username:password@smtp.example.com/?pool=true"
);
```

其他设置可通过 URL 查询参数传入。从 v11.3.1 开始，仅使用以下参数：

| 类别 | 参数 |
| ---- | ---- |
| 连接 | `service`、`name`、`localAddress`、`proxy`、`lmtp`、`connectionTimeout`、`greetingTimeout`、`socketTimeout`、`socketCloseTimeout`、`dnsTimeout`、`allowInternalNetworkInterfaces` |
| TLS 和身份认证 | `servername`、`ignoreTLS`、`requireTLS`、`opportunisticTLS`、`authMethod`、`forceAuth` |
| `tls.*` | `tls.rejectUnauthorized`、`tls.servername`、`tls.minVersion`、`tls.maxVersion`、`tls.ciphers`、`tls.ca`、`tls.cert`、`tls.key`、`tls.passphrase` 及其他接受简单值的 TLS 设置 |
| 连接池 | `pool`、`maxConnections`、`maxMessages`、`maxRequeues`、`rateLimit`、`rateDelta`、`idleTimeout` |
| 日志 | `logger`、`debug`、`transactionLog`、`component` |
| 邮件 | `disableFileAccess`、`disableUrlAccess`、`maxRecipients`、`attachDataUrls` |

其他选项必须在配置对象中设置，例如 `sendmail`、`streamTransport` 或 `dkim`。URL 无法选择其他传输方式。

参数要求数字时，如果提供的值不是数字，则会忽略该参数。

请用 `encodeURIComponent()` 转义用户名和密码中的特殊字符。密码中未转义的 `/`、`?` 或 `#` 会导致主机部分提前结束，使 Nodemailer 连接到另一个服务器：

```javascript
const url = `smtp://${encodeURIComponent(user)}:${encodeURIComponent(pass)}@smtp.example.com:587`;
```

从 v11.4.0 开始：

- 使用 465 端口的 `smtp://` 从连接开始就使用 TLS。如果服务器在该端口上要求明文连接，请添加 `?secure=false`。
- 如果 URL 只包含用户名，则使用配置对象中 `auth` 提供的密码。

将 `url` 属性与其他选项一起使用时，如果两者设定了同一选项，URL 中的设置优先，但不能削弱保护。如果配置对象启用了 `secure`、`requireTLS`、`disableFileAccess` 或 `disableUrlAccess`，或限制了 `maxRecipients`，URL 无法撤销这些设置。除了 `tls.servername`，`tls` 中的所有设置也遵循此规则。

### 选项值与警告 {#values-and-warnings}

从 v11.4.0 开始，无论布尔选项来自 URL 还是配置对象，其中的文本都会被解析为布尔值。因此可以直接传入环境变量的值。`"true"`、`"yes"`、`"on"` 和 `"1"` 表示 `true`，`"false"`、`"no"`、`"off"` 和 `"0"` 表示 `false`。此前，任何文本都视为 `true`。空文本表示未设置该选项。

如果有无法使用的设置，例如未知的 `service`、不含主机的 URL 或拼写有误的 URL 参数，Nodemailer 会向配置的 `logger` 发出警告。如果未配置日志记录器，则每个进程会通过 `process.emitWarning()` 打印一次，名称为 `NodemailerWarning`。警告不包含密码。

### 通用选项

| 名称           | 类型        | 默认值                              | 说明                                                                                                                                                                      |
| ------------ | --------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `host`         | `string`    | `"localhost"`                     | SMTP 服务器的主机名或 IP 地址。                                                                                                                                             |
| `port`         | `number`    | `587`（`secure: true` 时为 `465`） | 连接的端口号。                                                                                                                                                              |
| `secure` | `boolean` | `false`（465 端口自动设为 `true`） | 设为 `true` 时，连接一建立便使用 TLS。连接 465 端口时应设为 `true`。如果没有显式设置 `secure`，且 `port` 为 465，则自动采用 `true`。连接 587 或 25 端口时保留 `false`，由 STARTTLS 升级连接。 |
| `service`      | `string`    | --                              | 快速配置知名邮件服务，如 `"gmail"` 或 `"outlook"`。设置时，会用预定义的值覆盖 `host`、`port` 和 `secure`。详见 [知名服务列表](/smtp/well-known-services)。                   |
| `auth`         | `object`    | --                              | 身份认证凭据（见下面[认证](#authentication)部分）。                                                                                                                      |
| `authMethod` | `string` | 服务端列出的首个方法 | 首选 SASL 认证方法，常见值包括 `"PLAIN"`、`"LOGIN"` 和 `"CRAM-MD5"`。未设置时，使用服务器声明的第一个方法，必要时回退到 `"PLAIN"`。 |
| `customAuth` | `object` | — | 自定义 SASL 机制名称与处理函数的映射，参见[自定义认证](/smtp/customauth)。 |
| `url` | `string` | — | 连接 URL，语法与 `createTransport()` 的字符串参数相同。其他选项会与从 URL 解析出的值合并。 |

:::info
指定主机名时，Nodemailer 会在连接前进行 DNS 解析，必要时回退到系统解析器，系统也会查询 **/etc/hosts**。如果 `host` 使用 IP 地址，请同时将 `tls.servername` 设为服务器主机名，以便正确验证 TLS 证书。
:::

### TLS 选项

| 名称               | 类型      | 默认值 | 说明                                                                                                             |
| ---------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `secure` | `boolean` | `false`（465 端口自动设为 `true`） | 见上文的**常规选项**。 |
| `tls`              | `object`  | --     | 直接传入给 [Node.js 的 `TLSSocket`](https://nodejs.org/api/tls.html#class-tlstlssocket) 的额外选项。例如：`{ rejectUnauthorized: false }`，用于接受自签名证书。 |
| `tls.servername`   | `string`  | --     | 用于 TLS 证书验证的主机名。当 `host` 设置为 IP 地址时必需。也可以作为顶级选项 `servername` 设置（不在 `tls` 对象内）。                     |
| `ignoreTLS`        | `boolean` | `false` | 如果为 `true`，即使服务器支持 STARTTLS，Nodemailer 也不会使用，连接保持未加密状态。                                                  |
| `requireTLS`       | `boolean` | `false` | 如果为 `true`，Nodemailer 要求 STARTTLS 升级连接。如果服务器不支持，将发送失败并返回错误。                                            |

:::info
设置 **`secure: false`** 并不意味着邮件以明文发送。大多数现代 SMTP 服务器支持 [STARTTLS](https://datatracker.ietf.org/doc/html/rfc3207)，即连接建立后升级为加密连接。Nodemailer 会自动使用 STARTTLS，除非你明确设置了 `ignoreTLS: true` 禁用它。
:::

<a id="连接选项"></a>

### 连接选项 {#connection-options}

| 名称                      | 默认值              | 说明                                                                                                  |
| ------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `name` | 本地主机名 | 在 `EHLO`（或 `HELO`）问候消息中发送的主机名，供服务器识别客户端。若本机主机名是完全限定域名，则默认使用它，否则使用 `[127.0.0.1]`。 |
| `localAddress`            | --                  | 建立连接时绑定的本地网络接口，适用于具有多个网络接口的机器。                                          |
| `connectionTimeout` | 120000 毫秒 | 建立连接的总时限，单位为毫秒。涵盖 DNS 查询、代理握手、TCP 连接、TLS、服务器问候和 STARTTLS 升级。 |
| `greetingTimeout` | 30000 毫秒 | 等待服务器问候和 STARTTLS 握手的时限，单位为毫秒，以 `connectionTimeout` 的剩余时限为上限。 |
| `socketTimeout`           | 600000 毫秒         | 连接允许空闲的最长时间（毫秒），超时 Nodemailer 会关闭连接，默认 10 分钟。                           |
| `dnsTimeout` | 30000 毫秒 | DNS 查询的总时限，单位为毫秒。IPv4 和 IPv6 查询并行执行。 |
| `dnsTtl` | 300000 毫秒 | DNS 查询结果缓存 5 分钟。SMTP 传输目前无法配置此缓存时长。 |
| `lmtp`                    | `false`             | 如果为 `true`，使用 LMTP（本地邮件传输协议）代替 SMTP，通常用于本地邮件递送。                          |
| `opportunisticTLS` | `false` | 此选项会在 STARTTLS 升级失败时降级为未加密连接。如需强制使用 TLS，请保留默认值。 |
| `forceAuth`               | `false`             | 如果为 `true`，即使服务器未声明支持 AUTH，仍然尝试认证。部分配置错误的服务器需要此项。                 |
| `allowInternalNetworkInterfaces` | `false` | 为 `true` 时，Nodemailer 判断本机是否支持 IPv4 或 IPv6 查询，也会考虑内部回环网络接口。默认仅在本机存在该地址族的至少一个非内部接口时解析该地址族。此设置与离线或仅使用回环的环境有关。 |

### 调试选项

| 名称             | 类型                | 说明                                                                                                                          |
| ---------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `logger`         | `object` / `boolean` | 设置为 `true` 启用控制台日志，或传入兼容 [Bunyan](https://github.com/trentm/node-bunyan) 的日志实例以自定义日志。设置为 `false` 或不设置禁用日志。 |
| `debug` | `boolean` | 为 `true` 时，将记录原始 SMTP 命令、响应**及传输的邮件内容**。为 `false` 时，只记录高层事务事件。 |
| `transactionLog` | `boolean` | 为 `true` 时，与 `debug` 类似，会记录 SMTP 命令和响应，但省略邮件内容。开销更低，适合生产环境。 |
| `component`      | `string`            | 用于日志输出的组件名（例如 `'smtp-transport'`、`'smtp-pool'`），可以在多传输实例时区分日志来源。                               |

**自定义日志器**

如需使用 [Pino](https://github.com/pinojs/pino) 等日志库或其他自定义记录器，可将其包装为与 Nodemailer 兼容的日志对象。日志记录器应实现各级方法 `trace`、`debug`、`info`、`warn`、`error` 和 `fatal`。如果少了某一级方法，Nodemailer 会回退到其他可用方法。

```js
const smtpLogger = {};

// 为每个日志等级封装 Logger 方法
for (let level of ['trace', 'debug', 'info', 'warn', 'error', 'fatal']) {
    smtpLogger[level] = (data, message, ...args) => {
        if (args && args.length) {
            message = util.format(message, ...args);
        }
        data.msg = message;
        data.src = 'nodemailer';
        if (typeof pinoLogger[level] === 'function') {
            pinoLogger[level](data);
        } else {
            pinoLogger.debug(data);
        }
    };
}

nodemailer.createTransport({
    // ... 其它选项
    logger: smtpLogger
})
```

### 安全选项

这些选项限制 Nodemailer 处理附件和内容来源的方式：

| 名称                 | 类型      | 说明                                                                                      |
| ------------------- | --------- | ------------------------------------------------------------------------------------------------------------- |
| `disableFileAccess`  | `boolean` | 如果为 `true`，阻止 Nodemailer 从文件系统读取附件内容（例如路径 `/path/to/file.pdf`）。         |
| `disableUrlAccess`   | `boolean` | 如果为 `true`，阻止 Nodemailer 从 URL（如 `https://example.com/file.pdf`）获取附件内容。       |
| `maxRecipients` | `number` | 应用于此传输器发送的每封邮件的最大信封收件人数。默认值为 `100000`，设为 `0` 可取消上限。参见 [maxRecipients](/message/#security-options)。 |

### 连接池选项

连接池允许同时保持多个 SMTP 连接，用于更快地发送多个邮件。完整的连接池选项请见 [连接池 SMTP](/smtp/pooled)。最重要的选项是：

| 名称   | 类型      | 说明                                          |
| ------ | --------- | ------------------------------------------------------------------------------------------------ |
| `pool` | `boolean` | 如果为 `true`，启用连接池，多个邮件共享连接。 |

### 代理选项

您可以通过 HTTP 或 SOCKS 代理路由 SMTP 连接，详情见 [使用代理](/smtp/proxies)。

## 示例 {#examples}

### 1. 单连接

这是最简单的配置。每发送一封邮件都会建立一个新的 SMTP 连接。连接开始时为明文，如果服务器支持则自动通过 STARTTLS 升级为加密连接。

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // 明文启动，通过 STARTTLS 升级
  auth: {
    user: "username",
    pass: "password",
  },
});
```

### 2. 连接池模式

发送多封邮件时，为获得更好性能，使用连接池。连接被保持打开并复用，避免为每条邮件重新建立连接的开销。

```javascript
const transporter = nodemailer.createTransport({
  pool: true,
  host: "smtp.example.com",
  port: 465,
  secure: true, // 端口 465 需要从一开始使用 TLS
  auth: {
    user: "username",
    pass: "password",
  },
});
```

### 3. 允许自签名证书

在开发环境或内部网络中，可能需要连接使用自签名证书的服务器。通过 `rejectUnauthorized: false` 禁用证书验证。注意这会降低安全性，不应在生产环境使用。

```javascript
const transporter = nodemailer.createTransport({
  host: "my.smtp.host",
  port: 465,
  secure: true,
  auth: {
    user: "username",
    pass: "password",
  },
  tls: {
    // 允许自签名或无效证书
    rejectUnauthorized: false,
  },
});
```

## 认证 {#authentication}

大多数 SMTP 服务器在接受邮件之前需要身份认证。Nodemailer 支持多种认证方式。

如果完全省略 **auth** 对象，Nodemailer 会尝试不认证直接发送。这仅适用于允许匿名发送的服务器（通常是内部中继服务器）。

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
});
```

### 登录认证

最常见的认证方式使用用户名和密码。Nodemailer 自动选择服务器支持的认证机制，优先顺序为 PLAIN、LOGIN、CRAM-MD5。可通过 `authMethod` 指定方法。

```javascript
auth: {
  type: "login", // 可选，默认即为此
  user: "username",
  pass: "password",
}
```

### OAuth 2.0

对于支持 OAuth 2.0 的服务（如 Gmail 或 Outlook），您可以使用访问令牌替代密码认证，这更安全，因为无需存储密码。

```javascript
auth: {
  type: "oauth2",
  user: "user@example.com",
  accessToken: "generated_access_token",
  expires: 1484314697598, // 访问令牌过期时间（毫秒时间戳）
}
```

详见专门的 [OAuth 2.0 指南](/smtp/oauth2)，包含完整的设置步骤及自动刷新令牌的说明。如果需要使用 Nodemailer 原生不支持的认证协议，您也可以实现 [自定义认证处理器](/smtp/customauth)（参考 [NTLM 处理器示例](https://github.com/nodemailer/nodemailer-ntlm-auth)）。

## 验证配置

在发送第一封邮件之前，可以使用 **`transporter.verify()`** 方法测试 SMTP 配置是否正确。该方法尝试连接服务器并认证，但不会发送邮件。

```javascript
// 使用 async/await 语法
try {
  await transporter.verify();
  console.log("服务器已准备好接收邮件");
} catch (err) {
  console.error("验证失败", err);
}

// 使用回调方式
transporter.verify((error, success) => {
  if (error) {
    console.error(error);
  } else {
    console.log("服务器已准备好接收邮件");
  }
});
```

`verify()` 方法会测试 DNS 解析、TCP 连接、TLS 升级（如适用）和认证流程。但它**不**会验证服务器是否允许特定发件人地址发送邮件——这只能在实际发送邮件时根据服务器策略确定。

## 另请参阅

- [邮件配置](/message/)介绍了传给 `sendMail()` 的邮件对象。
- [常用服务](/smtp/well-known-services)介绍了如何按服务商名称省去主机和端口配置。
- [池化连接](/smtp/pooled)介绍了如何复用连接以支持大批量发送。
- [OAuth2](/smtp/oauth2)介绍了如何通过令牌替代密码进行认证。
- [错误参考](/errors)解释了各连接和认证错误。

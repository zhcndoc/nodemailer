---
title: 错误参考
sidebar_position: 9
description: Nodemailer 的错误代码、触发条件和处理方法。
---

本页面记录了 Nodemailer 及相关包可能产生的所有错误代码和错误类型。理解这些错误将帮助您诊断问题并在应用中实现恰当的错误处理。

## 错误对象结构

当 Nodemailer 遇到错误时，会创建一个带有附加属性的 Error 对象，以提供错误发生的上下文信息。

| 属性           | 类型       | 描述                                                                                              |
| -------------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `message`      | `string`   | 人类可读的错误描述。                                                                                 |
| `code`         | `string`   | 用于标识错误类型的错误代码（比如 `ECONNECTION` 或 `EAUTH`）。                                      |
| `command`      | `string`   | 出错时执行的 SMTP 命令（如 `CONN`、`AUTH LOGIN`）。                                                |
| `response`     | `string`   | SMTP 服务器返回的原始响应字符串（如果可用）。                                                        |
| `responseCode` | `number`   | SMTP 服务器返回的数字响应码（如认证失败时的 `535`）。                                              |
| `permanent` | `boolean` | 每个带 `responseCode` 的错误都根据响应类别设置此属性。服务器永久拒绝（除 `503` 外的 `5xx` 响应）时为 `true`。若同一封邮件以后可能被接受（`4xx`、`503` 或意外的 `2xx` 或 `3xx` 响应），则为 `false`。未收到服务器响应时不设置，参见[永久失败与暂时失败](#permanent-and-transient-failures)。 |
| `originalCode` | `string` | 被 Nodemailer 替换为自身错误代码的系统错误代码，例如 `ESOCKET` 错误原来的 `ECONNREFUSED`。 |
| `timeoutType` | `string` | `ETIMEDOUT` 错误中超时的等待阶段，可为 `CONNECT_TIMEOUT`、`GREETING_TIMEOUT`、`UPGRADE_TIMEOUT` 或 `SOCKET_TIMEOUT`。 |

示例错误对象：

```javascript
{
  message: 'Invalid login: 535 5.7.8 Authentication failed',
  code: 'EAUTH',
  command: 'AUTH PLAIN',
  response: '535 5.7.8 Authentication failed',
  responseCode: 535
}
```

## 错误代码

Nodemailer 使用特定错误代码来分类不同类型的失败。这些代码设置在 `error.code` 属性上。

### 快速参考

| 代码          | 分类          | 描述                               |
| ---- | -------- | ----------- |
| `ECONNECTION` | 连接          | 连接意外关闭                       |
| `ETIMEDOUT`   | 连接          | 连接或操作超时                     |
| `EDNS`        | 连接          | DNS 解析失败                      |
| `ESOCKET`     | 连接          | 套接字级别错误                    |
| `ETLS`        | TLS/安全       | TLS 握手或 STARTTLS 失败           |
| `EREQUIRETLS` | TLS/安全       | 不支持 REQUIRETLS（RFC 8689）     |
| `EAUTH`       | 认证          | 认证失败                         |
| `ENOAUTH`     | 认证          | 未提供认证                       |
| `EOAUTH2`     | 认证          | OAuth2 令牌错误                  |
| `EENVELOPE`   | 邮件信封       | 无效的邮件信封                   |
| `EMAXRECIPIENTS` | 信封 | 收件人数量超过 maxRecipients |
| `EMESSAGE`    | 消息          | 消息投递错误                    |
| `EABORT` | 邮件 | 发送已通过 `signal` 取消 |
| `EOTP` | 邮件 | `otp` 邮件属性无效 |
| `ESTREAM`     | 流            | 流处理错误                      |
| `EPROTOCOL`   | 协议          | SMTP 服务器响应无效             |
| `EMAXLIMIT`   | 连接池         | 连接池资源限制达到               |
| `ECONFIG`     | 配置          | 无效配置                      |
| `EPROXY`      | 代理          | 代理连接错误                   |
| `EFILEACCESS` | 内容          | 文件访问被拒绝                 |
| `EURLACCESS`  | 内容          | URL 访问被拒绝                 |
| `EFETCH`      | 内容          | HTTP 获取错误                  |
| `ESENDMAIL`   | 传输          | sendmail 命令错误              |
| `ESES`        | 传输          | AWS SES 错误                  |
| `ERR_ACCESS_DENIED` | 运行时 | 操作被 Node.js 权限模型拒绝 |

### 连接错误

#### ECONNECTION

发生了一般的连接错误。通常发生在：

- 无法建立与 SMTP 服务器的连接
- 连接在事务期间意外关闭
- 服务器终止了连接（响应码 421）
- 创建套接字失败，运行时的套接字错误则报告为 `ESOCKET`

**常见原因：**
- 主机名或端口配置错误
- 防火墙阻止连接
- 服务器宕机或无法访问
- 网络连接问题

**排查建议：**
- 验证传输配置中的 `host` 和 `port` 设置
- 检查网络是否允许指定端口的出站连接
- 使用 `telnet 主机名 端口` 测试基础连接
- 确保 SMTP 服务器正在运行并接受连接

#### ETIMEDOUT

操作超时。可能出现的场景有：

- 连接超时（`timeoutType: 'CONNECT_TIMEOUT'`）。从 DNS 查询、可能的代理握手到建立 TCP 和 TLS 连接，整个流程耗时超过了 `connectionTimeout`
- 问候超时（`timeoutType: 'GREETING_TIMEOUT'`）。服务器没能在 `greetingTimeout` 或 `connectionTimeout` 的剩余时限内发送问候消息
- 升级超时（`timeoutType: 'UPGRADE_TIMEOUT'`）。STARTTLS 握手超出了同样的时限
- 套接字超时（`timeoutType: 'SOCKET_TIMEOUT'`）。连接长时间没有活动

**默认超时值：**
- 连接超时：2 分钟（120000 毫秒）
- 问候超时：30 秒（30000 毫秒）
- 套接字超时：10 分钟（600000 毫秒）

**排查建议：**
- 如果网络缓慢，增加传输配置中的超时参数
- 检查服务器与 SMTP 服务器之间的网络延迟
- 验证 SMTP 服务器是否响应正常

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  connectionTimeout: 60000, // 1 分钟
  greetingTimeout: 30000,   // 30 秒
  socketTimeout: 300000,    // 5 分钟
});
```

#### EDNS

DNS 解析失败。主机名无法解析为 IP 地址。

**常见原因：**
- 主机名错误（域名拼写错误）
- DNS 服务器无法访问
- 域名不存在

**排查建议：**
- 确认主机名正确
- 测试 DNS 解析：`nslookup smtp.example.com`
- 检查 DNS 服务器配置

#### ESOCKET

发生低级别套接字错误。通常是 Node.js net 或 tls 模块传递的错误。

**常见原因：**
- 通信过程中网络中断
- 连接被对端重置（ECONNRESET）
- 管道断裂（EPIPE）

### TLS/SSL 错误

#### ETLS

发生 TLS 相关错误，可能是在：

- 建立 TLS 连接（用 `secure: true` 和端口 465）
- STARTTLS 升级（从未加密连接升级）
- TLS 证书验证

**常见原因：**
- TLS 证书无效或自签名
- 证书主机名不匹配
- TLS 版本不兼容
- STARTTLS 命令失败

**排查建议：**
- 在开发环境下对自签名证书使用 `tls: { rejectUnauthorized: false }`
- 确保服务器证书有效且未过期
- 使用 IP 连接时设置 `tls.servername`
- 检查服务器是否支持所用 TLS 版本

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  tls: {
    // 不因无效证书失败（仅限开发环境！）
    rejectUnauthorized: false,
    // 指定 SNI 的服务器名
    servername: "smtp.example.com",
  },
});
```

### 认证错误

#### EAUTH

认证失败。服务器拒绝了提供的凭据或认证方式。

**常见原因：**
- 用户名或密码错误
- 账户被锁定或禁用
- 服务器不支持的认证方式
- OAuth2 令牌无效或过期
- 启用了两步验证但未使用应用专用密码

**`command` 属性指出失败的认证步骤：**
- `AUTH LOGIN` - LOGIN 认证方式
- `AUTH PLAIN` - PLAIN 认证方式
- `AUTH CRAM-MD5` - CRAM-MD5 认证方式
- `AUTH XOAUTH2` - OAuth2 认证

**排查建议：**
- 检查用户名密码是否正确
- 对 Gmail，启用 2FA 时使用应用专用密码
- OAuth2 时确保访问令牌有效未过期
- 检查服务器是否支持所选认证方法

```javascript
// Gmail 使用应用专用密码示例
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: "your.email@gmail.com",
    pass: "your-16-char-app-password", // 非普通密码！
  },
});
```

#### ENOAUTH

服务器要求认证（且 `forceAuth` 选项开启），但未提供认证凭据。

**排查建议：**
- 在传输配置中添加 `auth` 对象
- 确保同时设置了 `user` 和 `pass` 属性

#### EOAUTH2

OAuth2 令牌生成或刷新时发生错误。

**常见原因：**
- 缺少必需配置（如服务账号需 `privateKey` 和 `user`）
- 刷新令牌无效或被撤销
- JWT 签名失败
- OAuth 服务器返回错误响应
- 服务器响应中无访问令牌

**排查建议：**
- 核实 OAuth2 凭据正确
- 检查刷新令牌是否有效
- 服务账号确保私钥格式正确
- 查看错误信息中的具体 OAuth 服务器错误详情

```javascript
// OAuth2 配置示例
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    type: "OAuth2",
    user: "your.email@gmail.com",
    clientId: "your-client-id",
    clientSecret: "your-client-secret",
    refreshToken: "your-refresh-token",
  },
});
```

### 信封错误

#### EENVELOPE

邮件信封无效。涉及 MAIL FROM 和 RCPT TO 命令。

**常见原因：**
- 无收件人（`to`、`cc` 和 `bcc` 都为空）
- 发件人[地址无效](/message/addresses#addresses-that-are-not-valid)
- 所有收件人地址均无效
- 服务器拒绝所有收件人
- 服务器拒绝发件人地址
- 已使用 SMTPUTF8，服务器仍拒绝国际化地址

**错误场景：**
- `No recipients defined` - 信封无有效收件人
- `Invalid sender` 表示 `from` 不是有效的地址，邮件不会发送
- `Invalid recipient` 表示某个收件人地址无效。错误记录在 `info.rejectedErrors` 中，邮件仍会发给其他收件人
- `Can't send mail - none of the recipients is a valid address` 表示提供了收件人，但没有可用的地址
- `Can't send mail - all recipients were rejected` - 所有收件人被服务器拒绝
- `Mail command failed` - 服务器拒绝发件人地址
- `Recipient command failed` - 服务器拒绝某个收件人地址
- `Data command failed` - 服务器拒绝 DATA 命令
- `Internationalized mailbox name not allowed` 表示对含 Unicode 的地址使用了 SMTPUTF8，但服务器仍拒绝该地址，发件人对应响应码 550，收件人对应 553

**排查建议：**
- 确保至少指定一个收件人
- 请检查错误消息中引用的值。地址后不能有多余文本，前面不能再接另一个地址，域名中不能有空格
- 查看服务器日志了解地址为何被拒绝
- 对于被拒绝的收件人，请检查错误的 `rejected` 和 `rejectedErrors` 数组，只有所有收件人都被拒绝时才会提供这两个数组。带 `command: 'API'` 的错误由 Nodemailer 在向服务器发送内容之前生成

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  if (err.code === 'EENVELOPE') {
    console.log('被拒绝的收件人:', err.rejected);
    console.log('拒绝详情:', err.rejectedErrors);
  }
}
```

#### EMAXRECIPIENTS

邮件的收件人数量超过了 `maxRecipients` 的限制，无效的地址也会计入。检查发生在信封生成后、邮件交给传输器之前，因此不会发送任何内容。

`to`、`cc` 和 `bcc` 中的收件人会合并去重后计数。默认上限为 `100000`，可在单封邮件或传输器上设置。`0` 表示取消限制。参见 [maxRecipients](/message/#security-options)。

**错误场景：**
- `Message has N recipients, which is over the M allowed by maxRecipients`

**排查建议：**
- 将收件人列表拆分成多封邮件，这也符合多数服务商的预期。RFC 5321 只要求服务器接受每封邮件最多 100 个收件人。
- 若确实需要发送给较多收件人，可提高 `maxRecipients`，或将其设为 `0` 取消限制。
- 如果数量超出预期，请检查同一地址是否出现在多个字段中，并留意 `bcc` 的收件人也会计入。

```javascript
try {
  await transporter.sendMail({ ...message, maxRecipients: 500 });
} catch (err) {
  if (err.code === 'EMAXRECIPIENTS') {
    console.error('Recipient list too large:', err.message);
  }
}
```

### 消息错误

#### EMESSAGE

消息内容无效或被服务器拒绝。

**常见原因：**
- 消息正文为空
- 消息大小超出服务器限制
- 服务器在 DATA 命令后拒绝消息
- 消息内容违规（如被垃圾邮件过滤）

**排查建议：**
- 确保消息有内容（text 或 html）
- 检查消息大小是否超出服务器 SIZE 限制
- 审查消息内容是否符合服务器策略

#### EOTP

邮件属性 [`otp`](/message/#header-options) 无法转换成 `OTP-Token` 邮件头。检查发生在生成邮件时，因此不会发送任何内容。

**错误场景：**
- `The otp code must be a non-empty string of printable ASCII characters`
- `The otp origin must be an absolute https URL`
- `The otp origin must be an https URL, or an http URL on a loopback host`

**排查建议：**
- 请用字符串传入验证码以保留前导零。
- 传入的来源应包含协议，且不应包含用户名或密码，例如 `https://example.com`，而非 `example.com`。
- `http:` 仅适用于在 `localhost` 或回环地址上进行本地开发。

#### EABORT

邮件选项中的 [`signal`](/guides/cancelling-a-send) 已中止，因此发送被取消。错误名为 `AbortError`，其 `cause` 是信号的 `reason`。此功能从 v10.5.0 开始提供。

**错误场景：**
- `Message sending aborted`

**排查建议：**
- 查看 `err.cause` 可了解信号中止的原因，例如 `AbortSignal.timeout()` 产生的 `TimeoutError`。
- 请勿自动重发邮件。如果在发送邮件数据或等待服务器最终响应时中止，服务器仍可能已接收邮件。重发可能会造成重复投递。

### 流错误

#### ESTREAM

读取消息流时发生错误。常见于用流传递消息内容或附件。

**常见原因：**
- 源流发生了错误
- Nodemailer 读取内容流前，该流已被读完或销毁。每个流只能用于一封邮件
- 内容流还未结束便被销毁
- 使用文件路径附件时文件不存在
- 获取 URL 内容时网络错误

**排查建议：**
- 确认文件路径存在且可读
- 在传递给 Nodemailer 前处理流错误
- 检查访问 URL 内容时的网络连接

### 协议错误

#### EPROTOCOL

服务器响应不符合预期 SMTP 协议格式。

**常见原因：**
- 无效的问候响应（未以 220 开头）
- HELO 响应无效，LMTP 对应 LHLO。EHLO 失败时会回退到 HELO，或产生 `ECONNECTION`
- 命令响应异常
- 目标非 SMTP 服务器

**排查建议：**
- 确认连接的是 SMTP 服务器（非 HTTP、IMAP 等）
- 检查端口号是否为 SMTP 端口
- 查看服务器日志排查协议问题

### 连接池专属错误

#### EMAXLIMIT

池中的连接达到 `maxMessages` 上限（默认为 100），以 `Resource exhausted` 消息关闭。连接池通常会自行处理，用新连接替换它。

**排查建议：**
- 如果连接回收过于频繁，可在连接池配置中提高 `maxMessages`

`Reached maximum number of retries after connection was closed` 失败由连接池选项 `maxRequeues` 控制，返回普通的 `Error`，不带错误代码。

### 配置错误

#### ECONFIG

传输配置无效或使用了弃用格式。

**常见原因：**
- 使用旧版 SES 配置格式（v7.0.0 之前）
- 传输参数错误
- 邮件选项 `signal` 不是 `AbortSignal`（`The signal option must be an AbortSignal`）

**排查建议：**
- 更新配置为当前 API 格式
- SES 使用 `@aws-sdk/client-sesv2` 取代旧版 SDK
- 查阅 Nodemailer 文档确认最新选项

### 代理错误

#### EPROXY

通过代理服务器连接时出错。

**常见原因：**
- 代理 URL 或配置错误
- 代理服务器返回错误响应
- SOCKS 代理未加载 `socks` 模块
- 代理协议未知

**排查建议：**
- 确认代理 URL 格式正确（例如 `http://proxy.example.com:3128`）
- SOCKS 代理需安装 `socks` 模块
- 检查代理服务器日志

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  proxy: "http://proxy.example.com:3128",
});
```

### 内容访问错误

#### EFILEACCESS

因为启用了 `disableFileAccess`，文件访问被拒绝。

**发生情况：**
- 当尝试使用文件路径作为附件内容时且 `disableFileAccess: true`
- 这是防止读取本地文件的安全特性

**排查建议：**
- 需要附件文件时，设置 `disableFileAccess: false`（默认值）
- 使用 Buffer 或流传递内容，避免用文件路径

```javascript
// 如果 disableFileAccess 为 true 会抛出 EFILEACCESS
const message = {
  attachments: [{ path: "/path/to/file.pdf" }],
};

// 安全的替代方案：直接使用内容
const message = {
  attachments: [{ content: fs.readFileSync("/path/to/file.pdf") }],
};
```

#### EURLACCESS

因为启用了 `disableUrlAccess`，URL 访问被拒绝。

**发生情况：**
- 尝试使用 URL 作为附件内容且 `disableUrlAccess: true`
- 这是防止获取远程内容的安全特性

**排查建议：**
- 需要基于 URL 的附件时，设置 `disableUrlAccess: false`（默认）
- 自行获取内容后以 Buffer 形式传入

```javascript
// 如果 disableUrlAccess 为 true 会抛出 EURLACCESS
const message = {
  attachments: [{ href: "https://example.com/file.pdf" }],
};
```

#### EFETCH

获取远程内容时 HTTP 请求失败。

**常见原因：**
- 请求 URL 时网络错误
- HTTP 请求超时，或响应超过 64 MB，参见[限制](/message/attachments#what-the-built-in-http-client-is-for)
- 服务器返回无效状态码
- 重定向超过 5 次，或重定向到非 HTTP(S) URL
- 自 v11.1.0 起，阻止从 `https:` 到 `http:` 的重定向
- 自 v11.0.2 起，阻止 OAuth2 令牌端点的所有重定向
- `https:` URL 的 TLS 证书验证失败，例如证书自签名、过期或主机名不匹配

**排查建议：**
- 确认 URL 可访问
- 检查网络连接情况
- 确保服务器返回成功状态码
- 如果内部主机使用私有 CA，请通过附件的 [`tls` 选项](/message/attachments#fetching-over-https)信任该 CA，并保持验证开启

错误带 `sourceUrl` 属性，标识失败的 URL。邮件有多个远程附件时，可据此定位问题。自 v11.1.0 起，此属性及错误消息会省略用户名、密码和查询字符串，以免凭据和签名 URL 写入日志。

### TLS 扩展错误

#### EREQUIRETLS

请求了 REQUIRETLS 扩展（RFC 8689），但服务器不支持。

**发生情况：**
- 消息选项中设置了 `requireTLSExtensionEnabled: true`
- SMTP 服务器未广播 REQUIRETLS 功能
- 连接未使用 TLS 加密（错误为 `REQUIRETLS can only be used over TLS connections (RFC 8689)`）。只有在已加密的连接上才能请求使用 REQUIRETLS

**排查建议：**
- 检查 SMTP 服务器是否支持 RFC 8689 REQUIRETLS
- 服务器不支持时移除 `requireTLSExtensionEnabled` 选项
- 需高安全交付时使用支持 REQUIRETLS 的服务器

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "安全消息",
  text: "此消息在整个传输过程中都需要 TLS",
  requireTLSExtensionEnabled: true, // 服务器支持时启用
};
```

### 传输特定错误

#### ESENDMAIL

sendmail 传输过程发生错误。

**常见原因：**
- Sendmail 进程以非零状态码退出，状态码 127 通常表示被调用的包装脚本找不到 sendmail
- 信封地址无效（以 `-` 开头，存在安全风险）
- 创建子进程时未返回进程句柄（`sendmail was not found`）。若找不到可执行文件，通常会返回 `spawn ... ENOENT` 系统错误，不带 `ESENDMAIL` 代码

**排查建议：**
- 确认 sendmail 已安装且在系统 PATH 中
- 检查 sendmail 路径配置
- 确保信封地址有效

```javascript
const transporter = nodemailer.createTransport({
  sendmail: true,
  path: "/usr/sbin/sendmail", // 如需，指定显式路径
});
```

#### ESES

为 AWS SES 传输错误保留。SES 传输直接传递 AWS SDK 返回的原始错误，应查阅 `err.name` 或 `err.Code` 中的 AWS 错误标识符，而不是 `err.code`。

### 运行时权限错误

#### ERR_ACCESS_DENIED

[Node.js 权限模型](/guides/node-permission-model)拒绝了操作。Nodemailer 保留 Node.js 设置的错误代码，不使用失败阶段对应的 `EDNS`、`ESOCKET`、`EFETCH` 或 `ESTREAM`，从而区分授权缺失和网络或文件故障。

**常见原因：**
- 在 Node.js 25 或更高版本上启用 `--permission` 时，进程未获 `--allow-net` 授权，但 Nodemailer 尝试连接 SMTP 服务器或请求 URL
- 通过 `path` 从文件加载附件或其他内容时，`--allow-fs-read` 未涵盖该文件
- 使用 sendmail 传输时没有 `--allow-child-process` 授权

**排查建议：**
- 查看 `err.message`，其中会说明缺少哪个授权选项
- 按照[权限模型指南](/guides/node-permission-model#permissions)为所用功能授予相应权限

Nodemailer 10.0.16 及更早版本使用失败阶段的错误代码，错误消息同样包含 `ERR_ACCESS_DENIED`。

## SMTP 响应代码

与 SMTP 服务器通信时，可能收到数字响应码。错误对象的 `responseCode` 属性包含该值。

### 成功码（2xx）

| 代码  | 含义                            |
| ---- | --------------------------------------------- |
| 220   | 服务就绪                       |
| 221   | 服务关闭传输通道               |
| 235   | 认证成功                      |
| 250   | 请求的邮件操作完成            |
| 251   | 用户非本地区域，将转发邮件    |
| 252   | 无法验证用户，但将接受消息    |
| 354   | 开始邮件输入                   |

### 临时失败码（4xx）

表示临时失败，稍后重试可能成功。

| 代码  | 含义                                          |
| ---- | ------------------------------------------------------ |
| 421   | 服务不可用，关闭传输通道                      |
| 450   | 请求的邮件操作未完成：邮箱不可用            |
| 451   | 请求操作中止：本地处理错误                    |
| 452   | 请求的操作未完成：存储空间不足                |
| 454   | 临时认证失败                                  |

### 永久失败码（5xx）

表示永久失败，必须做出更改才能成功。

| 代码  | 含义                                                             |
| ---- | -------------------------------------------------------------------------- |
| 500   | 语法错误，命令无法识别                                           |
| 501   | 参数或参数格式语法错误                                           |
| 502   | 命令未实现                                                     |
| 503   | 命令序列错误                                                    |
| 504   | 命令参数未实现                                                 |
| 530   | 需要认证                                                      |
| 535   | 认证凭据无效                                                  |
| 538   | 请求认证机制需要加密                                           |
| 550   | 请求的操作未完成：邮箱不可用（不存在或无权限）               |
| 551   | 用户非本地；请尝试转发                                         |
| 552   | 请求的邮件操作中止：超出存储配额                              |
| 553   | 请求操作未完成：邮箱名称不允许（语法无效）                   |
| 554   | 事务失败（或无 SMTP 服务）                                   |
| 555   | MAIL FROM/RCPT TO 参数不被识别                                |

## SES 传输错误

使用 Amazon SES 传输时，会原样传递 AWS SDK 的错误对象。通过 `err.name` 查询 AWS 错误标识符。AWS SDK v3 的错误没有自己的 `code` 属性，Nodemailer 会为其标记 `code: 'ESES'` 以便统一识别传输错误。原有的 `code` 会保留。常见 AWS 错误包括：

| 代码                   | 含义                               |
| ---------------------- | -------------------------------------------------- |
| `InvalidParameterValue`| API 请求参数无效                   |
| `MessageRejected`      | SES 拒绝消息（内容政策违规）      |

## Sendmail 传输错误

使用 sendmail 传输时，错误代码为 `ESENDMAIL`，错误由 sendmail 进程退出码生成：

| 退出码  | 错误信息                                           |
| --------- | ------------------------------------------------------- |
| 127     | 找不到 sendmail 命令，进程退出码为 127            |
| 其他    | sendmail 进程以代码 X 退出                         |

其它 sendmail 错误：
- `Can not send mail. Invalid envelope addresses.` - 地址以 `-` 开头（安全风险）
- `sendmail was not found` 表示启动子进程时未返回进程句柄。如果启动命令抛出错误，例如缺少可执行文件引发 `spawn ... ENOENT`，将原样传递系统错误，不加 `ESENDMAIL` 代码

## OAuth2 错误

使用 OAuth2 认证时报错，代码为 `EOAUTH2`。常见错误信息：

| 错误信息                                               | 原因                                                          |
| -------------------------------------------------- | -------------------------------------------------- |
| `Can't create new access token for user`               | 无刷新机制可用且令牌已过期                                     |
| `Can't generate token. Check your auth options`        | JWT 签名失败（服务账号）                                        |
| `Invalid authentication response`                      | OAuth 服务器返回无效响应                                        |
| `No access token`                                      | OAuth 服务器响应中无访问令牌                                    |
| `Options "privateKey" and "user" are required...`      | 服务账号缺少必需选项                                            |

服务器返回的 OAuth 错误响应符合 RFC 6749 格式，包含在错误消息中：
```
error: error_description (error_uri)
```

## 错误处理最佳实践

### 基本错误处理

```javascript
try {
  const info = await transporter.sendMail(message);
  console.log('消息已发送:', info.messageId);
} catch (err) {
  console.error('发送失败:', err.message);
  console.error('错误代码:', err.code);

  if (err.responseCode) {
    console.error('SMTP 响应:', err.responseCode, err.response);
  }
}
```

<a id="永久失败与暂时失败"></a>

### 永久失败与暂时失败 {#permanent-and-transient-failures}

无论服务器响应属于哪一类，都可能设置 `EENVELOPE`、`EMESSAGE` 或 `EAUTH`。灰名单在 `RCPT TO` 阶段返回的 `450` 与 `550 No such user` 可具有相同的错误代码。用 `err.permanent` 判断重试同一封邮件是否还有机会成功。按 RFC 5321，`5xx` 表示永久拒绝，`4xx` 表示暂时失败。`503`（命令顺序错误）也按暂时失败处理，因为它表示当前会话状态不正确，在新连接上仍可能接受同一封邮件。

仅在服务器作出响应时才会设置此属性。连接被拒绝、超时或缺少凭据等没有响应的错误不含 `permanent`，应根据 `err.code` 进行判断：

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  if (err.permanent === true) {
    // the server refused the message, do not retry it unchanged
  } else if (err.permanent === false) {
    // the server deferred the message, retry later
  } else {
    // no server reply, look at err.code
  }
}
```

`err.rejectedErrors` 和 `info.rejectedErrors` 的各个条目有各自的 `permanent` 值。如果所有收件人都被拒绝，但至少一名收件人仅被暂缓处理，整个错误会标记为暂时失败。

`nodemailer/lib/errors` 中的 `isPermanentResponseCode(code)` 也提供相同的判定规则。

### 处理特定错误类型

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  switch (err.code) {
    case 'ECONNECTION':
    case 'ETIMEDOUT':
    case 'EDNS':
    case 'ESOCKET':
      console.error('网络错误 - 稍后将重试');
      // 安排重试
      break;

    case 'EAUTH':
    case 'ENOAUTH':
      console.error('认证失败 - 请检查凭据');
      // 未解决凭据问题前不重试
      break;

    case 'EOAUTH2':
      console.error('OAuth2 错误 - 请检查令牌配置');
      // 刷新令牌或重新认证
      break;

    case 'EENVELOPE':
      console.error('收件人无效:', err.rejected);
      // 移除无效收件人并重试
      break;

    case 'EMESSAGE':
      console.error('消息被服务器拒绝');
      // 检查消息内容
      break;

    case 'ETLS':
    case 'EREQUIRETLS':
      console.error('TLS/安全错误');
      // 检查 TLS 配置
      break;

    case 'ECONFIG':
      console.error('配置错误');
      // 审查传输配置
      break;

    case 'ESENDMAIL':
      console.error('sendmail 错误');
      // 检查 sendmail 安装与配置
      break;

    default:
      console.error('意外错误:', err);
  }
}
```

### 发送前验证配置

使用 `transporter.verify()` 测试配置：

```javascript
try {
  await transporter.verify();
  console.log('服务器准备好接收邮件');
} catch (err) {
  console.error('配置错误:', err.message);
}
```

### 处理局部失败

当部分收件人被接受，部分被拒绝时：

```javascript
const info = await transporter.sendMail(message);

if (info.rejected && info.rejected.length > 0) {
  console.log('邮件已发送，但部分收件人被拒绝：');
  console.log('接受的收件人:', info.accepted);
  console.log('被拒绝的收件人:', info.rejected);

  if (info.rejectedErrors) {
    info.rejectedErrors.forEach(err => {
      console.log(`  ${err.recipient}: ${err.message}`);
    });
  }
}
```

## 另请参阅

- [SMTP 传输](/smtp/)介绍了多数连接错误涉及的连接、超时和 TLS 选项。
- [SMTP 信封](/smtp/envelope)说明了 `MAIL FROM` 和 `RCPT TO` 的构造方式，`EENVELOPE` 会报告这些阶段发生的问题。
- [池化连接](/smtp/pooled)介绍了连接池的限制和饱和时产生的错误。
- [OAuth2](/smtp/oauth2)介绍了刷新令牌，Gmail 和 Microsoft 365 的 `EAUTH` 通常出现在这一步。
- [投递状态通知](/message/dsn)介绍了如何请服务器报告投递结果。

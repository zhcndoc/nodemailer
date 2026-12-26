---
title: SMTP 服务器
sidebar_position: 1
description: 通过身份验证和消息处理，创建自定义 SMTP 和 LMTP 服务器实例。
---

可按需创建 SMTP 和 LMTP 服务器实例。_smtp-server_ 模块 **并非** [Haraka](https://haraka.github.io/) 那样的完整邮件服务器应用，而是方便 Node.js 应用添加自定义 SMTP 或 LMTP 监听器。它接替了已废弃的 [simplesmtp](https://www.npmjs.com/package/simplesmtp) 模块中的服务器部分。配套的 SMTP 客户端参见 [SMTP Connection](./smtp-connection)。此模块也可用于开发环境中[测试邮件功能](../guides/testing-with-ethereal)。

## 使用方法

### 1. 安装

```bash
npm install smtp-server --save
```

### 2. 在脚本中引入

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const { SMTPServer } = require("smtp-server");
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import { SMTPServer } from "smtp-server";
```

</TabItem>
</Tabs>

### 3. 创建服务器实例

```javascript
const server = new SMTPServer(options);
```

### 4. 开始监听

```javascript
server.listen(port[, host][, callback]);
```

### 5. 关闭服务器

```javascript
server.close(callback);
```

## 配置选项参考

| 选项                                                                       | 类型                | 默认值               | 说明                                                                                                                           |
| ---------------------------------------------------------------------------- | ------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **secure**                                                                   | `Boolean`           | `false`              | 以 TLS 模式启动服务器。如果为 `false`，仍可通过 `STARTTLS` 升级非 TLS 连接。                                                     |
| **name**                                                                     | `String`            | `os.hostname()`      | 服务器主机名，会在问候横幅中声明。                                                                                             |
| **banner**                                                                   | `String`            | -                    | 自定义问候信息，附加到客户端首次连接时发送的标准 ESMTP 横幅后面。                                                               |
| **heloResponse**                                                             | `String`            | `'%s Nice to meet you, %s'` | HELO/EHLO 响应的格式字符串。使用 `%s` 占位符：第一个为服务器名，第二个为客户端主机名。                                        |
| **size**                                                                     | `Number`            | `0`                  | 最大允许消息大小（字节）。`0` 表示无限制。                                                                                      |
| **hideSize**                                                                 | `Boolean`           | `false`              | 在 EHLO 响应中隐藏 SIZE 限制，但仍会内部跟踪 `stream.sizeExceeded`。                                                           |
| **authMethods** | `String[]` | `['LOGIN', 'PLAIN']` | 向客户端声明的认证机制。可按需加入 `'XOAUTH2'` 和 `'CRAM-MD5'`。 |
| **authOptional**                                                             | `Boolean`           | `false`              | 允许客户端不经过认证直接进行操作。为 `false` 时，发送邮件前必须通过认证。                                                     |
| **disabledCommands**                                                         | `String[]`          | -                    | 要禁用的 SMTP 命令，例如 `['AUTH']` 可完全禁用认证。                                                                           |
| **hideSTARTTLS / hidePIPELINING / hide8BITMIME / hideSMTPUTF8**              | `Boolean`           | `false`              | 在 EHLO 响应中隐藏指定的能力。                                                                                                   |
| **hideENHANCEDSTATUSCODES**                                                  | `Boolean`           | `true`               | 为 `true`（默认）时响应中不包含增强状态码 (RFC 2034/3463)，设置为 `false` 可启用。                                              |
| **hideDSN**                                                                  | `Boolean`           | `true`               | 为 `true`（默认）时隐藏 DSN（传递状态通知）能力，设置为 `false` 可启用 DSN 支持。                                                |
| **hideREQUIRETLS**                                                           | `Boolean`           | `true`               | 为 `true`（默认）时隐藏 REQUIRETLS 能力 (RFC 8689)，设置为 `false` 则广告 REQUIRETLS 支持。                                     |
| **allowInsecureAuth** | `Boolean` | `false` | 允许在未加密连接上认证，不建议在生产环境中启用。请同时检查 STARTTLS 设置。如果 STARTTLS 被 `hideSTARTTLS` 隐藏或被 `disabledCommands` 禁用，服务器仍允许在未加密连接上执行 AUTH。 |
| **disableReverseLookup**                                                     | `Boolean`           | `false`              | 跳过客户端 IP 地址的反向 DNS 查找。                                                                                             |
| **sniOptions**                                                               | `Map \| Object`     | -                    | 按 SNI 主机名键入的 TLS 选项，用于根据请求的主机名提供不同证书。                                                                 |
| **logger**                                                                   | `Boolean \| Object` | `false`              | 设置为 `true` 则记录到控制台，或提供一个兼容 Bunyan 的 logger 实例。                                                             |
| **maxClients**                                                               | `Number`            | `Infinity`           | 最大并发客户端连接数。                                                                                                           |
| **useProxy** | `Boolean \| String[]` | `false` | 要求 SMTP 会话前提供 HAProxy 的 [PROXY 协议](http://www.haproxy.org/download/1.5/doc/proxy-protocol.txt)标头。可设为 `true`，也可传入受信任的来源 IP 地址数组，`['*']` 代表任意来源。 |
| **useXClient / useXForward**                                                 | `Boolean`           | `false`              | 启用 Postfix 的 [XCLIENT](http://www.postfix.org/XCLIENT_README.html) 或 [XFORWARD](http://www.postfix.org/XFORWARD_README.html) 扩展。 |
| **lmtp**                                                                     | `Boolean`           | `false`              | 使用 LMTP（本地邮件传输协议）而非 SMTP。                                                                                         |
| **socketTimeout**                                                            | `Number`            | `60_000`             | 在断开空闲客户端连接前的毫秒数超时。                                                                                             |
| **closeTimeout**                                                             | `Number`            | `30_000`             | 调用 `close()` 时等待挂起连接完成的时间（毫秒）。                                                                                 |
| **onAuth / onConnect / onSecure / onMailFrom / onRcptTo / onData / onClose** | `Function`          | -                    | 生命周期回调处理函数（详见下文章节）。                                                                                            |
| **resolver**                                                                 | `Object`            | -                    | 具有 `.reverse()` 方法的自定义 DNS 解析器对象。默认为 Node.js 内置的 `dns` 模块。                                                |

您也可以传入 [`net.createServer`](https://nodejs.org/api/net.html#net_net_createserver_options_connectionlistener) 接受的任何选项。当 `secure` 为 `true` 时，还可以额外传入 [`tls.createServer`](https://nodejs.org/api/tls.html#tls_tls_createserver_options_secureconnectionlistener) 的选项。

---

## 自定义问候

### 初始连接横幅

`banner` 选项向初始连接响应（220 问候）添加自定义消息：

```javascript
const server = new SMTPServer({
  banner: "欢迎使用我们的邮件服务",
});
// 客户端看到: "220 hostname ESMTP 欢迎使用我们的邮件服务"
```

### HELO/EHLO 响应

`heloResponse` 选项自定义客户端发送 HELO 或 EHLO 后返回的问候。使用 `%s` 占位符填充动态值：

```javascript
const server = new SMTPServer({
  heloResponse: "%s 向 %s 打招呼",
});
// 客户端看到: "250 hostname 向 client.example.com 打招呼"
```

**占位符说明：**
- 第一个 `%s` 替换为服务器名（由 `name` 选项或 `os.hostname()` 提供）
- 第二个 `%s` 替换为客户端主机名（反向 DNS 查询结果或括号中的 IP 地址）

**示例：**

```javascript
// 默认行为（无需配置）
// "250 hostname Nice to meet you, client.example.com"

// 自定义正式问候
heloResponse: "欢迎访问 %s 邮件服务器"
// "250 欢迎访问 hostname 邮件服务器"

// 简单问候，无占位符
heloResponse: "你好"
// "250 你好"

// 使用两个占位符
heloResponse: "%s 向 %s 问好"
// "250 hostname 向 client.example.com 问好"
```

---

## TLS 与 STARTTLS

如果您启用了 TLS（`secure: true`）或希望保留 `STARTTLS` 的可用性（默认），应使用 `key`、`cert`，可选地加上 `ca` 选项提供有效证书。若无合适证书，_smtp-server_ 会为 `localhost` 使用自签名证书，大多数邮件客户端将拒绝该证书。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const fs = require("fs");
const server = new SMTPServer({
  secure: true,
  key: fs.readFileSync("private.key"),
  cert: fs.readFileSync("server.crt"),
});
server.listen(465);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import fs from "fs";
const server = new SMTPServer({
  secure: true,
  key: fs.readFileSync("private.key"),
  cert: fs.readFileSync("server.crt"),
});
server.listen(465);
```

</TabItem>
</Tabs>

---

## 错误处理

监听 `error` 事件处理服务器级错误：

```javascript
server.on("error", (err) => {
  console.error("SMTP 服务器错误:", err.message);
});
```

---

## 处理身份验证（`onAuth`）

当客户端尝试认证时会调用 `onAuth` 回调。您可以在这里验证凭证，决定接受或拒绝登录。

```javascript
const server = new SMTPServer({
  onAuth(auth, session, callback) {
    // auth.method contains the authentication method: 'PLAIN', 'LOGIN', 'XOAUTH2', or 'CRAM-MD5'
    // (when useXClient is enabled, it may also be 'XCLIENT' with password set to null)
    // Call callback(err) to reject, or callback(null, { user: ... }) to accept
  },
});
```

### 基于密码的认证（PLAIN / LOGIN）

```javascript
onAuth(auth, session, callback) {
  if (auth.username !== "alice" || auth.password !== "s3cr3t") {
    return callback(new Error("用户名或密码错误"));
  }
  callback(null, { user: auth.username });
}
```

### OAuth 2 认证（`XOAUTH2`）

```javascript
const server = new SMTPServer({
  authMethods: ["XOAUTH2"],
  onAuth(auth, session, callback) {
    if (auth.accessToken !== "ya29.a0Af...") {
      // 根据 RFC 6750 第 3 节返回 OAuth 错误响应
      return callback(null, {
        data: { status: "401", schemes: "bearer" },
      });
    }
    callback(null, { user: auth.username });
  },
});
```

### 质询响应认证（`CRAM-MD5`）

CRAM-MD5 不会提供可直接比较的明文密码。`auth` 对象会提供 `username`、`challenge`、`challengeResponse` 和 `validatePassword(password)`，不含 `password` 属性。用该用户的已知密码验证时，响应匹配则辅助方法返回 `true`：

```javascript
const server = new SMTPServer({
  authMethods: ["CRAM-MD5"],
  onAuth(auth, session, callback) {
    const expectedPassword = lookupPassword(auth.username);
    if (!expectedPassword || !auth.validatePassword(expectedPassword)) {
      return callback(new Error("Invalid username or password"));
    }
    callback(null, { user: auth.username });
  },
});
```

---

## 验证客户端连接（`onConnect` / `onClose`）

使用 `onConnect` 在处理任何 SMTP 命令之前接受或拒绝连接。用 `onClose` 在连接结束时执行清理工作。

```javascript
const server = new SMTPServer({
  onConnect(session, callback) {
    if (session.remoteAddress === "127.0.0.1") {
      return callback(new Error("拒绝本地连接"));
    }
    callback(); // 接受连接
  },
  onClose(session) {
    console.log(`来自 ${session.remoteAddress} 的连接已关闭`);
  },
});
```

---

## 验证 TLS 信息（`onSecure`）

`onSecure` 回调在 TLS 握手完成后调用（无论是初始安全连接还是 STARTTLS）。您可以用它来验证 TLS 特定信息，如 SNI 主机名。

```javascript
onSecure(socket, session, callback) {
  if (session.servername !== "mail.example.com") {
    return callback(new Error("SNI 不匹配"));
  }
  callback();
}
```

---

## 验证发件人（`onMailFrom`）

当客户端发出 `MAIL FROM` 命令时调用 `onMailFrom`。您可据此验证或拒绝发件人地址。

```javascript
onMailFrom(address, session, callback) {
  if (!address.address.endsWith("@example.com")) {
    // 通过给错误对象设置 responseCode，自定义响应码
    return callback(Object.assign(new Error("中继被拒绝"), { responseCode: 553 }));
  }
  callback();
}
```

---

## 验证收件人（`onRcptTo`）

`onRcptTo` 在每个 `RCPT TO` 命令时调用，用以验证或拒绝收件人地址。

```javascript
onRcptTo(address, session, callback) {
  if (address.address === "blackhole@example.com") {
    return callback(new Error("用户未知"));
  }
  callback();
}
```

---

## 处理来信内容（`onData`）

`onData` 回调收到一个包含邮件数据的可读流。SMTP 点转义已经解码，结束标记 `<CRLF>.<CRLF>` 已移除。邮件头和其他内容均保持原样。可使用 [MailParser](./mailparser) 解析收到的邮件。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
onData(stream, session, callback) {
  const fs = require("fs");
  const writeStream = fs.createWriteStream("/tmp/message.eml");
  stream.pipe(writeStream);
  stream.on("end", () => callback(null, "消息已排队"));
}
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
// with `import fs from "fs";` at the top of the module
onData(stream, session, callback) {
  const writeStream = fs.createWriteStream("/tmp/message.eml");
  stream.pipe(writeStream);
  stream.on("end", () => callback(null, "Message queued"));
}
```

</TabItem>
</Tabs>

:::note
_smtp-server_ 不会向消息添加 `Received:` 头。如果需要符合 RFC 5321，您必须自己添加此头。
:::

---

## 使用 SIZE 扩展

设置 `size` 选项向客户端声明最大允许消息大小。在 `onData` 处理器中检查 `stream.sizeExceeded` 来检测超额消息：

```javascript
const server = new SMTPServer({
  size: 1024 * 1024, // 1 MiB 限制
  onData(stream, session, callback) {
    stream.on("end", () => {
      if (stream.sizeExceeded) {
        const err = new Error("消息过大");
        err.responseCode = 552;
        return callback(err);
      }
      callback(null, "OK");
    });
    stream.resume(); // 消费流
  },
});
```

---

## 使用 LMTP

LMTP（本地邮件传输协议）要求对每个收件人单独回复。在 `onData` 回调中请返回与收件人数量对应的回复数组：

```javascript
const server = new SMTPServer({
  lmtp: true,
  onData(stream, session, callback) {
    stream.on("end", () => {
      // 按 session.envelope.rcptTo 顺序为每个收件人返回响应
      const replies = session.envelope.rcptTo.map((rcpt, index) =>
        index % 2 === 0
          ? `<${rcpt.address}> 接受`
          : new Error(`<${rcpt.address}> 拒绝`)
      );
      callback(null, replies);
    });
    stream.resume();
  },
});
```

---

## Session 对象

Session 对象包含当前连接信息，会传入所有回调处理函数。

| 属性              | 类型                              | 说明                                                                |
| --------------------- | --------------------------------- | ------------------------------------------------------------------------ |
| **id**            | `String`                          | 此连接的唯一标识符（随机生成）                                      |
| **remoteAddress**  | `String`                          | 客户端 IP 地址                                                      |
| **clientHostname** | `String`                          | 客户端反向 DNS 主机名（除非设置了 `disableReverseLookup`）          |
| **openingCommand** | `"HELO" \| "EHLO" \| "LHLO"`      | 客户端发送的问候命令                                                |
| **hostNameAppearsAs** | `String`                       | 客户端 HELO/EHLO/LHLO 中提供的主机名                                |
| **envelope**      | `Object`                          | 包含 `mailFrom`、`rcptTo` 及相关事务数据                            |
| **user**          | `any`                             | 通过 `onAuth` 回调成功验证后返回的用户信息                         |
| **transaction**   | `Number`                          | 事务计数器：第 1 条消息为 1，第 2 条为 2，依此类推                  |
| **transmissionType** | `"SMTP" \| "ESMTP" \| "ESMTPA" ...` | 适用于 `Received:` 头的传输类型字符串                              |

---

## Envelope 对象

`session.envelope` 对象包含当前邮件事务的特定数据：

```jsonc
{
  "mailFrom": {
    "address": "sender@example.com",
    "args": { "SIZE": "12345", "RET": "HDRS", "BODY": "8BITMIME", "SMTPUTF8": true, "REQUIRETLS": true }
  },
  "rcptTo": [
    {
      "address": "user1@example.com",
      "args": { "NOTIFY": "SUCCESS,FAILURE" },
      "dsn": { "notify": ["SUCCESS", "FAILURE"], "orcpt": "rfc822;user1@example.com" }
    }
  ],
  "bodyType": "8bitmime",
  "smtpUtf8": true,
  "requireTLS": true,
  "dsn": {
    "ret": "HDRS",
    "envid": "abc123"
  }
}
```

| 属性         | 类型       | 说明                                                             |
| ------------- | ---------- | ---------------------------------------------------------------- |
| **mailFrom** | `Object`   | 发件人地址对象（详见下方地址对象）。                              |
| **rcptTo**   | `Object[]` | 收件人地址对象数组。                                             |
| **bodyType** | `String`   | 消息体编码： `'7bit'`（默认）或 `'8bitmime'`（RFC 6152）。       |
| **smtpUtf8** | `Boolean`  | 如果客户端请求 UTF-8 支持（RFC 6531）则为 `true`。              |
| **requireTLS** | `Boolean` | 如果要求整个传输链必须使用 TLS（RFC 8689）则为 `true`。         |
| **dsn**      | `Object`   | MAIL FROM 命令的 DSN 参数（启用 DSN 时存在）。                   |

---

## 地址对象

`mailFrom` 和 `rcptTo` 中的每个条目都是如下结构的地址对象：

```jsonc
{
  "address": "user1@example.com",
  "args": {
    "NOTIFY": "SUCCESS,FAILURE"
  },
  "dsn": {
    "notify": ["SUCCESS", "FAILURE"],
    "orcpt": "rfc822;original@example.com"
  }
}
```

| 字段        | 说明                                                            |
| ----------- | -------------------------------------------------------- |
| **address** | 来自 `MAIL FROM:` 或 `RCPT TO:` 命令的邮件地址                  |
| **args**    | 其他 SMTP 参数（键均为大写）                                   |
| **dsn** | DSN 专用参数。仅当客户端提供 NOTIFY 或 ORCPT 参数时，才会出现在对应的 `rcptTo` 条目上。 |

### DSN 对象属性

MAIL FROM 的 `RET` 和 `ENVID` 参数存放在 `session.envelope.dsn` 的 `ret` 和 `envid` 属性中。RCPT TO 参数则存放在对应收件人的 `dsn` 对象中：

| 属性 | 位置 | 类型 | 说明 |
| ---------- | ----------------------- | ---------- | ------------------------------------------ |
| **ret** | `session.envelope.dsn` | `String` | 返回内容的类型，取 `'FULL'` 或 `'HDRS'`。 |
| **envid** | `session.envelope.dsn` | `String` | 信封标识符。 |
| **notify** | `rcptTo[i].dsn` | `String[]` | 触发收件人通知的条件。 |
| **orcpt** | `rcptTo[i].dsn` | `String` | 原始收件人地址。 |

---

## 增强状态代码 (RFC 2034/3463)

_smtp-server_ 支持 RFC 2034 和 RFC 3463 定义的增强状态代码。启用时，SMTP 响应会包含格式为 `X.Y.Z` 的三部分状态码：

```
250 2.1.0 已接受         <- 增强状态码：2.1.0
550 5.1.1 邮箱不可用    <- 增强状态码：5.1.1
```

### 启用增强状态代码

增强状态代码**默认禁用**。启用方式如下：

```javascript
const server = new SMTPServer({
  hideENHANCEDSTATUSCODES: false, // 启用增强状态代码
  onMailFrom(address, session, callback) {
    callback(); // 响应将包含增强码: "250 2.1.0 已接受"
  },
});
```

### 禁用增强状态代码

默认即禁用，您也可以显式禁用：

```javascript
const server = new SMTPServer({
  hideENHANCEDSTATUSCODES: true, // 显式禁用（默认）
  onMailFrom(address, session, callback) {
    callback(); // 响应: "250 已接受"（无增强码）
  },
});
```

### 增强状态代码参考

| 响应码 | 增强码  | 说明              |
| ------------- | ------------- | -------------------------- |
| `250`  | `2.0.0` | 普通成功          |
| `250`  | `2.1.0` | MAIL FROM 接受    |
| `250`  | `2.1.5` | RCPT TO 接受      |
| `250`  | `2.6.0` | 消息已接受        |
| `501`  | `5.5.4` | 参数语法错误      |
| `550`  | `5.1.1` | 邮箱不可用        |
| `552`  | `5.2.2` | 存储空间超限      |

---

## DSN（传递状态通知）支持

_smtp-server_ 支持 RFC 3461 定义的 DSN 参数，允许客户端请求传递状态通知。

**重要：** DSN 默认禁用。必须将 `hideDSN: false` 以启用 DSN 功能。

### DSN 参数

#### MAIL FROM 参数

- **`RET=FULL`** 或 **`RET=HDRS`** - 指定 DSN 报告返回完整消息还是仅返回头部
- **`ENVID=<envelope-id>`** - 用于跟踪的信封标识符

```javascript
// 客户端发送: MAIL FROM:<sender@example.com> RET=FULL ENVID=abc123
```

#### RCPT TO 参数

- **`NOTIFY=SUCCESS,FAILURE,DELAY,NEVER`** - 指定何时发送 DSN 通知
- **`ORCPT=<original-recipient>`** - 记录原始收件人地址用于跟踪

```javascript
// 客户端发送: RCPT TO:<user@example.com> NOTIFY=SUCCESS,FAILURE ORCPT=rfc822;user@example.com
```

### 访问 DSN 参数

DSN 参数可通过 session 和地址对象在回调处理函数中访问：

```javascript
const server = new SMTPServer({
  hideDSN: false, // Required to enable DSN
  onMailFrom(address, session, callback) {
    // Access DSN parameters from MAIL FROM
    const ret = session.envelope.dsn.ret; // 'FULL' or 'HDRS'
    const envid = session.envelope.dsn.envid; // Envelope ID

    console.log(`RET: ${ret}, ENVID: ${envid}`);
    callback();
  },

  onRcptTo(address, session, callback) {
    // Access DSN parameters from RCPT TO
    // address.dsn only exists when the client sent NOTIFY/ORCPT parameters
    const { notify, orcpt } = address.dsn || {};

    console.log(`NOTIFY: ${(notify || []).join(",")}, ORCPT: ${orcpt}`);
    callback();
  },
});
```

### DSN 参数验证

_smtp-server_ 会自动验证 DSN 参数：

- **`RET`** 必须是 `FULL` 或 `HDRS`
- **`NOTIFY`** 只能包含有效值：`SUCCESS`，`FAILURE`，`DELAY` 或 `NEVER`
- **`NOTIFY=NEVER`** 不能与其他值混用
- 无效参数会返回相应错误响应

### 完整 DSN 示例

```javascript
const server = new SMTPServer({
  hideDSN: false, // Required to enable DSN
  onMailFrom(address, session, callback) {
    const { ret, envid } = session.envelope.dsn;
    console.log(`Mail from ${address.address}, RET=${ret}, ENVID=${envid}`);
    callback();
  },

  onRcptTo(address, session, callback) {
    // address.dsn is undefined unless the client supplied NOTIFY/ORCPT
    const { notify, orcpt } = address.dsn || {};
    console.log(`Rcpt to ${address.address}, NOTIFY=${(notify || []).join(",")}, ORCPT=${orcpt}`);
    callback();
  },

  onData(stream, session, callback) {
    // Process message with DSN context
    const { dsn } = session.envelope;
    console.log(`Processing message with DSN: ${JSON.stringify(dsn)}`);

    stream.on("end", () => {
      callback(null, "Message accepted for delivery");
    });
    stream.resume();
  },
});
```

### 使用 Nodemailer 返回 DSN

上述参数决定 *是否* 发送报告以及发往 *何处*，报告本身要另行构建。投递状态通知是 [RFC 3464](https://www.rfc-editor.org/rfc/rfc3464) 定义的一种 `multipart/report` 邮件，其中包含 `message/delivery-status` 部分。Nodemailer 没有专用选项来构建这种结构，可自行生成报告正文，再将完整邮件交给 [`raw`](/message/custom-source)。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");
const crypto = require("crypto");

const transporter = nodemailer.createTransport({ host: "smtp.example.com", port: 587 });

function buildDsn({ from, to, reportingMta, envid, finalRecipient, action, status, diagnosticCode }) {
  const boundary = "dsn-" + crypto.randomBytes(12).toString("hex");
  return [
    `From: ${from}`,
    `To: ${to}`,
    "Subject: Delivery Status Notification",
    "Auto-Submitted: auto-generated",
    "MIME-Version: 1.0",
    `Content-Type: multipart/report; report-type=delivery-status; boundary="${boundary}"`,
    "",
    `--${boundary}`,
    "Content-Type: text/plain; charset=utf-8",
    "",
    `Delivery to ${finalRecipient} resulted in: ${action} (${status}).`,
    "",
    `--${boundary}`,
    "Content-Type: message/delivery-status",
    "",
    `Reporting-MTA: dns; ${reportingMta}`,
    ...(envid ? [`Original-Envelope-Id: ${envid}`] : []),
    `Arrival-Date: ${new Date().toUTCString()}`,
    "",
    `Final-Recipient: rfc822; ${finalRecipient}`,
    `Action: ${action}`,
    `Status: ${status}`,
    `Diagnostic-Code: ${diagnosticCode}`,
    "",
    `--${boundary}--`,
    "",
  ].join("\r\n");
}
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";
import crypto from "crypto";

const transporter = nodemailer.createTransport({ host: "smtp.example.com", port: 587 });

function buildDsn({ from, to, reportingMta, envid, finalRecipient, action, status, diagnosticCode }) {
  const boundary = "dsn-" + crypto.randomBytes(12).toString("hex");
  return [
    `From: ${from}`,
    `To: ${to}`,
    "Subject: Delivery Status Notification",
    "Auto-Submitted: auto-generated",
    "MIME-Version: 1.0",
    `Content-Type: multipart/report; report-type=delivery-status; boundary="${boundary}"`,
    "",
    `--${boundary}`,
    "Content-Type: text/plain; charset=utf-8",
    "",
    `Delivery to ${finalRecipient} resulted in: ${action} (${status}).`,
    "",
    `--${boundary}`,
    "Content-Type: message/delivery-status",
    "",
    `Reporting-MTA: dns; ${reportingMta}`,
    ...(envid ? [`Original-Envelope-Id: ${envid}`] : []),
    `Arrival-Date: ${new Date().toUTCString()}`,
    "",
    `Final-Recipient: rfc822; ${finalRecipient}`,
    `Action: ${action}`,
    `Status: ${status}`,
    `Diagnostic-Code: ${diagnosticCode}`,
    "",
    `--${boundary}--`,
    "",
  ].join("\r\n");
}
```

</TabItem>
</Tabs>

只有在发件人请求对应类别的报告时才发送。不要向空回退路径发送报告，以免两台服务器反复互发退信：

```javascript
async function reportDelivery(session, recipient) {
  const returnPath = session.envelope.mailFrom && session.envelope.mailFrom.address;
  const notify = (recipient.dsn && recipient.dsn.notify) || [];

  // an empty MAIL FROM is the null sender: it is already a bounce, so never reply to it
  if (!returnPath || !notify.includes("SUCCESS")) {
    return;
  }

  const raw = buildDsn({
    from: "postmaster@example.com",
    to: returnPath,
    reportingMta: "mail.example.com",
    envid: session.envelope.dsn.envid,
    finalRecipient: recipient.address,
    action: "delivered",
    status: "2.0.0",
    diagnosticCode: "smtp; 250 2.0.0 Message accepted for delivery",
  });

  // raw needs an explicit envelope, since Nodemailer does not parse one out of it
  await transporter.sendMail({
    envelope: { from: "postmaster@example.com", to: [returnPath] },
    raw,
  });
}
```

:::note
接收系统会解析 `Action` 和 `Status` 字段。请使用 [RFC 3463](https://www.rfc-editor.org/rfc/rfc3463) 的增强状态码。`2.x.x` 表示成功，`4.x.x` 表示暂时失败，对应 `Action: delayed`。`5.x.x` 表示永久失败，对应 `Action: failed`。
:::

---

## MAIL FROM 参数（BODY、SMTPUTF8、REQUIRETLS）

_smtp-server_ 支持几个符合 RFC 的 MAIL FROM 参数，允许客户端指定消息属性和传递要求。

### BODY 参数 (RFC 6152)

`BODY` 参数指定消息体编码类型：

- **`BODY=7BIT`** - 7 位 ASCII 编码（默认）
- **`BODY=8BITMIME`** - 支持包含非 ASCII 字符的 8 位 MIME 编码消息

```javascript
// 客户端发送: MAIL FROM:<sender@example.com> BODY=8BITMIME
```

所选体类型可通过 `session.envelope.bodyType` 访问：

```javascript
const server = new SMTPServer({
  onMailFrom(address, session, callback) {
    console.log(`消息体类型: ${session.envelope.bodyType}`); // '7bit' 或 '8bitmime'
    callback();
  },
});
```

**注意：** 未支持 `BINARYMIME`，因为它需要 `BDAT` 命令（RFC 3030），此命令未实现。

### SMTPUTF8 参数 (RFC 6531)

`SMTPUTF8` 参数表示客户端希望地址和头部使用 UTF-8 编码：

```javascript
// 客户端发送: MAIL FROM:<sender@example.com> SMTPUTF8
```

UTF-8 标志可通过 `session.envelope.smtpUtf8` 访问：

```javascript
const server = new SMTPServer({
  onMailFrom(address, session, callback) {
    if (session.envelope.smtpUtf8) {
      console.log("请求 UTF-8 支持");
    }
    callback();
  },
});
```

### REQUIRETLS 参数 (RFC 8689)

`REQUIRETLS` 参数表示客户端要求整个传输链使用 TLS 加密，而不仅仅是客户端到服务器的连接。这在传输敏感消息且禁止未加密传播时非常有用。

**注意：** 服务器默认隐藏 REQUIRETLS 能力。设为 `hideREQUIRETLS: false` 可在 EHLO 响应中声明支持。无论此选项如何设置，服务器都会在 TLS 连接上接受 `REQUIRETLS` 参数：

```javascript
const server = new SMTPServer({
  hideREQUIRETLS: false, // Advertise REQUIRETLS in EHLO
  onMailFrom(address, session, callback) {
    if (session.envelope.requireTLS) {
      console.log("TLS required for entire delivery chain");
      // Ensure downstream delivery also uses TLS
    }
    callback();
  },
});
```

**要求：**
- 只有当连接本身为 TLS（STARTTLS 后或初始化安全连接）时才广告 REQUIRETLS
- 客户端仅能在 TLS 连接上使用 REQUIRETLS
- 如果客户端未使用 TLS 仍请求 REQUIRETLS，服务器返回错误码 530

```javascript
// 客户端发送: MAIL FROM:<sender@example.com> REQUIRETLS
// 服务器设置: session.envelope.requireTLS === true
```

### 组合参数示例

所有 MAIL FROM 参数可在同一命令中一起使用：

```javascript
const server = new SMTPServer({
  hideREQUIRETLS: false, // 启用 REQUIRETLS
  onMailFrom(address, session, callback) {
    const { bodyType, smtpUtf8, requireTLS } = session.envelope;

    console.log(`
      消息体类型: ${bodyType}
      UTF-8: ${smtpUtf8}
      要求 TLS: ${requireTLS}
    `);

    // 验证要求
    if (requireTLS && !session.secure) {
      return callback(new Error("需要 TLS 但未建立"));
    }

    callback();
  },
});
```

```javascript
// 客户端发送: MAIL FROM:<sender@example.com> BODY=8BITMIME SMTPUTF8 REQUIRETLS
```

### 参数验证

_smtp-server_ 自动验证所有 MAIL FROM 参数：

- **BODY** 必须为 `7BIT` 或 `8BITMIME`（不区分大小写）
- **SMTPUTF8** 是标志型参数，不能带值
- **REQUIRETLS** 是标志型参数，不能带值
- **REQUIRETLS** 只能在 TLS 连接上使用

无效参数返回相应的错误码（501 参数语法错误，530 TLS 需求未满足）。

---

## 支持的命令和扩展

### 命令

- `EHLO` / `HELO` - 会话初始化
- `AUTH` - 认证（`LOGIN`，`PLAIN`，`XOAUTH2`*，`CRAM-MD5`*）
- `MAIL` / `RCPT` / `DATA` - 邮件事务命令
- `RSET` / `NOOP` / `QUIT` / `VRFY` - 会话管理
- `HELP` - 返回 RFC 5321 参考
- `STARTTLS` - 升级到 TLS 连接

\* `XOAUTH2` 和 `CRAM-MD5` 必须通过 `authMethods` 选项显式启用。

### 扩展

- `PIPELINING` - 允许命令流水线，提高性能
- `8BITMIME` (RFC 6152) - 支持 8 位 MIME 消息
- `SMTPUTF8` (RFC 6531) - 支持邮件地址和头部的 UTF-8
- `SIZE` - 声明消息大小和限制执行
- `DSN` (RFC 3461) - 传递状态通知（通过 `hideDSN: false` 启用）
- `ENHANCEDSTATUSCODES` (RFC 2034/3463) - 增强状态码（通过 `hideENHANCEDSTATUSCODES: false` 启用）
- `REQUIRETLS` (RFC 8689) - 要求链路 TLS（通过 `hideREQUIRETLS: false` 启用）

:::note
`CHUNKING` 扩展（BDAT 命令）**未实现**。
:::

---

## 许可证

[MIT-0](https://github.com/nodemailer/smtp-server/blob/master/LICENSE)

## 另请参阅

- [接收邮件](/guides/receiving-email)说明了服务器在入站流程中的位置。
- [MailParser](/extras/mailparser) 可解析此服务器传给应用的邮件流。
- [SMTP Connection](/extras/smtp-connection) 提供同一协议的客户端实现。
- [SMTP 信封](/smtp/envelope)从发送端说明了服务器接收到的信封。
- [额外模块](/extras/)列出了其余配套软件包。

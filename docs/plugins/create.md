---
title: 创建插件
sidebar_position: 1
description: 编写自定义插件以进行消息预处理、流转换或传输处理。
---

Nodemailer 在邮件发送流程中提供了三个扩展点，你可以在这些点附加[插件](./index.md)来定制行为：

1. **`compile`** - 在调用 `sendMail()` 后立即运行，之前 Nodemailer 会构建 MIME 树。此阶段可用来修改 `mail.data`（例如转换 HTML 内容、添加自定义头部，或设置默认值）。
2. **`stream`** - 在 MIME 树完全构建后但在消息字节流传输之前运行。此阶段可直接修改 `mail.message` 对象，或插入转换流来处理原始消息数据。
3. **传输（Transport）** - 最终阶段，原始消息流被发送到目的地。自定义[传输](/transports/)通过实现此阶段决定消息的实际发送方式。

---

## 附加 `compile` 和 `stream` 插件

要注册插件，调用传输器的 `use()` 方法：

```javascript
transporter.use(step, pluginFn);
```

| 参数         | 类型                    | 说明                                                              |
| ------------- | ---------------------- | ------------------------------------------------------------------ |
| `transporter` | `Object`                | 使用 `nodemailer.createTransport()` 创建的传输器实例             |
| `step`       | `String`                | 管道阶段： `'compile'` 或 `'stream'`                             |
| `pluginFn`   | `Function(mail, done)`  | 你的插件函数（见下文插件 API 部分）                              |

同一阶段可以注册多个插件，它们会按照添加顺序依次执行。

---

## 插件 API

所有插件函数，包括自定义传输的 `send` 方法，都接收两个参数：

1. **`mail`** - 一个包含当前处理消息信息的对象（详见下表）。
2. **`done`** 是回调。`compile` 和 `stream` 插件使用签名 `function(err)`，自定义传输的 `send` 方法则使用 `function(err, info)`。插件执行结束时，**必须**调用该回调。传入 `Error` 对象可终止发送，不传错误则继续处理。

### `mail` 对象

| 属性              | 可用阶段                       | 说明                                                                                                                        |
| ---------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `data` | `compile`、`stream`、**transport** | 传给 `sendMail()` 的邮件选项。它是浅拷贝，已经应用传输器的 `defaults`。 |
| `message` | `stream`、**transport** | 代表已构建邮件的 [`MimeNode`](https://github.com/nodemailer/nodemailer/blob/master/src/mime-node/index.ts) 实例，另请参阅 [MailComposer](/extras/mailcomposer/)。 |
| `resolveContent`  | `compile`，`stream`，**传输**  | 辅助方法，将 Nodemailer 内容对象（流、文件路径、URL 等）转换为 `String` 或 `Buffer`                                         |

### `mail.resolveContent(obj, key[, options][, callback])`

此方法可以将任意 [Nodemailer 内容类型](/message/attachments/)（文件路径、URL、流、Buffer、数据 URI 等）转换成普通的 `String` 或 `Buffer`，用于读取和处理不同来源的内容。

可选的 `options` 对象接受 `{ disableFileAccess, disableUrlAccess }`，用于处理不可信输入时禁止解析文件路径或 URL。

```javascript
mail.resolveContent(sourceObject, propertyName, (err, value) => {
  if (err) return done(err);
  // value 根据输入类型是 String 或 Buffer
});
```

省略回调则返回 Promise：

```javascript
transporter.use("compile", (mail, done) => {
  // the plugin still signals completion through done(), never by returning
  mail
    .resolveContent(mail.data, "html")
    .then((html) => {
      mail.data.html = html.toString().replace(/OLD/g, "NEW");
      done();
    })
    .catch(done);
});
```

:::note
Nodemailer 会忽略插件的返回值，插件返回的 Promise 不会被等待。`async` 插件函数仍需自行调用 `done()`，并处理 Promise 拒绝。
:::

:::note
如果需要解析的是流，流会被读取并原地替换为生成的 Buffer，因为流只能读取一次。
:::

#### 示例：记录最终的 HTML 字符串

```javascript
function plugin(mail, done) {
  mail.resolveContent(mail.data, "html", (err, html) => {
    if (err) return done(err);
    console.log("HTML 内容: %s", html.toString());
    done();
  });
}
```

---

## `compile` 插件

在 `compile` 阶段，只能访问 `mail.data`。MIME 树尚未构建，`mail.message` 仍为 `null`。可以直接修改 `mail.data`，处理完后调用 `done()`。给 `done(err)` 传入错误会中止 `sendMail()` 操作。

#### 示例：若缺少纯文本则从 HTML 生成

```javascript
transporter.use("compile", (mail, done) => {
  if (!mail.data.text && mail.data.html) {
    mail.data.text = mail.data.html.replace(/<[^>]*>/g, " ");
  }
  done();
});
```

---

## `stream` 插件

`stream` 插件在 MIME 树完全构建后但在任何字节发送给传输之前执行。此阶段你可以：

- 直接修改 `mail.message`（比如添加或修改头部）
- 使用 `mail.message.transform()` 将输出通过附加的转换流

:::note
此阶段修改 `mail.data` 通常**无效**，因为 MIME 树已用它构建完成。如自定义传输显式读取 `mail.data` 属性除外。
:::

### 示例：将发送流中所有制表符替换为空格

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const { Transform } = require("stream");

// Pass a factory function so every message gets a fresh Transform instance.
// A single stream instance cannot be reused once it has ended, so registering
// the same Transform object would break the second message sent through
// the transporter.
const createTabToSpace = () => {
  const tabToSpace = new Transform();

  tabToSpace._transform = function (chunk, _enc, cb) {
    for (let i = 0; i < chunk.length; ++i) {
      if (chunk[i] === 0x09) chunk[i] = 0x20; // 0x09 = TAB, 0x20 = space
    }
    this.push(chunk);
    cb();
  };

  return tabToSpace;
};

transporter.use("stream", (mail, done) => {
  mail.message.transform(createTabToSpace);
  done();
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import { Transform } from "stream";

// Pass a factory function so every message gets a fresh Transform instance.
// A single stream instance cannot be reused once it has ended, so registering
// the same Transform object would break the second message sent through
// the transporter.
const createTabToSpace = () => {
  const tabToSpace = new Transform();

  tabToSpace._transform = function (chunk, _enc, cb) {
    for (let i = 0; i < chunk.length; ++i) {
      if (chunk[i] === 0x09) chunk[i] = 0x20; // 0x09 = TAB, 0x20 = space
    }
    this.push(chunk);
    cb();
  };

  return tabToSpace;
};

transporter.use("stream", (mail, done) => {
  mail.message.transform(createTabToSpace);
  done();
});
```

</TabItem>
</Tabs>

### 示例：记录所有地址字段

```javascript
transporter.use("stream", (mail, done) => {
  const a = mail.message.getAddresses();
  console.log("From :", JSON.stringify(a.from));
  console.log("To   :", JSON.stringify(a.to));
  console.log("Cc   :", JSON.stringify(a.cc));
  console.log("Bcc  :", JSON.stringify(a.bcc));
  done();
});
```

---

### `mail.message.transform(transformStream)`

添加 [`stream.Transform`](https://nodejs.org/api/stream.html#class-streamtransform) 变换流，让原始邮件在到达传输器**之前**流经它。推荐传入返回变换流的函数，该函数会为每封邮件调用一次，每次创建新的流。

### `mail.message.processFunc(fn)`

注册签名为 `fn(inputStream) => outputStream` 的函数。它接收原始邮件流，并必须返回另一个流。它在 `transform()` 添加的所有变换流执行**之后**运行。Nodemailer 内部通过此机制实现 DKIM 签名。

### `mail.message.getAddresses()`

返回一个对象，包含解析后的 **From**、**Sender**、**Reply-To**、**To**、**Cc** 和 **Bcc** 头部邮件地址。每个属性是一个包含 `{ name, address }` 对象的**数组**。若消息中无该头部，则属性会被省略。

### `mail.message.getRefusedAddresses()`

返回传入但[不构成有效地址](/message/addresses#addresses-that-are-not-valid)的发件人和收件人，格式为 `{ from, to }`。当发件人地址有效时，`from` 为 `false`，`to` 是包含原始值的数组。`getEnvelope()` 的结果不会包含这些地址。

传输器无需处理这些地址。`stream` 插件运行完毕后，Nodemailer 会中止发送或自行将这些地址加到 `info.rejected` 中。

### `mail.message.encodeHeaderValue(key, value)`

按构建邮件时的方式编码邮件头值。地址邮件头（**From**、**Sender**、**To**、**Cc**、**Bcc**、**Reply-To**）的域名会转换为 Punycode，名称会编码。**Message-ID**、**In-Reply-To** 和 **References** 会加上尖括号。**Date** 邮件头的 `Date` 对象会被格式化。其他值含非 ASCII 字符或控制字符时进行 MIME 编码。值中的换行会替换为空格，字段名不区分大小写。

结果只包含单行的值。写入邮件前，请折叠 `key + ': ' + value`。

无需邮件对象也可以调用此方法，它是 `MimeNode` 类的静态方法。可选的 `textEncoding` 可设为 `'Q'`（默认）或 `'B'`：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const MimeNode = require("nodemailer/lib/mime-node");

MimeNode.encodeHeaderValue("To", [{ name: "Jõgeva Küla", address: "user@example.com" }]);
// '=?UTF-8?Q?J=C3=B5geva_K=C3=BCla?= <user@example.com>'

MimeNode.encodeHeaderValue("Subject", "Tere jõgeva", { textEncoding: "B" });
// '=?UTF-8?B?VGVyZSBqw7VnZXZh?='
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import MimeNode from "nodemailer/lib/mime-node";

MimeNode.encodeHeaderValue("To", [{ name: "Jõgeva Küla", address: "user@example.com" }]);
// '=?UTF-8?Q?J=C3=B5geva_K=C3=BCla?= <user@example.com>'

MimeNode.encodeHeaderValue("Subject", "Tere jõgeva", { textEncoding: "B" });
// '=?UTF-8?B?VGVyZSBqw7VnZXZh?='
```

</TabItem>
</Tabs>

---

## 编写自定义传输 {#transports}

传输是定义消息实际发送方式的对象。内置选项请参阅 [SMTP 传输](/smtp/) 和 [其他传输](/transports/)。要创建自定义传输，实现一个包含三个属性的对象：**`name`**、**`version`** 和一个 **`send(mail, done)`** 方法。将此对象传入 `nodemailer.createTransport()` 创建一个工作传输器。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

const transport = {
  name: require("./package.json").name, // e.g. "SMTP"
  version: require("./package.json").version, // e.g. "1.0.0"

  /**
   * Sends the message.
   * @param {Object} mail - The same `mail` object that plugins receive
   * @param {Function} done - Callback with signature `(err, info)`
   */
  send(mail, done) {
    const input = mail.message.createReadStream();
    const envelope = mail.message.getEnvelope();
    const messageId = mail.message.messageId();

    // For demonstration, we pipe the message to stdout
    input.pipe(process.stdout);
    input.on("end", () => {
      done(null, {
        envelope,
        messageId,
      });
    });
  },

  /**
   * Optional: Clean up resources when the transporter is closed.
   * Useful for closing long-lived connections (e.g., pooled SMTP).
   */
  close() {
    // Release resources here
  },

  /**
   * Optional: Report whether the transport is idle.
   * Used by connection pooling. Return `true` when the transport
   * has capacity to send more messages immediately.
   */
  isIdle() {
    return true;
  },

  /**
   * Optional: Back `transporter.verify()`. Check that the transport
   * is able to deliver messages (e.g. test the connection or credentials).
   */
  verify(callback) {
    callback(null, true);
  },
};

const transporter = nodemailer.createTransport(transport);

transporter.sendMail(
  {
    from: "sender@example.com",
    to: "receiver@example.com",
    subject: "Hello",
    text: "Hello world!",
  },
  console.log
);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";
import { readFileSync } from "fs";

// ESM has no require() for JSON, so read package.json relative to this module
const pkg = JSON.parse(readFileSync(new URL("./package.json", import.meta.url), "utf-8"));

const transport = {
  name: pkg.name, // e.g. "SMTP"
  version: pkg.version, // e.g. "1.0.0"

  /**
   * Sends the message.
   * @param {Object} mail - The same `mail` object that plugins receive
   * @param {Function} done - Callback with signature `(err, info)`
   */
  send(mail, done) {
    const input = mail.message.createReadStream();
    const envelope = mail.message.getEnvelope();
    const messageId = mail.message.messageId();

    // For demonstration, we pipe the message to stdout
    input.pipe(process.stdout);
    input.on("end", () => {
      done(null, {
        envelope,
        messageId,
      });
    });
  },

  /**
   * Optional: Clean up resources when the transporter is closed.
   * Useful for closing long-lived connections (e.g., pooled SMTP).
   */
  close() {
    // Release resources here
  },

  /**
   * Optional: Report whether the transport is idle.
   * Used by connection pooling. Return `true` when the transport
   * has capacity to send more messages immediately.
   */
  isIdle() {
    return true;
  },

  /**
   * Optional: Back `transporter.verify()`. Check that the transport
   * is able to deliver messages (e.g. test the connection or credentials).
   */
  verify(callback) {
    callback(null, true);
  },
};

const transporter = nodemailer.createTransport(transport);

transporter.sendMail(
  {
    from: "sender@example.com",
    to: "receiver@example.com",
    subject: "Hello",
    text: "Hello world!",
  },
  console.log
);
```

</TabItem>
</Tabs>

:::tip
基于 API 的传输器如需结构化数据，可以在 `send()` 内调用 `mail.normalize(callback)`。它会解析所有内容部分并返回 `(err, data)`，其中 `data` 包含信封、messageId、解析后的 `html` 和 `text`、附件及规范化的邮件头。内置 JSON、SES 和流传输均使用这个方法。

如果传输对象是 EventEmitter，传输器会重新发出其 `'error'` 和 `'idle'` 事件。池化传输通过这些事件通知调用方其就绪状态。
:::

### 取消发送

邮件带有 [`signal`](/guides/cancelling-a-send) 时，Nodemailer 只会在 `send()` 被调用前自行处理取消。随后传输器会忽略信号，照常投递。要取消已开始的发送，请在传输对象上设置 `supportsAbortSignal: true`，并在 `send()` 中处理 `mail.data.signal`。[取消发送指南](/guides/cancelling-a-send#custom-transports)列出了传输器需实现的行为。

---

## 总结

1. 选择最适合你需求的阶段（`compile`，`stream` 或自定义 **传输**）。
2. 编写接受 **`(mail, done)`** 参数的插件函数，并用 `transporter.use()` 注册，或者为自定义传输实现 `transport.send()`。
3. 插件执行完毕后**必须**调用 `done()`，传入 `Error` 则中止发送操作。

## 另请参阅

- [插件](/plugins/)介绍了编写插件前如何选择适合的阶段。
- [邮件配置](/message/)列出了 `mail.data` 中可用的字段。
- [Mailcomposer](/extras/mailcomposer) 负责构建 `mail.message`。
- [传输方式](/transports/)列出了可作为自定义传输参考的内置传输。
- [错误参考](/errors)列出了插件应报告的错误代码。

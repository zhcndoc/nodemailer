---
title: 插件
sidebar_position: 7
description: 在编译、流处理或传输阶段通过自定义逻辑扩展 Nodemailer。
---

Nodemailer 设计为**可扩展**的。你可以在邮件生命周期的三个明确定义的阶段注入自定义逻辑：

| 阶段 | 关键字 | 运行时机 | 常见用途 |
| ------------------ | ----------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| **预处理**         | `compile`   | 在创建邮件对象之后，但在生成 MIME 源之前                                         | 模板渲染，自动生成纯文本版本，地址验证                           |
| **处理**           | `stream`    | 编译 MIME 之后，准备发送邮件数据流时                                           | 内联图片，转换 HTML 内容                                        |
| **发送** | transport | 邮件已准备好投递时 | [SMTP](/smtp/)、[SES](/transports/ses)、SparkPost、自定义 HTTP API |

:::tip
如需插件兼容所有传输方式，请使用 _compile_ 或 _stream_ 插件。`transporter.use()` 只接受这两个关键字。传输阶段使用传给 `nodemailer.createTransport()` 的自定义传输对象，无需用 `use()` 注册。只有定义全新的投递机制时，才需要编写传输插件。
:::

## 编写插件

插件是一个接收 mail 对象和回调函数的函数。下面是一个示例，当只提供了 HTML 内容时，自动生成纯文本版本的邮件：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```js
module.exports = function myCompilePlugin(mail, callback) {
  // The mail object contains a `data` property with your message options
  // You can read and modify these properties before the message is compiled

  if (!mail.data.text && mail.data.html) {
    // Generate plain-text from HTML using the html-to-text package
    mail.data.text = require("html-to-text").htmlToText(mail.data.html);
  }

  // Always call the callback when done
  // Pass no arguments for success, or pass an Error to abort sending
  callback();
};
```

</TabItem>
<TabItem value="esm" label="ESM">

```js
import { htmlToText } from "html-to-text";

export default function myCompilePlugin(mail, callback) {
  // The mail object contains a `data` property with your message options
  // You can read and modify these properties before the message is compiled

  if (!mail.data.text && mail.data.html) {
    // Generate plain-text from HTML using the html-to-text package
    mail.data.text = htmlToText(mail.data.html);
  }

  // Always call the callback when done
  // Pass no arguments for success, or pass an Error to abort sending
  callback();
}
```

</TabItem>
</Tabs>

要使用该插件，请通过 `use()` 方法注册到传输实例上：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```js
const nodemailer = require("nodemailer");
const transport = nodemailer.createTransport({ sendmail: true });

// 注册一个 compile 插件 — 它会在 MIME 生成之前运行
transport.use("compile", require("./myCompilePlugin"));
```

</TabItem>
<TabItem value="esm" label="ESM">

```js
import nodemailer from "nodemailer";
import myCompilePlugin from "./myCompilePlugin.js";

const transport = nodemailer.createTransport({ sendmail: true });

// Register a compile plugin - it will run before MIME generation
transport.use("compile", myCompilePlugin);
```

</TabItem>
</Tabs>

### 错误处理

如果插件遇到问题，应阻止邮件发送，请传入一个 `Error` 对象给回调：

```js
callback(new Error("模板未找到"));
```

传入错误后，邮件将**不会**发送。该错误会通过 `sendMail()` 的回调或被拒绝的 Promise 返回给调用者。

## 公共插件

以下是一些常用的社区维护插件，可供使用：

- **express-handlebars** - 使用 Express 应用的视图目录渲染 Handlebars 模板。  
  [https://github.com/yads/nodemailer-express-handlebars](https://github.com/yads/nodemailer-express-handlebars)
- **inline-base64** - 自动将 HTML 中内联的 base64 图片转换为正确的 CID 附件。  
  [https://github.com/mixmaxhq/nodemailer-plugin-inline-base64](https://github.com/mixmaxhq/nodemailer-plugin-inline-base64)
- **html-to-text** - 仅提供 HTML 内容时，自动生成纯文本版本的邮件。  
  [https://github.com/andris9/nodemailer-html-to-text](https://github.com/andris9/nodemailer-html-to-text)

还想找其他插件？试试 [在 npm 搜索 "nodemailer plugin"](https://www.npmjs.com/search?q=keywords:nodemailer%20plugin)。

---

需要更多控制？参见 **[创建插件](/plugins/create)**，了解插件 API 的详细指南。

## 另请参阅

- [创建插件](/plugins/create)提供各阶段的 API 和完整示例。
- [DKIM](/dkim/) 是 Nodemailer 内置的流阶段变换。
- [邮件配置](/message/)说明了编译阶段插件所处理的邮件数据。
- [传输方式](/transports/)列出了可以和自定义传输并列使用的内置传输。
- [Mailcomposer](/extras/mailcomposer) 构建插件所读取的 MIME 输出。

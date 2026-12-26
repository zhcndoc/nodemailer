---
title: 列表头部
sidebar_position: 7
description: 为邮件列表功能添加 RFC 2369 的 List-* 头部，例如退订链接。
---

邮件列表使用特殊的 [RFC 2369](https://www.rfc-editor.org/rfc/rfc2369) **`List-*` 头部**（如 `List-Help`、`List-Unsubscribe` 等）来帮助邮件客户端显示“退订”按钮等有用操作。你可以使用 Nodemailer 的 **`list`** 选项以简单声明式的方式定义这些头部，而不必手动通过 [自定义头部](./custom-headers) 选项构造它们。

## 工作原理

在 `transporter.sendMail()` 调用中添加一个 `list` 对象。该对象中的每个属性名对应一个 `List-*` 头部。属性名不区分大小写，例如 `help` 会生成 `List-Help` 头部，`unsubscribe` 会生成 `List-Unsubscribe`，等等。

### 值的格式

| 值类型                            | 结果                                                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `string` 或 `URL` | 单个 URL。Nodemailer 会将其包在尖括号（`<...>`）中，并在需要时补充 `mailto:` 或 `http://`。 |
| `{ url, comment }`                | 带有可选人类可读注释的 URL，注释会显示在 URL 后面。                                                    |
| `Array< string \| { url, comment } >` | 在同一个邮件头中用逗号分隔的多个 URL。将首选地址放在最前。 |

同一封邮件中，每个 `List-*` 邮件头只能出现一次，Nodemailer 不会重复发送同名字段。`list` 中的值会替换 [`headers`](./custom-headers) 选项中同名的邮件头。

:::note v11.3.0 中的变更
v11.3.0 之前，数组中的每个条目都会生成单独的邮件头，只有嵌套数组（`[[a, b]]`）才能将多个 URL 放在同一邮件头内。现在两种形式都生成同一个邮件头。
:::

:::tip URL 处理
Nodemailer 会自动格式化 URL：
- 像 `admin@example.com` 这样的邮箱地址会变成 `<mailto:admin@example.com>`
- 带协议的 URL 会用尖括号包起来。支持任意 `scheme://` 形式的 URL，以及 `mailto:`、`tel:`、`sms:`、`sip:`、`sips:`、`xmpp:` 和 `news:`
- 其他字符串，包括 `ftp.example.com` 之类的纯主机名，会被视为域名并补上 `http://` 前缀
- 空格会转换为 `%20`，非 ASCII 域名会转换为 Punycode，其他非 ASCII 字符会进行百分号编码
- 也接受已经写成邮件头形式的字符串，例如 `<https://example.com/u>, <mailto:u@example.com>`

较长或含非 ASCII 字符的注释会自动编码，以保持邮件兼容性。
:::

### 一键退订

Gmail、Yahoo 等大型邮箱服务商要求批量发件人支持一键退订（[RFC 8058](https://www.rfc-editor.org/rfc/rfc8058)）。将 `unsubscribePost` 设为 `true` 可添加所需的邮件头：

```javascript
list: {
  // List-Unsubscribe: <https://example.com/unsubscribe?id=123>, <mailto:unsubscribe@example.com>
  unsubscribe: ["https://example.com/unsubscribe?id=123", "unsubscribe@example.com"],

  // List-Unsubscribe-Post: List-Unsubscribe=One-Click
  unsubscribePost: true,
}
```

Nodemailer 只负责添加邮件头。要让一键退订生效，还需满足以下条件：

- `unsubscribe` 必须包含可辨别收件人和邮件列表的 `https:` URL
- 向该 URL 发送 `POST` 请求时必须能够为收件人退订，无需登录、打开确认页面或重定向
- 邮件必须有有效的 [DKIM](/dkim/) 签名，且涵盖一键退订所需的两个邮件头。Nodemailer 的 DKIM 签名器默认包含它们

`unsubscribePost` 键需要 Nodemailer 11.3.0 或更高版本。在旧版中，可通过[自定义邮件头](./custom-headers)设置 `List-Unsubscribe-Post`。

### 不允许发帖的列表

对于订阅者不能发帖的公告列表，可将 `post` 设为 `NO`（需要 Nodemailer 11.3.0 或更高版本）：

```javascript
list: {
  // List-Post: NO (posting not allowed on this list)
  post: { url: "NO", comment: "posting not allowed on this list" },
}
```

### `List-ID` 的独立格式

[RFC 2919](https://www.rfc-editor.org/rfc/rfc2919) 为 `List-ID` 定义了单独的语法。可选的带引号短语后接尖括号包裹的纯列表标识符。其他 `List-*` 邮件头则使用 URL 和括号注释。为匹配此格式，Nodemailer 会专门处理 `id`，移除协议，并将注释移到标识符之前：

```javascript
list: {
  // List-ID: "My List" <list.example.com>
  id: { url: "list.example.com", comment: "My List" },
}
```

| 输入 | 生成的邮件头 |
| -------------------------------------------------- | -------------------------------------- |
| `id: 'list.example.com'`                            | `List-ID: <list.example.com>`          |
| `id: { url: 'list.example.com', comment: 'My List' }` | `List-ID: "My List" <list.example.com>` |
| `id: { url: 'http://list.example.com' }`            | `List-ID: <list.example.com>`          |
| `id: 'My List <list.example.com>'`                  | `List-ID: "My List" <list.example.com>` |

一封邮件只有一个列表标识符。如果 `id` 是数组，只使用第一项，忽略其余值。

对于其他键，相同输入会保留协议，并在括号中附上注释，例如 `List-Unsubscribe: <http://list.example.com> (My List)`。

## 完整示例

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// 1. Create a transport (replace with your configuration)
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  auth: {
    user: "username",
    pass: "password",
  },
});

// 2. Send a message with various List-* headers
async function sendListMessage() {
  await transporter.sendMail({
    from: "sender@example.com",
    to: "recipient@example.com",
    subject: "List Message",
    text: "I hope no one unsubscribes from this list!",
    list: {
      // List-Help: <mailto:admin@example.com?subject=help>
      help: "admin@example.com?subject=help",

      // List-Unsubscribe: <http://example.com> (Comment)
      unsubscribe: {
        url: "http://example.com",
        comment: "Comment",
      },

      // Several URLs in a single List-Subscribe header:
      // List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
      subscribe: [
        "admin@example.com?subject=subscribe",
        {
          url: "http://example.com",
          comment: "Subscribe",
        },
      ],

      // List-Post: <mailto:admin@example.com?subject=post> (Post)
      post: {
        url: "admin@example.com?subject=post",
        comment: "Post",
      },
    },
  });

  console.log("List message sent");
}

sendListMessage().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// 1. Create a transport (replace with your configuration)
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  auth: {
    user: "username",
    pass: "password",
  },
});

// 2. Send a message with various List-* headers
async function sendListMessage() {
  await transporter.sendMail({
    from: "sender@example.com",
    to: "recipient@example.com",
    subject: "List Message",
    text: "I hope no one unsubscribes from this list!",
    list: {
      // List-Help: <mailto:admin@example.com?subject=help>
      help: "admin@example.com?subject=help",

      // List-Unsubscribe: <http://example.com> (Comment)
      unsubscribe: {
        url: "http://example.com",
        comment: "Comment",
      },

      // Several URLs in a single List-Subscribe header:
      // List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
      subscribe: [
        "admin@example.com?subject=subscribe",
        {
          url: "http://example.com",
          comment: "Subscribe",
        },
      ],

      // List-Post: <mailto:admin@example.com?subject=post> (Post)
      post: {
        url: "admin@example.com?subject=post",
        comment: "Post",
      },
    },
  });

  console.log("List message sent");
}

sendListMessage().catch(console.error);
```

</TabItem>
</Tabs>

### 生成的头部

上述示例生成的邮件头部如下：

```txt
List-Help: <mailto:admin@example.com?subject=help>
List-Unsubscribe: <http://example.com> (Comment)
List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
List-Post: <mailto:admin@example.com?subject=post> (Post)
```

生成的邮件中较长的邮件头可能被折叠到续行上，其含义保持不变。

## 另请参阅

- [自定义邮件头](/message/custom-headers)可用于设置 `list` 不涵盖的邮件头。
- [邮件配置](/message/)介绍了 `list` 在邮件字段中的位置。
- [地址](/message/addresses)介绍了这些邮件头接受的地址形式。
- [DKIM](/dkim/)介绍了如何对邮件列表添加的邮件头签名。
- [投递状态通知](/message/dsn)介绍了列表邮件的退信处理。

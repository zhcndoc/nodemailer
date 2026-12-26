---
title: 地址对象
sidebar_position: 1
description: 电子邮件地址格式 - 纯字符串、带显示名称的格式化地址，或对象表示法。
---

Nodemailer 支持 **三种可互换的地址格式**。你可以在任意地址字段中使用这些格式中的任意一种（或混合使用），包括 `from`、`to`、`cc`、`bcc`、`replyTo` 和 `sender`。有关消息字段的完整列表，请参见 [消息配置](./index.md)。

## 1. 纯电子邮件地址

最简单的格式就是直接使用电子邮件地址字符串：

```javascript
"foobar@example.com"
```

---

## 2. 格式化地址（显示名称 + 邮箱）

要同时包含显示名称和电子邮件地址，可使用标准的邮箱格式，带尖括号。Nodemailer 完全支持显示名称中的 Unicode 字符：

```javascript
"Ноде Майлер <foobar@example.com>"
```

:::tip 处理逗号及特殊字符
由于地址字段用逗号分隔多个收件人，显示名称中包含逗号（或其他特殊字符如分号）时，必须用双引号将其括起来：

```javascript
'"Майлер, Ноде" <foobar@example.com>'
```

如果显示名称包含逗号，加引号是可靠的做法。Nodemailer 会尝试重新合并被未加引号的逗号拆开的显示名称，但只有在名称片段之后紧跟尖括号包裹的地址时才有效。因此，有逗号或分号的名称应始终加引号。
:::

---

## 3. 地址对象

最可靠的方式是传递一个包含 `name` 和 `address` 属性的纯 JavaScript 对象。这样可以让 Nodemailer 自动处理所有转义和格式化，无需你担心特殊字符：

```javascript
{
  name: "Майлер, Ноде",
  address: "foobar@example.com"
}
```

`name` 可选。`address` 必须是纯邮件地址，解析器不会在其中搜索其他内容，因此 `{ address: "Name <foobar@example.com>" }` 无效。

地址来自用户时，请使用此对象形式。无论值包含什么，它最多表示一个收件人。

---

## 混合格式及使用数组

每个地址字段都支持以下任意输入类型：

- **单个地址**（以上三种格式中的任意一种）
- **以逗号分隔的字符串**，包含多个地址
- **地址数组**（数组中的每个元素可以是任意格式）
- **混合数组**，同时包含逗号分隔的字符串和地址对象

这种灵活性使你能根据应用需求，自由组织地址数据。

```javascript
const message = {
  // 单个格式化的地址字符串
  from: '"Example Sender" <sender@example.com>',

  // 多个收件人的逗号分隔字符串
  to: 'foobar@example.com, "Ноде Майлер" <bar@example.com>, "Name, User" <baz@example.com>',

  // 地址字符串数组
  cc: [
    "first@example.com",
    '"Ноде Майлер" <second@example.com>',
    '"Name, User" <third@example.com>'
  ],

  // 混合数组：字符串和地址对象混合
  bcc: [
    "hidden@example.com",
    {
      name: "Майлер, Ноде",
      address: "another@example.com"
    }
  ]
};
```

---

<a id="无效地址"></a>

## 无效地址 {#addresses-that-are-not-valid}

自 v11 起，整个值必须**完整符合**邮件地址语法。Nodemailer 不会从不符合规则的值中提取看似邮箱的片段，因为不同程序可能从中解析出不同的地址。

如果值无效：

- **某个收件人**会被跳过，并列在 `info.rejected` 和 `info.rejectedErrors` 中。邮件会发送给其他收件人。
- **所有收件人**均无效时，发送会以 [`EENVELOPE`](/errors#eenvelope) 错误失败。
- **发件人**无效时，发送会以 `EENVELOPE` 错误失败。

| 无效格式 | 原因 |
| ------------------------------------- | ---------------------------------------------------- |
| `john@example.com John` | 地址后有多余文字，名称应写在地址前面 |
| `<john@example.com> John` | 地址后有多余文字 |
| 同一个值包含两个不同的地址 | 无法唯一确定地址。若其中一个是显示名称，请给名称加引号 |
| `john@example.com@example.net` | 有多个未加引号的 `@` |
| `"john@example.com"` | 被引号括起来的字符串是名称，不是地址 |
| `John <john@exam ple.com>` | 域名中有空格 |
| `john@example.com (work` | 注释没有闭合 |

如果域名明确，以下轻微错误仍可接受。名称后没有尖括号（`John john@example.com`）、末尾缺少 `>`、收件人用 `;` 分隔、名称中的逗号未加引号，或域名以句点结尾。

<a id="检查用户输入的地址"></a>

### 检查用户输入的地址 {#checking-addresses-from-user-input}

如果应用只允许特定域名，请**先解析值，再检查解析结果**。名称或注释可以包含任意文本，包括看起来像允许地址的字符串，因此应避免直接检查用户传入的字符串。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const addressparser = require("nodemailer/lib/addressparser");

function getAllowedAddress(input) {
  const list = addressparser(input, { flatten: true });
  const address = list.length === 1 ? list[0].address : "";
  const domain = address.slice(address.lastIndexOf("@") + 1).toLowerCase();
  return address && domain === "example.com" ? address : null;
}
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import addressparser from "nodemailer/lib/addressparser";

function getAllowedAddress(input) {
  const list = addressparser(input, { flatten: true });
  const address = list.length === 1 ? list[0].address : "";
  const domain = address.slice(address.lastIndexOf("@") + 1).toLowerCase();
  return address && domain === "example.com" ? address : null;
}
```

</TabItem>
</Tabs>

发送时，请用检查后返回的地址 `to: { address: allowedAddress }`。

---

## 国际化电子邮件地址

Nodemailer 支持含非 ASCII 字符的国际化域名（IDN）。如果域名含 Unicode，而用户名（本地部分）只含 ASCII，Nodemailer 会自动将域名转换为邮件协议要求的 ASCII 兼容 [Punycode](https://en.wikipedia.org/wiki/Punycode)：

```javascript
"andris@уайлддак.орг"
// Nodemailer converts the domain to punycode: andris@xn--80aalaxjd5d.xn--c1avg
```

如果用户名本身含非 ASCII 字符，整个地址已经需要 SMTPUTF8 扩展（见下文），因此域名将保留 Unicode 格式。

### Unicode 用户名（EAI/SMTPUTF8）

邮件地址的本地部分，也就是 `@` 前的用户名，含非 ASCII 字符时，接收服务器必须支持 SMTPUTF8 扩展。Nodemailer 会自动检测国际化用户名，仅当服务器声明支持 SMTPUTF8 时，才会将 `SMTPUTF8` 参数附加到 `MAIL FROM` 命令。有关信封处理的更多说明，参见 [SMTP 信封](../smtp/envelope.md)。

如果服务器不支持 SMTPUTF8，Nodemailer 仍会尝试不带该参数发送。无法处理国际化地址的服务器通常会拒绝 `MAIL FROM` 或 `RCPT TO` 命令，报告为 `EENVELOPE` 错误。

---

## 完整示例

下面的示例演示如何同时使用多种地址格式发送电子邮件。有关配置 SMTP 传输选项的更多信息，请参见 [SMTP 传输](../smtp/index.md)。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

async function sendEmail() {
  // 创建一个包含 SMTP 服务器设置的传输
  const transport = nodemailer.createTransport({
    host: "smtp.example.com",
    port: 587,
    auth: {
      user: "smtp-user",
      pass: "smtp-pass"
    }
  });

  // 使用混合地址格式发送邮件
  await transport.sendMail({
    from: '"Example Sender" <sender@example.com>',
    to: [
      "recipient@example.com",                              // 纯地址
      { name: "Nodemailer User", address: "user@example.com" }  // 地址对象
    ],
    subject: "来自 Nodemailer 的问候",
    text: "这演示了不同的地址格式。"
  });
}

sendEmail().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

async function sendEmail() {
  // Create a transport with your SMTP server settings
  const transport = nodemailer.createTransport({
    host: "smtp.example.com",
    port: 587,
    auth: {
      user: "smtp-user",
      pass: "smtp-pass"
    }
  });

  // Send an email using mixed address formats
  await transport.sendMail({
    from: '"Example Sender" <sender@example.com>',
    to: [
      "recipient@example.com",                              // Plain address
      { name: "Nodemailer User", address: "user@example.com" }  // Address object
    ],
    subject: "Hello from Nodemailer",
    text: "This demonstrates the different address formats."
  });
}

sendEmail().catch(console.error);
```

</TabItem>
</Tabs>

## 另请参阅

- [邮件配置](/message/)介绍了与地址字段并列的其他字段。
- [SMTP 信封](/smtp/envelope)介绍了独立于邮件头覆盖信封地址的方法。
- [列表邮件头](/message/list-headers)介绍了使用相同地址格式的 `List-*` 邮件头。
- [投递状态通知](/message/dsn)可以分别报告各收件人的投递结果。
- [错误参考](/errors)解释了地址被拒时 `EENVELOPE` 的含义。
- [升级到 v11](/guides/upgrading-to-v11)介绍了邮件地址的解析变化。

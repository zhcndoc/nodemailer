---
title: 消息配置
sidebar_position: 2
description: 配置电子邮件消息字段，包括发件人、收件人、主题、文本、HTML 和附件。
---

本页面描述了使用 Nodemailer 编写电子邮件时可用的所有字段。大多数电子邮件只需几个基本字段，但当你需要更多控制时，也提供了高级选项。

### 常用字段

发送电子邮件时你最常使用的字段有：

- **from** - 发件人的电子邮件地址。你可以使用简单地址，如 `'sender@server.com'`，也可以包含显示名称，如 `'"Sender Name" <sender@server.com>'`。更多格式选项见[地址对象](/message/addresses)。
- **to** - 显示在 _收件人（To）_ 字段中的收件人。接受逗号分隔的字符串或地址数组。
- **cc** - 显示在 _抄送（Cc）_ 字段中的收件人。接受逗号分隔的字符串或地址数组。
- **bcc** - 显示在 _密送（Bcc）_ 字段中的收件人。密送的收件人会收到邮件，但其他收件人看不到他们。接受逗号分隔的字符串或地址数组。
- **subject** - 邮件主题行。
- **text** - 邮件正文的纯文本版本。可以是字符串、Buffer、流或类似附件的对象（例如 `{path: '/var/data/message.txt'}`）。
- **html** - 邮件正文的 HTML 版本。可以是字符串、Buffer、流或类似附件的对象（例如 `{path: 'http://example.com/email.html'}`）。
- **attachments** - 附件对象的数组。详见[使用附件](/message/attachments)。你也可以用附件实现[嵌入图像](/message/embedded-images)于 HTML 内容中。

以下示例展示了仅使用基础字段的典型邮件：

```javascript
const message = {
  from: "sender@server.com",
  to: "receiver@example.com",
  subject: "你好，世界",
  text: "这是邮件的纯文本版本。",
  html: "<p>这是邮件的 <strong>HTML 版本</strong>。</p>",
};
```

### 更多高级字段

以下章节涵盖了微调邮件的附加选项。

##### 路由选项

这些选项控制邮件的地址及回复处理方式：

- **sender** - 出现在 _发件人（Sender）_ 字段的电子邮件地址。通常用于实际发件人与 _From:_ 字段不同的情况（例如代表他人发送时）。大多数情况下，应使用 **from**。
- **replyTo** - 出现在 _回复至（Reply-To）_ 字段的电子邮件地址。收件人回复你的邮件时，回复会发送到此地址而非 _From:_。
- **inReplyTo** - 此邮件所回复邮件的 Message-ID，帮助邮件客户端建立会话线程。
- **references** - 此邮件引用的 Message-ID 列表。可为字符串数组或空格分隔的字符串。用于将相关邮件线程组织在一起。
- **envelope** - 自定义 SMTP 信封，若自动生成的信封不满足需求。详见[SMTP 信封](/smtp/envelope)。
- **dsn** 用于请求当前邮件的[投递状态通知](/message/dsn)（RFC 3461）。邮件投递成功、延迟或退回时可以收到通知。
- **requireTLSExtensionEnabled** - 设置为 `true` 时，SMTP 的 `REQUIRETLS` 扩展（RFC 8689）会生效。确保整个传输链路都使用 TLS 加密，而不仅是第一跳。连接必须已经使用 TLS，且服务器需支持 REQUIRETLS。也可以在 [envelope](/smtp/envelope) 对象内设置。

##### 内容选项

这些选项为控制邮件内容提供附加方式：

- **attachDataUrls** - 设置为 `true` 时，Nodemailer 会自动将 HTML 内容中的 `data:` URI 图片转为嵌入附件。当 HTML 含有内联编码的 data URI 图片时很有用。
- **watchHtml** - Apple Watch 专用的 HTML 内容版本。现代 Apple Watch 已可良好渲染标准的 `text/html`，因此此字段较少使用。
- **amp** - AMP4EMAIL 专用的 HTML 邮件版本。用法与 `text` 和 `html` 类似。见下方的[AMP 示例](#amp-example)或阅读[本博客文章](https://blog.nodemailer.com/2019/12/30/testing-amp4email-with-nodemailer/)了解 AMP 邮件的发送和渲染。
- **icalEvent** 用于附加 iCalendar 事件。事件既作为 `text/calendar` 替代内容，也作为 `application/ics` 附件添加，附件默认命名为 `invite.ics`。可用于发送日历邀请，详见[日历事件](/message/calendar-events)。
- **alternatives** - 备选内容表示的数组（除了文本和 HTML 部分）。详见[使用替代内容](/message/alternatives)。
- **encoding** 设置各文本部分（`text`、`html`、`watchHtml`、`amp`）的 `Content-Transfer-Encoding` 邮件头。只有 `'base64'` 和 `'quoted-printable'` 会直接应用，其他值都会被忽略，Nodemailer 会自动检测。对于每行较短的纯 ASCII 内容，使用 `7bit`，其他内容使用 quoted-printable 或 base64。`textEncoding` 控制自动检测优先选择的编码。
- **raw** - 发送预先构造好的完整 MIME 消息，而非自动生成。适用于已有完整邮件消息时。详见[自定义源](/message/custom-source)。
- **textEncoding** 为实际需要编码的文本指定优先使用的传输编码。有效值为 `'quoted-printable'` 或 `'base64'`。不含过长行的纯 7 位 ASCII 内容仍以 `7bit` 原样发送。默认由 Nodemailer 自动选择。主要由 ASCII 字符组成的内容使用 `quoted-printable`，其他内容使用 `base64`。

<a id="头部选项"></a>

##### 头部选项 {#header-options}

这些选项让你定制邮件头：

- **priority** 设置邮件重要性。有效值为 `'high'`、`'normal'`（默认）或 `'low'`。设置为 `'high'` 或 `'low'` 时会添加相应的 `X-Priority`、`X-MSMail-Priority` 和 `Importance` 邮件头，设置为 `'normal'` 时不会添加优先级邮件头。
- **headers** - 自定义邮件头字段。可为对象如 `{ "X-Key-Name": "key value" }`，或数组用于同一键的多值：`[{key: "X-Key-Name", value: "val1"}, {key: "X-Key-Name", value: "val2"}]`。详见[自定义头部](/message/custom-headers)。
- **messageId** - 邮件的自定义 Message-ID。未指定则 Nodemailer 自动生成唯一标识。
- **date** - 邮件 `Date` 头使用的日期。未指定则使用当前日期（UTC）。可以传入 Date 对象或日期字符串。
- **list** - 设置 List-* 邮件头的辅助对象，通常用于邮件列表。详见[List 头部](/message/list-headers)。
- **otp** 为 `OTP-Token` 邮件头设置一次性验证码，让邮件客户端与浏览器可以在对应站点提供自动填充。设置形式为 `{code: "123456", origin: "https://example.com"}`。验证码必须由可打印的 ASCII 字符组成，来源必须是 `https:` URL，或指向 `localhost` 或回环地址的 `http:` URL。如果提供完整 URL，则只取来源，例如 `https://Example.com/login` 会转换为 `https://example.com`。无效值会导致发送以 [`EOTP`](/errors#eotp) 失败。该邮件头默认纳入 DKIM 签名。大多数客户端尚不会读取此邮件头，请同时在邮件正文中保留验证码。该邮件头由 IETF 草案 [draft-goto-otp-token](https://datatracker.ietf.org/doc/draft-goto-otp-token/) 定义，格式仍可能变化。

<a id="安全选项"></a>

##### 安全选项 {#security-options}

这些选项帮助保护应用在处理不受信任邮件数据时的安全：

- **disableFileAccess** - 设置为 `true` 时，禁止 Nodemailer 从文件系统读取文件。构造不可信 JSON 数据邮件时应启用，以防攻击者读取任意文件。若附件或消息节点尝试读取文件路径，发送操作会返回错误。注意：若传输配置中同样设置了此项，以传输级别设置为准。
- **disableUrlAccess** 设为 `true` 时，会阻止 Nodemailer 从 URL 获取内容。处理不可信邮件数据时，此选项有助于防止服务器端请求伪造（SSRF），因为默认设置允许获取内部地址及跟随重定向。请参阅[从不可信输入获取 URL](/message/attachments#fetching-urls-from-untrusted-input)。传输配置也设置此项时，以传输级设置为准。
- **maxRecipients** 限制邮件信封中的收件人数量，`to`、`cc` 和 `bcc` 合并去重后计数。默认为 `100000`，设为 `0` 可取消限制。超出时会在发送任何内容之前返回 [`EMAXRECIPIENTS`](/errors#emaxrecipients) 错误。该选项防止异常膨胀或恶意构造的收件人列表，实际投递限制仍由服务器决定。RFC 5321 只要求服务器接受每封邮件最多 100 个收件人。在传输配置中设置可应用于所有邮件。

##### 高级选项

这些选项较少用，但可实现对生成 MIME 消息的精细控制：

- **normalizeHeaderKey** - 自定义头部键名大小写的函数。接收头部键名和值为参数，返回规范化后的键名。适用于需要特定邮件系统兼容性的头部大小写处理。
- **boundaryPrefix** - MIME 边界字符串的自定义前缀。默认 `'--_NmP'`。边界用于分隔多部分消息。
- **baseBoundary** - 生成唯一 MIME 边界时使用的共享基础字符串。默认一个随机十六进制字符串。消息中所有边界都会从此派生。
- **newline** - 控制生成邮件的换行符风格。设置为 `'windows'`（或 `'dos'`、`'win'`、`'\r\n'`）采用 Windows 风格 CRLF，或 `'unix'`（或 `'linux'`、`'\n'`）采用 Unix 风格 LF。
- **xMailer** 为 X-Mailer 邮件头设置自定义值，其通常用于标识生成邮件的软件。只有设置了此选项，Nodemailer 才会添加 X-Mailer 邮件头。设为 `false` 可取消从传输 `defaults` 继承的值。
- **dkim** - 每个邮件的 DKIM 签名配置，覆盖传输级别设置。详见[DKIM 签名](/dkim/)。
- **signal** 是用于取消本次发送的 `AbortSignal`，例如 `AbortSignal.timeout(30_000)`。SMTP 和池化 SMTP 会移除尚在队列中的邮件，或关闭正在发送该邮件的连接，发送以 [`EABORT`](/errors#eabort) 失败。其他传输方式只会在收到邮件前响应信号。中止时服务器可能已经接收邮件。从 v10.5.0 开始支持，参见[取消发送](/guides/cancelling-a-send)。

以下示例演示设置自定义头部和指定日期：

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "Custom Headers Example",
  text: "Hello!",
  headers: {
    "X-Custom-Header": "my custom value",
  },
  date: new Date("2000-01-01 00:00:00"),
};
```

你也可以使用可读流作为 HTML 内容。使用流时请确保正确处理错误并清理资源：

```javascript
const htmlStream = fs.createReadStream("content.html");
transporter.sendMail({ html: htmlStream }, function (err) {
  if (err) {
    // 发生错误时，检查流是否仍打开，若是则关闭
    if (!htmlStream.closed) {
      htmlStream.destroy();
    }
  }
});
```

<a id="amp-示例"></a>

##### AMP 示例 {#amp-example}

AMP4EMAIL 让你打造交互式、动态邮件。以下示例展示如何在标准文本和 HTML 版本旁添加 AMP 版本。支持 AMP 的邮件客户端会显示 AMP 内容，其他客户端会显示 HTML 或纯文本版本：

```javascript
const message = {
  from: "Nodemailer <example@nodemailer.com>",
  to: "Nodemailer <example@nodemailer.com>",
  subject: "AMP4EMAIL 消息",
  text: "仅适用于支持纯文本的客户端",
  html: "<p>适用于不支持 AMP4EMAIL 或 AMP 内容无效的客户端</p>",
  amp: `<!doctype html>
    <html ⚡4email>
      <head>
        <meta charset="utf-8">
        <style amp4email-boilerplate>body{visibility:hidden}</style>
        <script async src="https://cdn.ampproject.org/v0.js"></script>
        <script async custom-element="amp-anim" src="https://cdn.ampproject.org/v0/amp-anim-0.1.js"></script>
      </head>
      <body>
        <p>Image: <amp-img src="https://cldup.com/P0b1bUmEet.png" width="16" height="16"/></p>
        <p>GIF (requires "amp-anim" script in header):<br/>
          <amp-anim src="https://cldup.com/D72zpdwI-i.gif" width="500" height="350"/></p>
      </body>
    </html>`,
};
```

## 另请参阅

- [地址](/message/addresses)列出了 `from`、`to`、`cc` 和 `bcc` 接受的全部格式。
- [附件](/message/attachments)介绍了通过字符串、Buffer、流、路径或 URL 添加文件。
- [自定义邮件头](/message/custom-headers)介绍了如何添加或覆盖邮件和附件中的邮件头。
- [SMTP 信封](/smtp/envelope)介绍了如何发送到不同于可见邮件头的地址。
- [邮件演示场](/message/playground)可在发送之前预览邮件对象的渲染结果。

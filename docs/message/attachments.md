---
title: 附件
sidebar_position: 2
description: 使用多种内容来源附加文件——字符串、缓冲区、流、文件或 URL。
---

要向电子邮件添加附件，请使用[消息对象](../)的 `attachments` 选项。`attachments` 选项接受一个附件对象数组，您可以包含**任意数量的文件**。

每个附件对象支持以下属性：

| 属性                   | 类型                          | 说明                                                                                                                             |
| -------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `filename` | `string \| false` | 显示给收件人的文件名，支持 Unicode。未指定时从 `path` 或 `href` 中提取，或自动命名为 `attachment-N.ext`。自 v11.1.0 起，只使用 URL 路径，不使用凭据、主机或查询参数。设为 `false` 可从生成的邮件头中去掉文件名。 |
| `content` | `string \| Buffer \| Stream` | 附件内容，可为字符串、Buffer 或 Node.js 可读流（`stream.Readable`）。WHATWG `ReadableStream`（例如 `fetch()` 返回的 `body`）不能直接传入，需先用 `Readable.fromWeb()` 转换。 |
| `path` | `string` | 文件路径、URL 或数据 URI。文件路径从磁盘流式读取，HTTP(S) URL 从网络流式读取，适合大文件。数据 URI 在内存中解码，编码数据不得超过 50&nbsp;MB。 |
| `href`                 | `string`                      | HTTP 或 HTTPS URL。Nodemailer 会从该 URL 获取内容并作为附件包含。                                                              |
| `httpHeaders`          | `object`                      | 从 `href` 获取内容时发送的自定义 HTTP 头。例如：`{ authorization: 'Bearer token123' }`。                                         |
| `tls` | `object` | 通过 HTTPS 请求 `href` 时的 TLS 设置，会传给 [`tls.connect()`](https://nodejs.org/api/tls.html#tlsconnectoptions-callback)。默认验证证书，参见[通过 HTTPS 获取内容](#fetching-over-https)。 |
| `contentType` | `string` | 附件的 [MIME 类型](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)。未指定时，Nodemailer 会尝试从 `filename`、`path` 或 `href` 检测类型，必要时回退为 `application/octet-stream`。 |
| `contentDisposition` | `string` | Content-Disposition 邮件头的值。默认使用 `'attachment'`。`message/*` 类型的附件和带 `cid` 的图像附件例外，默认使用 `'inline'`。 |
| `cid`                  | `string`                      | Content-ID 值，用于在 HTML 内容中引用附件。可配合 `<img src="cid:your-cid-value"/>` 使用，实现[内嵌图片](./embedded-images)。    |
| `encoding`             | `string`                      | 指定如何解码 `content` 字符串。常见值包括 `'base64'`、`'hex'` 和 `'utf8'`。                                                    |
| `contentTransferEncoding` | `string \| false` | Content-Transfer-Encoding 邮件头的值。支持 `'base64'`、`'quoted-printable'`、`'7bit'` 和 `'8bit'`，默认为 `'base64'`。`message/*` 附件若为纯 ASCII 字符串或 Buffer，则使用 `'7bit'`，否则使用 `'8bit'`。设为 `false` 可让 Nodemailer 根据内容自动选择编码。 |
| `headers`              | `object`                      | 为该特定附件的 MIME 节点添加额外[自定义头](./custom-headers)。                                                                  |
| `raw`                  | `string`                      | **高级用法**：包含所有头部的完整预构建 MIME 节点。指定时会覆盖其他所有附件属性。                                                 |

:::tip 流式传输 vs 内存加载
对于大文件，优先在 `content` 属性中使用 `path`、`href` 或可读流。这样 Nodemailer 可增量流式传输数据，而不是一次性将整个文件加载到内存。
:::

## 示例

以下示例展示了向邮件消息添加附件的不同方式。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const fs = require("fs");

// The attachments array goes inside your message object
attachments: [
  // 1. Plain text string
  // The simplest way to create an attachment from a string
  {
    filename: "hello.txt",
    content: "Hello world!",
  },

  // 2. Buffer content
  // Useful when you have binary data in memory
  {
    filename: "buffer.txt",
    content: Buffer.from("Hello world!", "utf8"),
  },

  // 3. File from the filesystem
  // Uses streaming, which is memory-efficient for large files
  {
    filename: "report.pdf",
    path: "/absolute/path/to/report.pdf",
  },

  // 4. File path only
  // When you omit filename, Nodemailer derives it from the path
  // The content type is also automatically detected from the file extension
  {
    path: "/absolute/path/to/image.png",
  },

  // 5. Readable stream
  // Provides full control over how content is read.
  // This must be a Node.js stream.Readable. To use a WHATWG ReadableStream
  // (for example the body returned by fetch()), convert it first:
  //   const { Readable } = require("node:stream");
  //   const response = await fetch("https://example.com/file.bin");
  //   content: Readable.fromWeb(response.body)
  {
    filename: "notes.txt",
    content: fs.createReadStream("./notes.txt"),
  },

  // 6. Explicit content type
  // Override automatic MIME type detection when needed
  {
    filename: "data.bin",
    content: Buffer.from("deadbeef", "hex"),
    contentType: "application/octet-stream",
  },

  // 7. Remote URL
  // Nodemailer fetches the content from the URL when sending
  {
    filename: "license.txt",
    href: "https://raw.githubusercontent.com/nodemailer/nodemailer/master/LICENSE",
  },

  // 8. Base64-encoded string
  // Specify the encoding when your content string is not plain text
  {
    filename: "photo.jpg",
    content: "/9j/4AAQSkZJRgABAQAAAQABAAD...", // base64 image data (truncated)
    encoding: "base64",
  },

  // 9. Data URI
  // Useful for inline data or content from canvas elements
  {
    path: "data:text/plain;base64,SGVsbG8gd29ybGQ=",
  },

  // 10. Pre-built MIME node (advanced)
  // Provides complete control over the attachment's MIME structure
  {
    raw: [
      "Content-Type: text/plain; charset=utf-8",
      'Content-Disposition: attachment; filename="greeting.txt"',
      "",
      "Hello world!"
    ].join("\r\n"),
  },
];
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import fs from "fs";

// The attachments array goes inside your message object
attachments: [
  // 1. Plain text string
  // The simplest way to create an attachment from a string
  {
    filename: "hello.txt",
    content: "Hello world!",
  },

  // 2. Buffer content
  // Useful when you have binary data in memory
  {
    filename: "buffer.txt",
    content: Buffer.from("Hello world!", "utf8"),
  },

  // 3. File from the filesystem
  // Uses streaming, which is memory-efficient for large files
  {
    filename: "report.pdf",
    path: "/absolute/path/to/report.pdf",
  },

  // 4. File path only
  // When you omit filename, Nodemailer derives it from the path
  // The content type is also automatically detected from the file extension
  {
    path: "/absolute/path/to/image.png",
  },

  // 5. Readable stream
  // Provides full control over how content is read.
  // This must be a Node.js stream.Readable. To use a WHATWG ReadableStream
  // (for example the body returned by fetch()), convert it first:
  //   import { Readable } from "node:stream";
  //   const response = await fetch("https://example.com/file.bin");
  //   content: Readable.fromWeb(response.body)
  {
    filename: "notes.txt",
    content: fs.createReadStream("./notes.txt"),
  },

  // 6. Explicit content type
  // Override automatic MIME type detection when needed
  {
    filename: "data.bin",
    content: Buffer.from("deadbeef", "hex"),
    contentType: "application/octet-stream",
  },

  // 7. Remote URL
  // Nodemailer fetches the content from the URL when sending
  {
    filename: "license.txt",
    href: "https://raw.githubusercontent.com/nodemailer/nodemailer/master/LICENSE",
  },

  // 8. Base64-encoded string
  // Specify the encoding when your content string is not plain text
  {
    filename: "photo.jpg",
    content: "/9j/4AAQSkZJRgABAQAAAQABAAD...", // base64 image data (truncated)
    encoding: "base64",
  },

  // 9. Data URI
  // Useful for inline data or content from canvas elements
  {
    path: "data:text/plain;base64,SGVsbG8gd29ybGQ=",
  },

  // 10. Pre-built MIME node (advanced)
  // Provides complete control over the attachment's MIME structure
  {
    raw: [
      "Content-Type: text/plain; charset=utf-8",
      'Content-Disposition: attachment; filename="greeting.txt"',
      "",
      "Hello world!"
    ].join("\r\n"),
  },
];
```

</TabItem>
</Tabs>

<a id="通过-https-获取内容"></a>

## 通过 HTTPS 获取内容 {#fetching-over-https}

通过 `href` 或以 `http://`、`https://` 开头的 `path` 从 `https:` URL 获取附件时，Nodemailer 会验证服务器的 TLS 证书。证书为自签名、已过期或与主机名不符时，发送会以 [`EFETCH`](/errors#efetch) 错误失败。

将 `href` 与 `httpHeaders` 搭配使用时尤其需要证书验证。这些请求头通常包含 API 密钥或持有者令牌，验证服务器证书可防止凭据在网络中被截获。

如果合法的内部主机使用私有 CA，请将该 CA 配置为受信任证书，并保持验证开启：

```javascript
{
  filename: "report.pdf",
  href: "https://internal.example.com/report.pdf",
  httpHeaders: { authorization: "Bearer token123" },
  tls: { ca: fs.readFileSync("/etc/ssl/internal-ca.pem") },
}
```

请为 HTTPS 附件请求保持证书验证开启，尤其是请求携带凭据时。

Nodemailer 只会向原始 URL 的来源（协议、主机和端口）发送 `httpHeaders`。若重定向到其他来源，不会转发其中的任何请求头，避免 `Authorization` 等请求头中的凭据流向其他目标。v10.6.5 之前，仅 `Authorization`、`Cookie` 和 `Proxy-Authorization` 会被移除。

`tls` 设置也仅用于原始来源。跨源重定向会使用默认证书颁发机构验证目标，不会向目标发送客户端证书。v11.0.1 之前，跨源请求也会沿用这些设置。

从 `https:` 重定向到 `http:` 会以 [`EFETCH`](/errors#efetch) 错误失败，以防附件内容在网络中被替换。v11.1.0 之前会跟随此类重定向。

<a id="从不可信输入获取-url"></a>

## 从不可信输入获取 URL {#fetching-urls-from-untrusted-input}

Nodemailer 会按应用提供的 URL 获取附件，包括 `localhost` 和内部服务。内置客户端不会按目标地址过滤，最多跟随 5 次重定向，并拒绝从 `https:` 跳转到 `http:`。

若附件 URL 由不可信输入控制，可能造成服务器端请求伪造（SSRF），并在邮件中泄露服务器读取的内容。可选择以下任一处理方式：

- 设置 [`disableUrlAccess: true`](/message/#security-options) 拒绝所有 URL，此时发送会以 [`EURLACCESS`](/errors#eurlaccess) 错误失败。
- 自行获取并验证内容后，再以 `content`（Buffer 或流）提供。除了检查初始 URL 的主机，还应对每一跳重定向执行相同的检查。

<a id="内置-http-客户端的用途"></a>

### 内置 HTTP 客户端的用途 {#what-the-built-in-http-client-is-for}

Nodemailer 内置了一个轻量 HTTP 客户端，从应用指定的 URL 获取邮件内容和 OAuth2 令牌，其中也可能包含回环地址或内部网络。若需要 Cookie、代理或其他通用 HTTP 功能，请自行获取内容，再以 `content` 传入。自 v11.1.0 起，客户端不会在重定向之间保留 Cookie。

可通过 `nodemailer/lib/fetch` 导入此客户端，但它仅供内部使用，同样受下列限制。

下列限制适用于每次下载，无法按附件单独修改：

| 限制项 | 上限 |
| ----- | ----- |
| 响应解压后的大小 | 64 MB |
| 未收到服务器数据的时长 | 60 秒 |
| 等待服务器的总时长，包括重定向 | 2 分钟 |
| 重定向次数 | 5 |

时间限制不计入等待慢速 SMTP 服务器接收邮件的时间。v11.0.2 之前会计入这段时间，因此慢速 SMTP 服务器可能导致大附件发送失败。完整的保证条件参见[安全政策](https://github.com/nodemailer/nodemailer/blob/master/SECURITY.md)。

## 内嵌图片

您可以将图片直接嵌入电子邮件的 HTML 正文中，而不是作为可下载附件显示。方法是为附件指定一个 Content-ID (`cid`)，并在 HTML 中通过 `cid:` URL 方案引用它。更多详情及示例，请参阅[内嵌图片](./embedded-images) 页面。

`cid` 值可以是任意唯一字符串。常见习惯是使用类似电子邮件格式的字符串（例如 `logo@nodemailer`），但这并非必须。

```javascript
{
  attachments: [
    {
      filename: 'logo.png',
      path: './assets/logo.png',
      cid: 'logo@nodemailer' // 此附件的唯一标识符
    }
  ],
  html: '<p><img src="cid:logo@nodemailer" alt="Nodemailer logo"></p>'
}
```

当附件带有 `cid` 且内容类型为图片时，Nodemailer 会自动将 Content-Disposition 设置为 `inline` 而非 `attachment`，这样图片就会显示在邮件正文中，而不是以可下载文件的形式出现。

## 另请参阅

- [内嵌图像](/message/embedded-images)介绍了如何在 HTML 中使用 `cid:` 引用附件。
- [邮件配置](/message/)介绍了与附件并列的正文字段。
- [自定义邮件头](/message/custom-headers)介绍了如何为单独的附件添加邮件头。
- [日历事件](/message/calendar-events)介绍了如何附加 iCalendar 邀请。
- [替代内容](/message/alternatives)介绍了与附件使用相同内容来源的替代正文部分。

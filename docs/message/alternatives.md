---
title: 替代方案
sidebar_position: 5
description: 在 multipart/alternative 中包含内容的替代表示形式，如 Markdown。
---

除了纯文本和 HTML，您还可以包含电子邮件内容的**替代表示形式**。这些是相同消息的不同格式，例如 Markdown 或日历邀请。当收件人打开您的邮件时，邮件客户端会自动选择并显示它支持的最佳格式。

替代方案的常见用例包括：

- 日历事件邀请（但请参见下面的提示）
- HTML 内容的 Markdown 版本
- 其他某些邮件客户端可以处理的机器可读格式

:::tip 推荐使用 `icalEvent` 进行日历邀请
针对日历事件，建议使用专用的 **`icalEvent`** 选项，而不是替代方案。它提供了更简单的 API 和更好的兼容性。详情请参阅 [日历事件](./calendar-events)。
:::

## 替代方案与附件的区别

替代内容对象可使用与[附件对象](./attachments)相同的内容字段，包括 `content`、`path`、`href`、`raw`、`contentType`、`contentTransferEncoding`、`encoding`、`filename` 和 `headers`。附件专用字段如 `cid`、`contentDisposition` 和 `httpHeaders` 不适用于替代内容。两者的主要差别在邮件结构中的位置：

- **附件** 是收件人下载的单独文件，置于 `multipart/mixed` 或 `multipart/related` 容器中。
- **替代方案** 是邮件正文的不同版本，置于 `multipart/alternative` 容器中，邮件客户端会选择其中之一进行显示。

| 目的           | MIME 容器                             | 收件人所见                           |
| ---------------- | ---------------------------------------- | -------------------------------------- |
| 附件           | `multipart/mixed` 或 `multipart/related` | 可随邮件下载的文件                   |
| **替代方案**   | `multipart/alternative`              | 多种正文格式中的一种                  |

## 用法

在邮件对象中添加 `alternatives` 数组。每个替代部分都需要一个内容源（`content`、`path`、`href` 或 `raw`）。建议显式设置 `contentType`。未指定时，Nodemailer 会从文件名或路径检测类型，必要时回退为 `text/plain`：

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "Hello",
  html: "<b>你好，世界！</b>",
  alternatives: [
    {
      contentType: "text/x-web-markdown",
      content: "**你好，世界！**",
    },
  ],
};
```

在此示例中，邮件包含 HTML 正文和 Markdown 替代方案。支持 Markdown 的邮件客户端可以选择渲染它而非 HTML。

### 顺序很重要

可以按需添加任意数量的替代部分。根据 MIME 标准（RFC 2046），邮件客户端从前到后读取替代部分，通常显示它能够识别的最后一种格式。

Nodemailer 按固定顺序输出正文部分，依次为 `text`、`watchHtml`、`amp`、`html`、`icalEvent`，最后按数组顺序输出 `alternatives` 中的内容。自定义替代部分因此总在 HTML 正文之后。客户端若支持可使用该替代部分，否则回退到 HTML 部分。

## 另请参阅

- [邮件配置](/message/)介绍了 `alternatives` 在正文字段中的位置。
- [内嵌图像](/message/embedded-images)会使用不同的 MIME 容器。
- [附件](/message/attachments)介绍了替代内容与附件共用的内容来源。
- [日历事件](/message/calendar-events)是一种有专用处理方式的替代部分。
- [自定义源](/message/custom-source)介绍了如何使用预先构建的 MIME 邮件。

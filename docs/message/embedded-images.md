---
title: 嵌入式图片
sidebar_position: 3
description: 使用 Content-ID (cid:) URL 方案直接将图片嵌入 HTML 正文中。
---

嵌入式图片是直接显示在电子邮件正文中的图片，而不是作为可下载的附件出现。你可以通过将图片包含在[附件](./attachments)数组中，并使用 `cid:`（Content-ID）URL 方案引用它们，来在你的 HTML 邮件中嵌入图片。

以下是嵌入图片的三个步骤：

1. 将图片添加到消息选项中的[附件](./attachments)数组里。
2. 给附件分配一个唯一的 [`cid`](./attachments)（Content-ID）值。
3. 在 HTML 中使用 `src="cid:your-cid-value"` 来引用图片。

:::info 为什么使用嵌入图片？
许多邮件客户端默认会因为隐私和安全原因屏蔽外部图片。嵌入式图片可以绕过这个限制，因为图片数据是随着邮件内容一起传输的，接收者无需点击“加载图片”就能立即看到图片。
:::

:::note 选择唯一的 cid
**cid** 值必须在邮件中唯一。推荐的格式是使用你控制的域名的类似邮箱的格式，例如 `logo@example.com` 或 `header-image@mycompany.com`。这种格式有助于确保唯一性，并遵循电子邮件标准。
:::

:::note 需要 HTML 正文
只有邮件含 `html` 正文时，通过 `cid` 内嵌才会生效。带 cid 的附件会与 HTML 部分一起放入 `multipart/related` 容器。没有 HTML 正文时，带 `cid` 的附件会作为普通附件投递。
:::

#### 基本示例

此示例展示了如何从文件路径嵌入一张图片。附件中的 `cid` 值必须与 HTML `src` 属性中使用的值（不含 `cid:` 前缀）匹配。

```javascript
const message = {
  from: "Alice <alice@example.com>",
  to: "Bob <bob@example.com>",
  subject: "内联图片测试",
  html: '嵌入式图片：<img src="cid:logo@example.com" alt="公司 Logo"/>',
  attachments: [
    {
      filename: "logo.png",
      path: "/path/to/logo.png",
      cid: "logo@example.com", // 与 img src 属性中的 cid 匹配
    },
  ],
};
```

#### 使用 Buffer 代替文件

你也可以不指定文件路径，而是直接提供包含图片数据的 Buffer。当图片是动态生成或已加载到内存中时，这很有用。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const fs = require("fs");

const message = {
  from: "Alice <alice@example.com>",
  to: "Bob <bob@example.com>",
  subject: "已附截图",
  html: '<img src="cid:screenshot@example.com" alt="截图"/>',
  attachments: [
    {
      filename: "screenshot.png",
      content: fs.readFileSync("/tmp/screenshot.png"), // 包含图片数据的 Buffer
      cid: "screenshot@example.com",
    },
  ],
};
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import fs from "fs";

const message = {
  from: "Alice <alice@example.com>",
  to: "Bob <bob@example.com>",
  subject: "Screenshot attached",
  html: '<img src="cid:screenshot@example.com" alt="Screenshot"/>',
  attachments: [
    {
      filename: "screenshot.png",
      content: fs.readFileSync("/tmp/screenshot.png"), // Buffer containing the image data
      cid: "screenshot@example.com",
    },
  ],
};
```

</TabItem>
</Tabs>

#### 嵌入多张图片

你可以在同一封邮件中嵌入多张图片。每张图片都需要自己唯一的 `cid` 值，并且必须作为 `attachments` 数组中的单独条目列出。

```javascript
const message = {
  from: "Reports <reports@example.com>",
  to: "Team <team@example.com>",
  subject: "月度报告",
  html: `
    <h1>月度报告</h1>
    <p>以下是本月的结果：</p>
    <img src="cid:chart@example.com" alt="销售图表"/>
    <img src="cid:badge@example.com" alt="成就徽章"/>
  `,
  attachments: [
    { filename: "chart.png", path: "./chart.png", cid: "chart@example.com" },
    { filename: "badge.png", path: "./badge.png", cid: "badge@example.com" },
  ],
};
```

## 另请参阅

- [附件](/message/attachments)提供完整版参考，包括各种内容来源。
- [邮件配置](/message/)介绍了 `cid:` 所引用的 `html` 正文。
- [替代内容](/message/alternatives)说明了 related 容器和 alternative 容器的嵌套方式。
- [邮件演示场](/message/playground)可查看生成的 MIME 树。
- [Mailcomposer](/extras/mailcomposer) 可构建邮件，无需发送。

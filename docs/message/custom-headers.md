---
title: 自定义头部
sidebar_position: 6
description: 在邮件级别或单个附件级别添加或覆盖邮件头。
---

Nodemailer 会自动生成所有必需的邮件头，因此通常不需要手动设置它们。但当你需要添加自定义头部或覆盖默认值时，可以使用 **`headers`** 属性。该属性既可以作用于邮件级别，也可以作用于单个[附件](./attachments)或替代内容。

- **`headers`** 可传入键值对对象，其中每一对会生成一个邮件头。也可传入 `{ key, value }` 对象数组，用于重复同一个字段名。

  - 键会自动转换为标准的大写形式（例如 `x-my-key` 会变成 `X-My-Key`）。
  - 值会自动使用 MIME 字符编码对非 ASCII 字符编码，且长行会被折行以符合 78 字符的行长限制。你可以通过使用 `prepared` 选项禁用这个自动处理。
  - `OTP-Token` 邮件头的值是结构化字段，MIME 字词编码会破坏该结构，因此不会对该邮件头进行此类编码。仍会移除换行符和控制字符，并在空白处折叠长行。[`otp`](/message/#header-options) 邮件属性会构建此邮件头，并替换在 `headers` 中设置的同名字段。

:::warning
请**勿**通过 `headers` 设置 `From`、`Sender`、`To`、`Cc`、`Bcc`、`Reply-To`、`In-Reply-To`、`References`、`Subject`、`Message-ID` 或 `Date` 等受保护的邮件头。只要设置了对应的邮件属性，例如 `from`、`to` 或 `subject`，Nodemailer 就会覆盖 `headers` 中的同名字段。请使用专用的[邮件属性](./)设置这些值。
:::

---

## 示例

### 1. 添加简单的自定义头部

传入一个对象，以自定义的头部名称作为键，头部值作为字符串。Nodemailer 会正确格式化头部名称并将其包含在发送的邮件中。

```javascript
const message = {
  // 其他字段...
  headers: {
    "x-my-key": "header value",
    "x-another-key": "another value",
  },
};

/*
结果会在邮件中添加如下头部：
X-My-Key: header value
X-Another-Key: another value
*/
```

### 2. 重复相同的头部键

某些头部可以在邮件中出现多次（如 `Received` 或自定义跟踪头）。要添加多个同名头部，可以提供一个值数组，而不是单个字符串。

```javascript
const message = {
  // 其他字段...
  headers: {
    "x-my-key": ["value for row 1", "value for row 2", "value for row 3"],
  },
};

/*
结果会生成三个同名头部：
X-My-Key: value for row 1
X-My-Key: value for row 2
X-My-Key: value for row 3
*/
```

### 3. 跳过 Nodemailer 的编码和折行处理

Nodemailer 默认对非 ASCII 字符进行编码，并按邮件标准折叠长行。如果已经自行编码邮件头值，或必须保留原始值，请设置 `prepared: true` 跳过处理。如果只需跳过 MIME 字词编码，同时保留长行折叠，还需设置 `foldLines: true`。

```javascript
const message = {
  // 其他字段...
  headers: {
    "x-processed": "a really long header or value with non-ascii characters",
    "x-unprocessed": {
      prepared: true,
      value: "a really long header or value with non-ascii characters",
    },
  },
};

/*
X-Processed: 如果需要，头部值会自动编码和折行
X-Unprocessed: 头部值将被原样使用，不会被修改
*/
```

### 4. 在附件上添加头部

也可以为单个[附件](./attachments)添加自定义邮件头，用于为特定文件记录元数据或追踪信息。在附件定义中加入 `headers` 对象即可。

```javascript
const message = {
  // 其他字段...
  attachments: [
    {
      filename: "report.csv",
      content: csvBuffer,
      headers: {
        "x-report-id": "2025-Q1",
      },
    },
  ],
};
```

## 另请参阅

- [邮件配置](/message/)列出了应用自定义邮件头前，Nodemailer 会设置的字段。
- [列表邮件头](/message/list-headers)介绍了可用专门选项设置的 `List-*` 邮件头。
- [附件](/message/attachments)介绍了如何附加可带有独立邮件头的文件。
- [DKIM](/dkim/)介绍了签名覆盖的邮件头。
- [自定义源](/message/custom-source)介绍了如何自行提供完整的邮件头。

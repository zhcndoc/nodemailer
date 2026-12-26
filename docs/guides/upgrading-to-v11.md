---
title: 升级到 v11
sidebar_position: 8
description: Nodemailer 11 收紧了邮件地址规则，并会报告不能使用的地址。
---

# 升级到 v11

Nodemailer 11 改变了邮件地址的解析方式。若现有地址采用 `john@example.com` 或 `John <john@example.com>` 这样的格式，通常可直接升级。

## 变更原因

旧版会尝试从格式错误的值中提取邮箱，而不同程序可能对同一个值解析出不同结果，导致应用允许的域名（例如 `company.com`）与实际投递域名不一致，并引发了多起安全公告。

Nodemailer 11 的新解析器遵循 [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322)，要求整个值符合邮件地址语法。

## 具体变更

### 部分格式错误的地址已不再接受

| 值 | v10 | v11 |
| ------------------------------------- | ------------------ | --------- |
| 地址后附有未加引号的文字 | 可能被接受 | 无效 |
| 尖括号地址后附有多余文字 | 可能被接受 | 无效 |
| 单个值混入两个完整地址，语义不明确 | 可能被接受 | 无效 |
| 邮箱地址整体包在引号内 | 可能被接受 | 无效 |
| 域名含空格 | 可能被接受 | 无效 |
| 注释未闭合 | 可能被接受 | 无效 |

如果在显示名称中使用邮件地址，请给名称加上引号，`"john@example.com" <jane@example.net>` 是有效格式。

请参阅[无效地址](/message/addresses#addresses-that-are-not-valid)了解规则以及仍可接受的轻微格式问题。

### 地址对象必须包含有效地址

`{ name, address }` 中的 `address` 必须是邮件地址，不能包含其他内容。旧版会自动给传入的值加引号，例如将 `{ address: "john doe@example.com" }` 发送到 `"john doe"@example.com`。如需使用这类地址，请显式加引号，写作 `{ address: '"john doe"@example.com' }`。

### 无法使用的收件人地址会被报告

旧版会静默忽略无法使用的地址。现在，所有传输方式都会在 `info.rejected` 和 `info.rejectedErrors` 中列出这些地址：

```javascript
const info = await transporter.sendMail({
  from: "app@example.com",
  to: ["john@example.com", "jane@example.com Jane"],
  subject: "Hello",
  text: "Hello!",
});

console.log(info.rejected);
// [ 'jane@example.com Jane' ]
console.log(info.rejectedErrors[0].message);
// Invalid recipient "jane@example.com Jane"
```

如果传入了收件人，但没有任何有效地址，`sendMail()` 会返回 [`EENVELOPE`](/errors#eenvelope) 错误。仅包含名称的收件人（例如 `to: "Undisclosed recipients"`）也会触发此错误。可以使用空群组 `to: "Undisclosed recipients:;"`。

### 无效的发件人地址会导致发送失败

旧版会使用空回退路径或改用 `replyTo` 地址。现在，`sendMail()` 会以 `EENVELOPE` 失败。如需显式使用空回退路径，请将 [`envelope.from`](/smtp/envelope) 设为 `false` 或空字符串。

## 检查事项

1. **错误处理。** 处理 `sendMail()` 返回的 `EENVELOPE`，并且即使使用非 SMTP 传输，也要检查 `info.rejected`。
2. **已保存的地址。** 用解析器检查保存的发件人和收件人地址，修正无法提取有效地址的条目：

   ```javascript
   import addressparser from "nodemailer/lib/addressparser";

   const broken = values.filter((value) =>
     addressparser(value, { flatten: true }).some((entry) => !entry.address)
   );
   ```

3. **域名检查。** 如果自行检查地址的域名，请[检查解析结果](/message/addresses#checking-addresses-from-user-input)。此要求适用于各个版本。
4. **直接使用 `addressparser`。** 如果某个条目不是地址，其 `address` 仍为空，`name` 保留原始文本。新版会将更多值归为这类条目。`List-Unsubscribe` 邮件头的 URL（例如 `<mailto:unsubscribe@example.com>`）等本身并非邮件地址的值，也不要交给 `addressparser` 处理。

## 另请参阅

- [地址对象](/message/addresses)列出了地址格式和相关规则。
- [SMTP 信封](/smtp/envelope)介绍了如何自行设置回退路径和收件人。
- [错误参考](/errors)列出了各个错误代码及触发条件。

---
title: 连接池 SMTP 连接
sidebar_position: 3
description: 保持 TCP/TLS 连接打开并复用它们以实现大批量发送邮件。
---

**池化 SMTP** 会按需建立并复用连接，与 SMTP 服务器保持最多 `maxConnections` 条持久 TCP/TLS 连接。池中的连接会保持开启，随时可发送下一封邮件，避免单封邮件重复建立连接和完成 TLS 握手。它是标准 [SMTP 传输](./index.md)的扩展。

此方法适用于：

- 需要快速发送**大量批量邮件**，因为连接复用消除了重复的 TLS 握手开销。
- 您的 SMTP 提供商**限制了可以打开的同时连接数**，需要在这些限制内高效排队消息。

:::tip
对于极大批量的邮件发送，可以考虑使用 [SES 传输](/transports/ses/)，它集成了 Amazon Simple Email Service，支持限速及大规模的投递能力。
:::

---

## 快速示例

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// 创建单个 transporter 实例，并在整个应用中复用。
// 该 transporter 内部管理最多 `maxConnections` 个持久连接。
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  pool: true, // 启用连接池
  maxConnections: 5, // 最大同时连接数（默认：5）
  maxMessages: 100, // 每个连接发送的邮件数，达到后重连（默认：100）
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

// 使用共享 transporter 发送邮件。
// 不要为每封邮件创建新的 transporter，破坏了连接池的意义。
await transporter.sendMail({
  from: "新闻通讯 <noreply@example.com>",
  to: "alice@example.com",
  subject: "你好，连接池世界",
  text: "嗨，Alice！",
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// Create ONE transporter instance and reuse it throughout your application.
// The transporter manages up to `maxConnections` persistent connections internally.
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  pool: true, // Enable connection pooling
  maxConnections: 5, // Maximum number of simultaneous connections (default: 5)
  maxMessages: 100, // Messages per connection before reconnecting (default: 100)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

// Send emails using the shared transporter.
// Do NOT create a new transporter for each message - that defeats the purpose of pooling.
await transporter.sendMail({
  from: "Newsletters <noreply@example.com>",
  to: "alice@example.com",
  subject: "Hello pooled world",
  text: "Hi Alice!",
});
```

</TabItem>
</Tabs>

:::info
连接池兼容所有身份验证方式，包括 [OAuth2](./oauth2.md)。这对通过支持 OAuth2 的 Gmail 或 Outlook 等服务发送邮件特别有用。
:::

---

## 传输选项

| 选项              | 类型       | 默认值  | 描述                                                                                                                                            |
| ---------------- | --------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `pool`            | `boolean`  | `false` | 设为 `true` 以启用连接池。                                                                                                                       |
| `maxConnections`  | `number`   | `5`     | 同时打开的最大 SMTP 连接数。所有连接都忙碌时，消息将排队。                                                                                       |
| `maxMessages`     | `number`   | `100`   | 单个连接最多发送多少封邮件后关闭并重连。避免连接长时间保持导致变得陈旧。                                                                          |
| `maxRequeues` | `number` | `5` | 连接在邮件发出前关闭时，允许将邮件重新加入队列的次数。设为 `-1` 可不限制重试次数，设为 `0` 则禁用重新排队。 |
| `idleTimeout` | `number` | `240000` | 连接最多可空闲多少毫秒，达到此时长后，连接池会用 `QUIT` 关闭它。默认为 4 分钟，低于 RFC 5321 要求服务器等待的 5 分钟。设为 `0` 可保持空闲连接，直到服务器将其关闭。 |
| `rateDelta` | `number` | `1000` | 限流的时间窗口，单位为毫秒。 |
| `rateLimit` | `number` | `0` | 单个 `rateDelta` 时间窗口内最多可发送的邮件数，限制适用于池中所有连接的合计值。设为 `0` 或省略以禁用限流。 |

### 连接池如何复用连接

- 服务器拒绝某封邮件（例如拒绝所有收件人）时，这次发送会失败。连接会通过 `RSET` 重置并用于发送下一封邮件。
- 如果服务器在开始发送邮件前关闭复用的连接，例如返回 `421` 空闲超时响应，或直接断开连接，邮件会重新进入队列并通过新连接发送，最多重复 `maxRequeues` 次。
- 如果服务器关闭的是不处理邮件的连接，连接会从池中移除，不会报错。

---

## 运行时辅助函数

### `transporter.isIdle()` -> `boolean`

当传输器还有容量接收邮件时返回 `true`。此时内部队列中等待的邮件数必须少于 `maxConnections`，且有空闲连接可用，或仍能再创建一条连接。

### `transporter.transporter.pendingCount()` -> `number`

返回连接池尚未处理完的邮件数，包括在队列中等待和正在发送的邮件。`isIdle()` 只报告池是否能再接收一封邮件，因此即使还在传输邮件，也可能返回 `true`。要判断关闭连接池是否会中断投递，请查看 `pendingCount()`。连接断开后重新排队的邮件在等待时仍会计数。调用邮件回调前，邮件已经从计数中移除。

此方法属于连接池传输，即 `createTransport()` 返回的传输器上的 `transporter.transporter` 属性：

```javascript
// close a pool nothing has used for a while, but only once it has delivered everything
if (transporter.transporter.pendingCount() === 0) {
  transporter.close();
}
```

### `transporter.close()`

立即关闭所有空闲连接，正在发送邮件的连接会在发送完成后关闭，仍在队列中等待的邮件则会收到 `Connection pool was closed` 错误。空闲连接也会在 `socketTimeout` 后自动关闭，因此通常只在应用关闭时手动调用 `close()`。

```javascript
// 优雅关闭示例
process.on("SIGTERM", () => {
  transporter.close();
  process.exit(0);
});
```

---

## 事件：`idle`

每当传输器恢复接收邮件的能力，即队列有空位，且有空闲连接或还能新建连接时，会发出 `idle` 事件。可以据此按需拉取外部队列中的邮件，只在 Nodemailer 可以处理时才读取，避免将所有邮件一次性加载到内存：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const { getNextMessage } = require("./messageQueue");

transporter.on("idle", async () => {
  // Keep sending while the transporter can accept more messages
  while (transporter.isIdle()) {
    const message = await getNextMessage();
    if (!message) return; // External queue is empty

    // Do not await the send here - dispatching without waiting lets the
    // pool fill all available connections instead of sending one at a time
    transporter.sendMail(message).catch((err) => {
      console.error("Failed to send:", err);
    });
  }
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import { getNextMessage } from "./messageQueue.js";

transporter.on("idle", async () => {
  // Keep sending while the transporter can accept more messages
  while (transporter.isIdle()) {
    const message = await getNextMessage();
    if (!message) return; // External queue is empty

    // Do not await the send here - dispatching without waiting lets the
    // pool fill all available connections instead of sending one at a time
    transporter.sendMail(message).catch((err) => {
      console.error("Failed to send:", err);
    });
  }
});
```

</TabItem>
</Tabs>

## 事件 `clear`

当连接池处于空闲状态且最后一条打开的连接关闭时，传输器会发出 `clear` 事件。可借此判断队列中的所有邮件都已处理完，而且没有连接仍开启。

---

### 最佳实践

- **创建一个 transporter 并在整个应用中复用。** 每次调用 `createTransport()` 都会创建独立的连接池和连接，多个 transporter 会失去连接池优势。
- **根据 SMTP 提供商限制调整 `maxConnections` 和 `maxMessages`。** 许多提供商限制同时连接数或单个连接发送邮件数。请查看提供商文档或常见服务列表（[well-known services](./well-known-services.md)）。
- **高容量发送时使用 `idle` 事件。** 代替在内存中排队成千上万的邮件，使用上述拉取模式仅在 transporter 准备好时请求邮件。
- **应用关闭时关闭连接池。** 在关闭处理程序中调用 `transporter.close()`，确保连接正确关闭，进程能干净退出。

## 另请参阅

- [SMTP 传输](/smtp/)列出了池化传输所继承的全部选项。
- [错误参考](/errors)列出了连接池饱和或关闭时产生的错误。
- [常用服务](/smtp/well-known-services)列出了连接池需要遵守限制的邮件服务商预设。
- [代理支持](/smtp/proxies)介绍了如何让池化连接通过代理。
- [邮件配置](/message/)描述了进入队列的邮件对象。

---
title: 取消发送
sidebar_position: 6
description: 使用 AbortSignal 取消单次 sendMail() 调用或限制其总时长，同时保持传输器和连接池可用。
---

# 取消发送

自 v10.5.0 起，可通过 `sendMail()` 的 `signal` 邮件选项传入 [`AbortSignal`](https://nodejs.org/api/globals.html#class-abortsignal)。中止信号只会取消这一封邮件。工作进程关闭、作业取消或达到总时限时，无需关闭传输器即可停止本次发送，使用同一连接池的其他邮件会继续发送。

`socketTimeout` 和 `greetingTimeout` 等套接字超时控制单个网络阶段最多可停顿多久。信号可限制从插件处理到收到服务器最终响应的整个发送流程。

## 快速示例

```javascript
try {
  await transporter.sendMail({
    from: "sender@example.com",
    to: "recipient@example.com",
    subject: "Report",
    text: "Hello",
    // give up on this message after 30 seconds
    signal: AbortSignal.timeout(30_000),
  });
} catch (err) {
  if (err.code === "EABORT") {
    console.log("Send cancelled:", err.cause);
  } else {
    throw err;
  }
}
```

如需按需取消，请使用 `AbortController` 并传入它的 `signal`：

```javascript
const controller = new AbortController();

const sending = transporter.sendMail({ ...message, signal: controller.signal });

// later, for example when the job that owns the message is cancelled
controller.abort(new Error("Job cancelled"));

await sending; // rejects with an EABORT error
```

回调形式的行为相同，回调会收到一次错误，之后不会为该邮件再次调用。

## 中止的效果

具体行为取决于发送进行到了哪个阶段：

| 阶段 | 结果 |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 调用 `sendMail()` 时信号已中止 | 不执行任何处理，发送立即失败 |
| 插件仍在运行 | 发送失败，随后完成的插件结果会被忽略 |
| 已进入连接池队列，正等待可用连接 | 邮件会从队列移除 |
| 正通过 SMTP 投递 | 发送该邮件的连接会关闭，池中的其他连接不受影响 |

取消的邮件不会重新加入连接池队列重试，连接池仍可为其他邮件服务。无论结果如何，发送结束时 Nodemailer 都会移除其监听器，因此多次发送可以共享同一个长时间有效的信号。

## 错误

取消发送时返回名为 `AbortError` 的错误，其 `code` 为 `EABORT`，`cause` 取信号的 `reason`。

```javascript
err.name; // 'AbortError'
err.code; // 'EABORT'
err.cause; // signal.reason, e.g. a TimeoutError from AbortSignal.timeout()
```

请参阅错误参考中的 [EABORT](/errors#eabort)。

:::warning 中止之后仍可能已经投递
取消会停止 Nodemailer 自己的工作，无法确定服务器做了什么。如果发送邮件数据的过程中中止，或在发出最终的 `.` 之后、服务器响应到达之前中止，服务器可能已接受邮件。不要因为遇到 `EABORT` 就认定投递失败并重发，否则收件人可能收到重复邮件。
:::

## 支持的传输方式

[SMTP 传输](/smtp/)和[池化 SMTP 传输](/smtp/pooled)可以停止已经开始的发送。

其他内置传输（[流](/transports/stream)、[JSON](/transports/stream#json-transport)、[sendmail](/transports/sendmail) 和 [SES](/transports/ses)）只会在收到邮件前响应信号。如果信号已中止，或在插件运行期间中止，仍会以 `EABORT` 取消发送。邮件交给传输器后，传输器会忽略信号，并照常发送。

如果 `signal` 的值不是 `AbortSignal`，发送会以 [`ECONFIG`](/errors#econfig) 失败。

## 插件与自定义钩子

Nodemailer 无法终止[插件](/plugins/create)或自定义 `getSocket` 钩子已经开始的工作，但会忽略其后续结果。插件在中止后完成时不会继续发送，之后交回的套接字也会被销毁。如需同时停止这些工作，可在插件中从 `mail.data.signal` 读取信号，取消自己的操作：

```javascript
transporter.use("compile", (mail, done) => {
  const signal = mail.data.signal;
  renderTemplate(mail.data, { signal }) // your own cancellable work
    .then((html) => {
      mail.data.html = html;
      done();
    })
    .catch(done);
});
```

<a id="自定义传输"></a>

## 自定义传输 {#custom-transports}

[自定义传输](/plugins/create#transports)与非 SMTP 内置传输的行为相同。调用 `send()` 之前会响应信号，之后则忽略信号。如要支持中止已经开始的发送，请在传输对象上设置 `supportsAbortSignal: true`。此时它的 `send()` 方法必须：

- 在返回前同步为 `mail.data.signal` 注册中止监听器，
- 检查信号是否已经中止，
- 信号中止时停止自己负责的工作，
- 恰好调用一次回调，
- 发送结束后移除监听器。

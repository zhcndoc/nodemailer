---
title: 接收邮件
sidebar_position: 3
description: Nodemailer 只负责发送邮件。了解如何使用 smtp-server、ImapFlow 和 mailparser 在 Node.js 中接收和读取邮件。
---

# 在 Node.js 中接收邮件

Nodemailer 负责发送邮件，接收邮件需要另一套基础设施，因此接收功能由其他软件包提供。

“接收邮件”有两种含义，所需工具取决于实际需求：

1. **接收入站邮件**指运行可接收其他邮件服务器投递邮件的服务。你控制域名并发布其 MX 记录，发往 `anything@yourdomain.com` 的邮件会到达你的进程。
2. **读取邮箱**指连接到 Gmail、Microsoft 365 或其他 IMAP 服务商的现有账户，处理其中的邮件。

Nodemailer 生态中，这两种场景都有持续维护的工具。

## 使用 smtp-server 接收入站邮件

[smtp-server](/extras/smtp-server) 提供 SMTP 接口，供其他邮件服务器连接并投递邮件。配合 [mailparser](/extras/mailparser)，只需几行代码就能接收并解析传入的邮件：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const { SMTPServer } = require("smtp-server");
const { simpleParser } = require("mailparser");

const server = new SMTPServer({
  // Inbound MX traffic is not authenticated
  authOptional: true,
  onData(stream, session, callback) {
    simpleParser(stream)
      .then((parsed) => {
        console.log("Received: %s", parsed.subject);
        console.log("From: %s", parsed.from.text);
        callback();
      })
      .catch(callback);
  },
});

server.listen(25);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import { SMTPServer } from "smtp-server";
import { simpleParser } from "mailparser";

const server = new SMTPServer({
  // Inbound MX traffic is not authenticated
  authOptional: true,
  onData(stream, session, callback) {
    simpleParser(stream)
      .then((parsed) => {
        console.log("Received: %s", parsed.subject);
        console.log("From: %s", parsed.from.text);
        callback();
      })
      .catch(callback);
  },
});

server.listen(25);
```

</TabItem>
</Tabs>

采用这种方式后，你的应用就是域名的邮件服务器。邮件要能到达，域名的 MX 记录必须指向主机，端口 25 必须可访问。你还需管理 TLS、垃圾邮件过滤、灰名单导致的重试以及服务可用性，因为发送方在连续尝试数天后会停止投递。这适用于捕获回复的收件地址、自有域名上的入站 Webhook 和测试环境。若用于替代通用邮箱，则需要持续运维。

## 使用 ImapFlow 读取邮箱

如果邮件已投递到现有账户，无需自行运行邮件服务器。[ImapFlow](https://imapflow.com/) 是 Nodemailer 团队开发的现代 Promise 式 IMAP 客户端，可连接任意 IMAP 服务商：

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const { ImapFlow } = require("imapflow");
const { simpleParser } = require("mailparser");

const client = new ImapFlow({
  host: "imap.example.com",
  port: 993,
  secure: true,
  auth: {
    user: "user@example.com",
    pass: "password",
  },
});

const main = async () => {
  await client.connect();

  const lock = await client.getMailboxLock("INBOX");
  try {
    // Find unread messages
    const uids = await client.search({ seen: false }, { uid: true });

    for (const uid of uids) {
      // Download and parse the full message
      const { content } = await client.download(uid, undefined, { uid: true });
      const parsed = await simpleParser(content);
      console.log("%s: %s", parsed.from.text, parsed.subject);
    }
  } finally {
    lock.release();
  }

  await client.logout();
};

main().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import { ImapFlow } from "imapflow";
import { simpleParser } from "mailparser";

const client = new ImapFlow({
  host: "imap.example.com",
  port: 993,
  secure: true,
  auth: {
    user: "user@example.com",
    pass: "password",
  },
});

const main = async () => {
  await client.connect();

  const lock = await client.getMailboxLock("INBOX");
  try {
    // Find unread messages
    const uids = await client.search({ seen: false }, { uid: true });

    for (const uid of uids) {
      // Download and parse the full message
      const { content } = await client.download(uid, undefined, { uid: true });
      const parsed = await simpleParser(content);
      console.log("%s: %s", parsed.from.text, parsed.subject);
    }
  } finally {
    lock.release();
  }

  await client.logout();
};

main().catch(console.error);
```

</TabItem>
</Tabs>

ImapFlow 支持 IDLE，无需轮询即可近乎实时地处理新邮件，并自动处理 IMAP 协议扩展。请参阅 [ImapFlow 文档](https://imapflow.com/docs/)获取指南和完整 API。

## 生产环境需要考虑的事项

对于使用密码认证的单个账户，上述示例可能已足够。生产环境集成邮箱时，通常还需处理以下问题：

- **OAuth2**。Gmail 和 Microsoft 365 希望自动化访问使用 OAuth2。需要注册 OAuth2 应用、完成服务商验证和授权同意流程、保存刷新令牌，并在访问令牌过期前更新。
- **连接维护**。IMAP 连接可能中断，需要重新连接并同步邮箱状态，检测断开期间到达的邮件，同时避免重复处理。
- **规模**。单个账户可用脚本处理，数百个账户则需要带调度和限流的连接池，并处理各服务商的行为差异。

[**EmailEngine**](https://emailengine.app/?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=receiving-email) 是 Nodemailer 团队开发的自托管服务，整合了这套基础设施。它在底层使用 ImapFlow，管理 Gmail 和 Microsoft 365 的 OAuth2 应用与令牌刷新，保持连接，并在收到邮件后向应用发送 Webhook。应用接收的是 JSON，还能通过同一账户发送邮件。服务运行在你自己的服务器上，邮件无需经过其他第三方。

## 总结

| 需求 | 工具 |
| --- | --- |
| 在自己的进程中接收发往自有域名的邮件 | [smtp-server](/extras/smtp-server) + [mailparser](/extras/mailparser) |
| 读取和监控现有邮箱 | [ImapFlow](https://imapflow.com/) + [mailparser](/extras/mailparser) |
| 运营多账户系统，处理 OAuth2 和 Webhook | [EmailEngine](https://emailengine.app/?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=receiving-email) |

## 另请参阅

- [SMTP Server](/extras/smtp-server) 可用于自行接收入站 SMTP 邮件。
- [MailParser](/extras/mailparser) 将收到的邮件拆解为结构化字段。
- [额外模块](/extras/)对比了配套软件包。
- [Nodemailer](/)介绍了该软件包所负责的邮件发送功能。
- [使用 Ethereal 测试](/guides/testing-with-ethereal)介绍了用于接收测试邮件的邮箱。

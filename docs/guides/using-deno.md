---
title: 使用 Deno
sidebar_position: 4
description: 通过 npm 说明符在 Deno 中运行 Nodemailer，并且只授予实际需要的权限。
---

# 使用 Deno

Nodemailer 无需修改即可在 [Deno](https://deno.com) 2 中运行。Deno 原生加载 npm 软件包，实现了 Nodemailer 依赖的 Node.js 模块（`node:net`、`node:tls`、`node:crypto`、`node:dns`、`node:child_process`），所以所有内置功能都能像在 Node.js 中一样工作，包括带 STARTTLS 或隐式 TLS 的 SMTP、池化 SMTP、DKIM 签名、OAuth2、Sendmail、SES、流和 JSON 传输。

Deno 会自动读取软件包自带的 TypeScript 定义，因此 `deno check` 可以检查邮件对象和传输选项的类型。

## 导入 Nodemailer

使用 `npm:` 说明符导入软件包：

```typescript
import nodemailer from "npm:nodemailer";
```

也可以在 `deno.json` 中添加一次配置，之后直接用包名导入：

```bash
deno add npm:nodemailer
```

```typescript
import nodemailer from "nodemailer";
```

`nodemailer/lib/mail-composer` 等深层导入也适用。Deno 项目使用 ES 模块，因此可以直接使用本站其他示例中的 **ESM** 选项卡。

## 发送邮件

```typescript
import nodemailer from "npm:nodemailer";

const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  auth: {
    user: Deno.env.get("SMTP_USER"),
    pass: Deno.env.get("SMTP_PASS"),
  },
});

const info = await transporter.sendMail({
  from: '"Example App" <app@example.com>',
  to: "user@example.com",
  subject: "Hello from Deno",
  text: "This message was sent with Nodemailer running in Deno.",
});

console.log("Message sent:", info.messageId);
```

运行时授予网络访问权限，并允许读取脚本使用的两个环境变量：

```bash
deno run --allow-net --allow-env=SMTP_USER,SMTP_PASS send.ts
```

`--allow-net` 可以不列主机，但会授予全部网络访问权限。Nodemailer 解析 SMTP 主机名后使用所得 IP 地址连接，Deno 则会用这个 IP 匹配允许列表，所以只列 `--allow-net=smtp.example.com` 会报权限错误。可同时列入服务器主机名和 IP 地址以限制范围，服务商的 DNS 记录变化时需更新列表。

## 权限

Deno 默认拒绝访问网络、文件系统和环境变量。Nodemailer 只使用已启用功能需要的权限：

| 功能 | 所需权限 |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| SMTP、SES 和从 URL 加载附件 | `--allow-net` |
| 通过 `path` 从本地加载附件、DKIM 密钥或其他内容 | `--allow-read` |
| 为大邮件设置 `cacheDir` 时的 [DKIM 签名](/dkim/) | `--allow-read` 和 `--allow-write` |
| [Sendmail 传输](/transports/sendmail/) | `--allow-run`（例如 `--allow-run=/usr/sbin/sendmail`）和 `--allow-env`，因为 Deno 会将整个环境传给子进程 |
| [`createTestAccount()`](/guides/testing-with-ethereal) 和 `getTestMessageUrl()` | `--allow-env`，用于读取可选的 `ETHEREAL_*` 变量 |
| SMTP 问候所需的主机名和网络接口查询 | `--allow-sys`（可选，见下文） |

如果没有 `--allow-sys`，Nodemailer 无法读取本机主机名，会以 `EHLO [127.0.0.1]` 向 SMTP 服务器问候。多数服务器会接受，但某些垃圾邮件过滤器会据此调整评分，因此可以授权 `--allow-sys=hostname,networkInterfaces`，或将 [`name`](/smtp/#connection-options) 设为主机的完全限定域名。如果没有读取网络接口列表的权限，Nodemailer 无法确定本机是否支持 IPv6，会同时考虑 SMTP 服务器的 IPv4 和 IPv6 地址。

在终端上运行脚本时，如果未提供授权标志，Deno 会在 Nodemailer 首次需要某项权限时提示授权。如果服务或 CI 作业没有终端，Deno 不会提示，操作会失败，因此请在这些环境中显式传入标志。

:::note
Nodemailer 10.0.16 及更早版本会在导入模块时立即读取 `ETHEREAL_*` 环境变量和网络接口列表。即使不使用 Ethereal，也需要 `--allow-env`，而且 Deno 会在导入时请求 `--allow-sys`。后续版本只会在功能确实需要时读取。
:::

## 与 Node.js 的区别

发送行为相同，但 Deno 自行实现了 Node.js 模块，一些错误细节因此有所差异：

- **系统错误代码**可能不同。例如绑定本机不存在的 `localAddress` 时，Deno 返回 `EINVAL`，Node.js 返回 `EADDRNOTAVAIL`。Nodemailer 的错误代码（`err.code`，例如 `ESOCKET`）相同，请以它为准，而非 `err.message` 中的系统错误。
- Deno 的 `URL` 解析器拒绝**无效 URL** 时会抛出 `TypeError`，不带 Node.js 设置的 `ERR_INVALID_URL` 代码。

## 另请参阅

- [使用 Ethereal 测试](/guides/testing-with-ethereal)介绍了如何测试示例而不发送真实邮件。
- [SMTP 传输](/smtp/)列出了所有连接选项。
- [Deno 权限](https://docs.deno.com/runtime/fundamentals/security/)提供上述标志的完整参考。

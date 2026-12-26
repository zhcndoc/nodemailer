---
title: Node.js 权限模型
sidebar_position: 5
description: 在 Node.js 权限模型下运行 Nodemailer，并且只授予各项功能所需的权限。
---

# Node.js 权限模型

Node.js 的[权限模型](https://nodejs.org/api/permissions.html)可以限制进程的操作。使用 `--permission` 启动 Node.js 后，进程默认无法访问文件系统、访问网络或创建子进程。可通过 `--allow-*` 标志按需授予权限。

Nodemailer 无需修改即可在权限模型下运行。它没有依赖或原生扩展，只使用已配置功能所需的权限。

通过 SMTP 发送邮件的典型应用需要读取依赖和访问网络的权限：

```bash
node --permission --allow-fs-read=./node_modules --allow-net app.js
```

<a id="权限"></a>

## 权限 {#permissions}

应用入口脚本默认可读，加载的软件包则需要授权。请为 `node_modules` 授予读取权限，或只允许读取 `node_modules/nodemailer` 及其他实际使用的包。其余权限如下：

| 功能 | 所需权限 |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [流和 JSON 传输](/transports/stream/) | 无 |
| [SMTP](/smtp/)、[OAuth2](/smtp/oauth2/) 令牌请求、从 URL 加载附件 | `--allow-net` |
| [`createTestAccount()`](/guides/testing-with-ethereal)                                | `--allow-net`                                                                   |
| 使用 `path` 从本地加载附件、DKIM 密钥或其他内容 | `--allow-fs-read=<file or directory>` |
| 为大邮件设置 `cacheDir` 时的 [DKIM 签名](/dkim/) | 缓存目录的 `--allow-fs-read` 和 `--allow-fs-write` |
| [Sendmail 传输](/transports/sendmail/) | `--allow-child-process` |
| [SES 传输](/transports/ses/) | `--allow-net`，以及 AWS SDK 读取其配置所需的文件访问权限 |

权限模型不会限制环境变量和 `os` 模块，因此 Nodemailer 仍然会读取供 SMTP 问候使用的主机名和 `ETHEREAL_*` 环境变量。

`--allow-net` 控制全部网络访问。Node.js 会接受 `--allow-net=smtp.example.com` 这样的参数值，但不会据此限制主机，仍会允许访问所有连接。

## Node.js 版本

不同版本的 Node.js 权限模型有所变化：

| Node.js | 标志 | 网络访问 |
| ------------ | --------------------------- | ------------------------------------------------------------------------ |
| 25 及更高版本 | `--permission` | 必须提供 `--allow-net` 才能访问 |
| 22.13 至 24 | `--permission` | 不受限制，`--allow-net` 会被视为未知选项并拒绝 |
| 20 | `--experimental-permission` | 不受限制，入口脚本本身也需要 `--allow-fs-read` |

因此，含 `--allow-net` 的启动命令在 Node.js 24 及更早版本中会失败，而 Node.js 25 及更高版本需要该标志才能发送邮件。Node.js 26 还会针对 `--allow-net` 输出 `ExperimentalWarning`，因为网络权限仍处于开发阶段。

## 识别被拒绝的操作

权限模型拒绝操作时，Nodemailer 会使用 Node.js 的错误代码 `ERR_ACCESS_DENIED`，而不是失败阶段的错误代码。消息中会说明缺少哪个标志：

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  if (err.code === "ERR_ACCESS_DENIED") {
    // for example "getaddrinfo ERR_ACCESS_DENIED smtp.example.com" when --allow-net is
    // missing, or "Access to this API has been restricted. Use --allow-fs-read to manage
    // permissions." for an attachment file that is not readable
    console.error("Blocked by the Node.js permission model:", err.message);
  }
}
```

对于 SMTP，如果建立连接本身被拒绝，`err.command` 会是 `CONN`。完整错误代码表见[错误参考](/errors#err_access_denied)。

:::note
Nodemailer 10.0.16 及更早版本会按失败阶段报告网络访问被拒的错误，SMTP 连接使用 `EDNS` 或 `ESOCKET`，HTTP 请求使用 `EFETCH`。SMTP 发送时读取附件被拒则使用 `ESTREAM`。这些错误消息均包含 `ERR_ACCESS_DENIED`。
:::

## 另请参阅

- [使用 Deno](/guides/using-deno)介绍了 Deno 独立的权限系统及其标志。
- [Node.js 权限模型](https://nodejs.org/api/permissions.html)提供上述标志的完整参考。

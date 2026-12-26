---
title: 知名服务
sidebar_position: 1
description: Gmail、SendGrid 和 AWS SES 等常见 SMTP 服务商的内置连接预设。
---

Nodemailer 为许多常见邮件服务商提供内置连接预设。创建传输时，可以通过 **`service`** 指定服务名，Nodemailer 会自动配置 SMTP 主机名、端口和安全选项。

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```js
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport({
  service: "Gmail", // Use any Service ID from the table below (matching is case-insensitive)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```js
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport({
  service: "Gmail", // Use any Service ID from the table below (matching is case-insensitive)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
</Tabs>

`service` 选项是一种快捷方式，也可以手动指定 `host`、`port`、`secure` 等连接选项。如果列表没有收录所用服务商，或其配置已变化，可以提交拉取请求更新 [services.json](https://github.com/nodemailer/nodemailer/blob/master/src/well-known/services.json) 文件，或自行设置连接详情。

匹配时不区分大小写，并忽略空格及其他特殊字符。服务商别名（例如 `"Google Mail"`、`"Outlook"`）、已知域名和完整邮件地址（例如 `"user@googlemail.com"`）也能匹配到预设。

:::info
出于安全考虑，多数主流服务商现在需要 [OAuth 2.0 认证](./oauth2)或应用专用密码。服务预设只配置连接，少数还会配置首选的 SMTP AUTH 机制。仍需要按服务商要求设置认证。Gmail 的具体设置参见[使用 Gmail](/guides/using-gmail)。
:::

:::tip AWS SES 用户
尽管下方 SES 服务预设使用 SMTP 凭证，Nodemailer 还提供了一个专门的 [SES 传输](/transports/ses)，可直接集成 AWS SDK。如果您的应用已使用 AWS 凭证，SES 传输配置通常更简单。
:::

## 内置服务列表

**立即使用 TLS** 一列表示预设是否直接打开 TLS 连接（`secure: true`），或者先建立明文连接，然后通过 STARTTLS 升级。**额外预设** 列出了除主机、端口和 secure 以外预设配置的选项。标为 _默认_ 的主机或端口不由预设指定，将使用 Nodemailer 的默认值（`localhost`，以及取决于 `secure` 的 587 或 465 端口）。

| 服务 ID | 服务商 | SMTP 主机 | 端口 | 立即使用 TLS | 额外预设 |
| ------------------ | --------------------------------- | --------------------------------------- | --------- | ------ | ------------------- |
| 126 | 126 邮箱 | smtp.126.com | 465 | 是 |  |
| 163 | 163 邮箱 | smtp.163.com | 465 | 是 |  |
| 1und1 | 1&1 IONOS | smtp.1und1.de | 465 | 是 | `authMethod: LOGIN` |
| Aliyun | 阿里云 | smtp.aliyun.com | 465 | 是 |  |
| AliyunQiye | 阿里云企业邮箱 | smtp.qiye.aliyun.com | 465 | 是 |  |
| AOL | AOL Mail | smtp.aol.com | 587 | 否 |  |
| Aruba | Aruba PEC（意大利） | smtps.aruba.it | 465 | 是 | `authMethod: LOGIN` |
| Bluewin | Swisscom Bluewin | smtpauths.bluewin.ch | 465 | 是 |  |
| BOL | BOL Mail（巴西） | smtp.bol.com.br | 587 | 否 | `requireTLS` |
| DebugMail | DebugMail.io | debugmail.io | 25 | 否 |  |
| Disroot | Disroot（注重隐私） | disroot.org | 587 | 否 | `authMethod: LOGIN` |
| DynectEmail | Oracle Dynect Email | smtp.dynect.net | 25 | 否 |  |
| ElasticEmail | Elastic Email | smtp.elasticemail.com | 465 | 是 |  |
| Ethereal | Ethereal Email（测试） | smtp.ethereal.email | 587 | 否 |  |
| FastMail | FastMail | smtp.fastmail.com | 465 | 是 |  |
| Feishu Mail | 飞书邮箱 | smtp.feishu.cn | 465 | 是 |  |
| Forward Email | Forward Email | smtp.forwardemail.net | 465 | 是 |  |
| GandiMail | Gandi Mail | mail.gandi.net | 587 | 否 |  |
| Gmail | Gmail / Google Workspace | smtp.gmail.com | 465 | 是 |  |
| GmailWorkspace | Gmail Workspace（SMTP 中继） | smtp-relay.gmail.com | 465 | 是 |  |
| GMX | GMX Mail | mail.gmx.com | 587 | 否 |  |
| GMX.net | GMX Mail（德国） | mail.gmx.net | 587 | 否 |  |
| Godaddy | GoDaddy（美国） | smtpout.secureserver.net | 25 | 否 |  |
| GodaddyAsia | GoDaddy（亚洲） | smtp.asia.secureserver.net | 25 | 否 |  |
| GodaddyEurope | GoDaddy（欧洲） | smtp.europe.secureserver.net | 25 | 否 |  |
| hot.ee | Hot.ee | mail.hot.ee | _默认_ | 否 |  |
| Hotmail | Microsoft Outlook / Hotmail | smtp-mail.outlook.com | 587 | 否 |  |
| iCloud | Apple iCloud Mail | smtp.mail.me.com | 587 | 否 |  |
| Infomaniak | Infomaniak Mail | mail.infomaniak.com | 587 | 否 |  |
| KolabNow | KolabNow（安全邮件） | smtp.kolabnow.com | 465 | 是 | `authMethod: LOGIN` |
| Loopia | Loopia | mailcluster.loopia.se | 465 | 是 |  |
| Loops | Loops | smtp.loops.so | 587 | 否 |  |
| mail.ee | Mail.ee | smtp.mail.ee | _默认_ | 否 |  |
| Mail.ru | Mail.ru | smtp.mail.ru | 465 | 是 |  |
| Mailcatch.app | Mailcatch.app（沙盒） | sandbox-smtp.mailcatch.app | 2525 | 否 |  |
| Maildev | Maildev（本地） | _默认_ (`localhost`) | 1025 | 否 | `ignoreTLS` |
| MailerSend | MailerSend | smtp.mailersend.net | 587 | 否 |  |
| Mailgun | Mailgun | smtp.mailgun.org | 465 | 是 |  |
| Mailjet | Mailjet | in.mailjet.com | 587 | 否 |  |
| Mailosaur | Mailosaur | mailosaur.io | 25 | 否 |  |
| Mailtrap | Mailtrap | live.smtp.mailtrap.io | 587 | 否 |  |
| Mandrill | Mandrill | smtp.mandrillapp.com | 587 | 否 |  |
| Naver | Naver | smtp.naver.com | 587 | 否 |  |
| OhMySMTP | OhMySMTP | smtp.ohmysmtp.com | 587 | 否 |  |
| One | one.com | send.one.com | 465 | 是 |  |
| OpenMailBox | OpenMailBox | smtp.openmailbox.org | 465 | 是 |  |
| Outlook365 | Microsoft 365 / Office 365 | smtp.office365.com | 587 | 否 |  |
| Postmark | Postmark | smtp.postmarkapp.com | 2525 | 否 |  |
| Proton | Proton Mail | smtp.protonmail.ch | 587 | 否 | `requireTLS` |
| qiye.aliyun | 阿里云企业邮箱（mxhichina） | smtp.mxhichina.com | 465 | 是 |  |
| QQ | QQ 邮箱 | smtp.qq.com | 465 | 是 |  |
| QQex | 腾讯企业邮箱 | smtp.exmail.qq.com | 465 | 是 |  |
| Resend | Resend | smtp.resend.com | 465 | 是 |  |
| Runbox | Runbox（挪威） | mail.runbox.com | 465 | 是 |  |
| SendCloud | SendCloud | smtp.sendcloud.net | 2525 | 否 |  |
| SendGrid | SendGrid | smtp.sendgrid.net | 587 | 否 |  |
| SendinBlue | Brevo（原 Sendinblue） | smtp-relay.brevo.com | 587 | 否 |  |
| SendPulse | SendPulse | smtp-pulse.com | 465 | 是 |  |
| SES | AWS SES（通用） | email-smtp.us-east-1.amazonaws.com | 465 | 是 |  |
| SES-AP-NORTHEAST-1 | AWS SES 亚太地区（东京） | email-smtp.ap-northeast-1.amazonaws.com | 465 | 是 |  |
| SES-AP-NORTHEAST-2 | AWS SES 亚太地区（首尔） | email-smtp.ap-northeast-2.amazonaws.com | 465 | 是 |  |
| SES-AP-NORTHEAST-3 | AWS SES 亚太地区（大阪） | email-smtp.ap-northeast-3.amazonaws.com | 465 | 是 |  |
| SES-AP-SOUTH-1 | AWS SES 亚太地区（孟买） | email-smtp.ap-south-1.amazonaws.com | 465 | 是 |  |
| SES-AP-SOUTHEAST-1 | AWS SES 亚太地区（新加坡） | email-smtp.ap-southeast-1.amazonaws.com | 465 | 是 |  |
| SES-AP-SOUTHEAST-2 | AWS SES 亚太地区（悉尼） | email-smtp.ap-southeast-2.amazonaws.com | 465 | 是 |  |
| SES-CA-CENTRAL-1 | AWS SES 加拿大（中部） | email-smtp.ca-central-1.amazonaws.com | 465 | 是 |  |
| SES-EU-CENTRAL-1 | AWS SES 欧洲中部（法兰克福） | email-smtp.eu-central-1.amazonaws.com | 465 | 是 |  |
| SES-EU-NORTH-1 | AWS SES 欧洲北部（斯德哥尔摩） | email-smtp.eu-north-1.amazonaws.com | 465 | 是 |  |
| SES-EU-WEST-1 | AWS SES 欧洲西部（爱尔兰） | email-smtp.eu-west-1.amazonaws.com | 465 | 是 |  |
| SES-EU-WEST-2 | AWS SES 欧洲西部（伦敦） | email-smtp.eu-west-2.amazonaws.com | 465 | 是 |  |
| SES-EU-WEST-3 | AWS SES 欧洲西部（巴黎） | email-smtp.eu-west-3.amazonaws.com | 465 | 是 |  |
| SES-SA-EAST-1 | AWS SES 南美洲（圣保罗） | email-smtp.sa-east-1.amazonaws.com | 465 | 是 |  |
| SES-US-EAST-1 | AWS SES 美国东部（北弗吉尼亚） | email-smtp.us-east-1.amazonaws.com | 465 | 是 |  |
| SES-US-EAST-2 | AWS SES 美国东部（俄亥俄） | email-smtp.us-east-2.amazonaws.com | 465 | 是 |  |
| SES-US-GOV-EAST-1 | AWS SES GovCloud（美国东部） | email-smtp.us-gov-east-1.amazonaws.com | 465 | 是 |  |
| SES-US-GOV-WEST-1 | AWS SES GovCloud（美国西部） | email-smtp.us-gov-west-1.amazonaws.com | 465 | 是 |  |
| SES-US-WEST-1 | AWS SES 美国西部（北加利福尼亚） | email-smtp.us-west-1.amazonaws.com | 465 | 是 |  |
| SES-US-WEST-2 | AWS SES 美国西部（俄勒冈） | email-smtp.us-west-2.amazonaws.com | 465 | 是 |  |
| Seznam | Seznam.cz Email | smtp.seznam.cz | 465 | 是 |  |
| SMTP2GO | SMTP2GO | mail.smtp2go.com | 2525 | 否 |  |
| Sparkpost | SparkPost | smtp.sparkpostmail.com | 587 | 否 |  |
| Zimbra | Zimbra 邮件服务器 | smtp.zimbra.com | 587 | 否 | `requireTLS` |
| Zoho | Zoho Mail | smtp.zoho.com | 465 | 是 | `authMethod: LOGIN` |
| Tipimail | Tipimail | smtp.tipimail.com | 587 | 否 |  |
| TurboSMTP | TurboSMTP | pro.turbo-smtp.com | 465 | 是 |  |
| TurboSMTP-EU | TurboSMTP（欧盟地区） | pro.eu.turbo-smtp.com | 465 | 是 |  |
| Tutanota | Tutanota | smtp.tutanota.com | 465 | 是 |  |
| Yahoo | Yahoo 邮箱 | smtp.mail.yahoo.com | 465 | 是 |  |
| Yandex | Yandex Mail | smtp.yandex.ru | 465 | 是 |  |

## 另请参阅

- [SMTP 传输](/smtp/)列出了预设会填充的主机、端口和 TLS 选项。
- [使用 Gmail](/guides/using-gmail)介绍了使用预设后仍需完成的 Gmail 配置。
- [OAuth2](/smtp/oauth2)介绍了大多数服务商要求的认证方式。
- [SES 传输](/transports/ses)介绍了以 AWS SDK 替代 SES SMTP 预设的方式。
- [错误参考](/errors)解释了服务商拒绝连接时的错误。

---
title: Guides
sidebar_position: 6
description: Step-by-step guides for common Nodemailer use cases.
---

# Guides

Step-by-step guides for common email sending scenarios.

- **[Testing with Ethereal](/guides/testing-with-ethereal)** - Use Ethereal.email to test email sending without delivering to real recipients. Generate test accounts automatically and preview sent messages in a web interface.

- **[Using Gmail](/guides/using-gmail)** - Send email through Gmail using OAuth2 or App Passwords. Covers authentication methods, sending limits, and common issues.

- **[Receiving email](/guides/receiving-email)** - Nodemailer only sends email. Learn how to accept inbound mail with smtp-server or read existing mailboxes with ImapFlow and mailparser.

- **[Using Deno](/guides/using-deno)** - Run Nodemailer in Deno through npm specifiers. Covers the permission flags each feature needs and the small differences from Node.js.

- **[Cancelling a send](/guides/cancelling-a-send)** - Cancel or time-limit a single `sendMail()` call with an `AbortSignal`, without closing the transport or the pool. Covers what an abort does at each stage, the `EABORT` error, and transport support.

- **[Node.js permission model](/guides/node-permission-model)** - Run Nodemailer with `node --permission`. Covers the grants each feature needs, how the model differs between Node.js versions, and how to recognize a denied operation.

- **[Upgrading to v11](/guides/upgrading-to-v11)** - Nodemailer 11 is stricter about email addresses and reports the ones it can not use. Covers what is no longer accepted and what to check in your code.

## See Also

- [Nodemailer](/) - installation, requirements, and a first message.
- [SMTP transport](/smtp/) - the reference for the options these guides configure.
- [Message configuration](/message/) - every field a message can carry.
- [Error reference](/errors) - what to do when a guide's setup fails.

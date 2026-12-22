---
title: Nodemailer
sidebar_position: 1
description: Send e-mails with Node.js, easy as cake, with zero runtime dependencies.
---

# Nodemailer

**Send emails from Node.js - easy as cake!**

Nodemailer is the most popular email sending library for Node.js. It makes sending emails straightforward and secure, with zero runtime dependencies to manage.

```bash title="Install with npm"
npm install nodemailer
```

:::tip From the team behind Nodemailer
[**EmailEngine**](https://emailengine.app/?utm_source=nodemailer.com&utm_medium=inline&utm_campaign=oss-docs&utm_content=index) is a self-hosted email API that turns any Gmail, Microsoft 365, or IMAP account into a REST endpoint, with managed OAuth2, webhooks for incoming mail, and built-in sending. Nodemailer development is sustained by EmailEngine licenses.
:::

## Why Nodemailer?

- **Zero runtime dependencies** - everything you need is included in a single, well-maintained package.
- **Security focused** - designed to avoid remote code execution vulnerabilities that have affected other Node.js email libraries.
- **Full Unicode support** - send messages with any characters, including emoji.
- **Cross-platform** - works identically on Linux, macOS, and Windows with no native addons required (ideal for cloud environments like Azure).
- **HTML and plain-text emails** - provide both `html` and `text` content and Nodemailer automatically builds the proper multipart message.
- **[Attachments](./message/attachments/)** and **[embedded images](./message/embedded-images/)** - include files and inline images in your messages.
- **Built-in TLS/STARTTLS encryption** - secure connections are handled automatically.
- **Multiple [transports](./transports/)** - send via [SMTP](./smtp/), [Sendmail](./transports/sendmail/), [Amazon SES](./transports/ses/), [streams](./transports/stream/), and more.
- **[DKIM signing](./dkim/)** and **[OAuth2 authentication](./smtp/oauth2/)** - enterprise-ready email authentication.
- **[Proxy support](./smtp/proxies/)** - route email through proxies for restricted network environments.
- **[Plugin API](./plugins/)** - extend functionality with [custom plugins](./plugins/create/) for advanced message processing.
- **[Ethereal.email](https://ethereal.email) integration** - generate test accounts instantly for [local development and testing](./guides/testing-with-ethereal).

## Requirements

Nodemailer 10 requires **Node.js 20 or later**. If you are on an older Node.js version, stay on the 9.x line. No additional system libraries, services, or build tools are needed. Nodemailer also runs in Deno 2, see [Using Deno](./guides/using-deno). To run it under the Node.js permission model (`node --permission`), see [Node.js permission model](./guides/node-permission-model).

The package ships both an ES module and a CommonJS build, so either import style works:

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";
```

</TabItem>
</Tabs>

TypeScript definitions are bundled with the package. `@types/nodemailer` is only for Nodemailer 9 and earlier, and installing it alongside Nodemailer 10 causes conflicting declarations, so remove it when you upgrade.

Every code example on this site has a **CommonJS** and an **ESM** tab. Pick the one that matches your project and the rest of the site follows that choice.

## Quick start

Sending an email with Nodemailer takes three steps:

1. **Create a transporter** - Configure your [SMTP server](./smtp/) or another supported [transport method](./transports/).
2. **Compose your message** - Define the sender, recipient(s), subject, and [content](./message/).
3. **Send the email** - Call `transporter.sendMail()` with your message options.

## Create a transporter

A **transporter** is an object that handles the connection to your email service and sends messages on your behalf. You create one transporter and reuse it for all your emails.

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// Create a transporter using SMTP
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // use STARTTLS (upgrade connection to TLS after connecting)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// Create a transporter using SMTP
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // use STARTTLS (upgrade connection to TLS after connecting)
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

</TabItem>
</Tabs>

The `createTransport(transport[, defaults])` function returns a reusable transporter instance.

| Parameter     | Type / Description                                                                                                                                                                                    |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **transport** | **Object, String, or Plugin**. Pass a configuration object (as shown above), a connection URL (for example, `"smtp://user:pass@smtp.example.com:587"`), or an already-configured transport plugin. |
| **defaults**  | _Object (optional)_. Default values that are automatically merged into every message sent through this transporter. Useful for setting a consistent `from` address or custom headers.                 |

:::tip Reuse your transporter
Create the transporter **once** when your application starts and reuse it for all emails. Creating a new transporter for each message wastes resources because each transporter opens network connections and may perform authentication.
:::

### Other transport types

- **SMTP** - see the [SMTP guide](./smtp/) for the full list of configuration options.
- **SES** - send via Amazon Simple Email Service using the [SES transport](./transports/ses/).
- **Sendmail** - pipe messages to the local sendmail binary using the [sendmail transport](./transports/sendmail/).
- **Stream/JSON** - generate RFC 822 messages as streams or JSON for testing using the [stream transport](./transports/stream/).
- **Plugins** - Nodemailer can send emails through any transport that implements the `send(mail, callback)` interface. See the [transport plugin documentation](./plugins/create/#transports) for details.

## Verify the connection (optional)

Before sending emails, you can verify that Nodemailer can connect to your SMTP server. This is useful for catching configuration errors early.

```javascript
try {
  await transporter.verify();
  console.log("Server is ready to take our messages");
} catch (err) {
  console.error("Verification failed:", err);
}
```

## Send a message {#send-a-message}

Once you have a transporter, send an email by calling `transporter.sendMail(message[, callback])`.

```javascript
try {
  const info = await transporter.sendMail({
    from: '"Example Team" <team@example.com>', // sender address
    to: "alice@example.com, bob@example.com", // list of recipients
    subject: "Hello", // subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // HTML body
  });

  console.log("Message sent: %s", info.messageId);
  // Preview URL is only available when using an Ethereal test account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
} catch (err) {
  console.error("Error while sending mail:", err);
}
```

### Parameters

| Parameter    | Description                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| **message**  | An object containing the email content and headers. See [Message configuration](./message/) for details. |
| **callback** | _(optional)_ A function with signature `(err, info) => {}`. If omitted, `sendMail` returns a Promise.    |

### Response object

The `info` object returned on success contains:

| Property         | Description                                                                        |
| ---------------- | ---------------------------------------------------------------------------------- |
| `messageId`      | The **Message-ID** header value assigned to the email.                             |
| `envelope`       | An object containing the [SMTP envelope](./smtp/envelope) addresses (`from` and `to`). |
| `accepted`       | An array of recipient addresses that the server accepted.                          |
| `rejected`       | An array of recipients that the server rejected, and of recipients that are [not valid addresses](./message/addresses#addresses-that-are-not-valid). |
| `rejectedErrors` | An array of error objects for each rejected recipient, with details about the rejection reason (only present if at least one recipient was rejected). |
| `response`       | The final response string received from the SMTP server.                           |
| `serverMessageId` | The **Message-ID** the server gave the message, when its final reply names one in a known format (Microsoft 365 and Outlook.com, Amazon SES). These servers replace the Message-ID header, so the delivered copy carries this value instead of `messageId`. Not set for other replies. |
| `ehlo`           | An array of the capability lines the server returned in its `EHLO` response, for example `['PIPELINING', '8BITMIME', 'SMTPUTF8', 'AUTH LOGIN PLAIN']`. Useful for checking whether an extension such as `DSN` is available. |
| `envelopeTime`   | Milliseconds spent on the envelope exchange (`MAIL FROM` and `RCPT TO`).            |
| `messageTime`    | Milliseconds spent streaming the message body after the envelope was accepted.      |
| `messageSize`    | The size of the transferred message in bytes.                                       |

These properties come from the SMTP transport. Other transports return what fits them, so the [stream transport](./transports/stream/) adds `message` and omits the SMTP-specific fields. With every transport, `rejected` and `rejectedErrors` are set when a recipient is not a valid address.

:::info Partial success
When a message has multiple recipients, it is considered **sent** as long as **at least one** recipient is a valid address and was accepted by the server. Check the `rejected` array to see which addresses failed.
:::

### Error handling

```javascript
try {
  const info = await transporter.sendMail(message);
  console.log("Message sent:", info.messageId);

  if (info.rejected.length > 0) {
    console.warn("Some recipients were rejected:", info.rejected);
  }
} catch (err) {
  switch (err.code) {
    case "ECONNECTION":
    case "ETIMEDOUT":
      console.error("Network error - retry later:", err.message);
      break;
    case "EAUTH":
      console.error("Authentication failed:", err.message);
      break;
    case "EENVELOPE":
      // err.rejected is only present when every recipient was refused
      console.error("Invalid envelope:", err.message, err.rejected || []);
      break;
    default:
      console.error("Send failed:", err.message);
  }
}
```

See the [Error reference](./errors) for a complete list of error codes.

## Transporter events

The transporter emits events you can listen for:

| Event   | Description                                                                                         |
| ------- | --------------------------------------------------------------------------------------------------- |
| `idle`  | Emitted when a [pooled](./smtp/pooled) transporter has capacity to accept more messages.           |
| `error` | Emitted when a transport-level error occurs (for example, a connection failure).                    |
| `token` | Emitted when a new [OAuth2](./smtp/oauth2) access token is generated. Useful for persisting tokens.|

```javascript
// Listen for OAuth2 token updates
transporter.on("token", (token) => {
  console.log("New access token for %s:", token.user, token.accessToken);
});
```

## Source and License

Nodemailer is open source software, licensed under the [MIT No Attribution (MIT-0)](./license) license. This means you can use it freely in any project without attribution requirements. Browse the source code on [GitHub](https://github.com/nodemailer/nodemailer).

## See Also

- [SMTP transport](./smtp/) - every connection, authentication, and TLS option the default transport accepts.
- [Message configuration](./message/) - the full list of message fields, from `from` and `to` through attachments and custom headers.
- [Testing with Ethereal](./guides/testing-with-ethereal) - send real messages to a throwaway inbox instead of to live recipients.
- [Error reference](./errors) - what each `err.code` means and how to recover from it.
- [Well-known services](./smtp/well-known-services) - use a provider name instead of a host and port.

---

Made with love by [Andris Reinman](https://github.com/andris9). Logo by Sven Kristjansen.

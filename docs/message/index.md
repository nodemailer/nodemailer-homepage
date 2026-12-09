---
title: Message configuration
sidebar_position: 2
description: Configure email message fields including from, to, subject, text, html, and attachments.
---

This page describes all available fields you can use when composing an email message with Nodemailer. Most emails only need a few basic fields, but advanced options are available when you need more control.

### Common fields

These are the fields you will use most often when sending emails:

- **from** - The email address of the sender. You can use a plain address like `'sender@server.com'` or include a display name like `'"Sender Name" <sender@server.com>'`. See [Address object](/message/addresses) for more formatting options.
- **to** - The recipients who will appear in the _To:_ field. Accepts a comma-separated string or an array of addresses.
- **cc** - The recipients who will appear in the _Cc:_ (carbon copy) field. Accepts a comma-separated string or an array of addresses.
- **bcc** - The recipients who will appear in the _Bcc:_ (blind carbon copy) field. These recipients receive the email but are hidden from other recipients. Accepts a comma-separated string or an array of addresses.
- **subject** - The subject line of the email.
- **text** - The plaintext version of the message body. Can be a string, Buffer, Stream, or an attachment-like object (for example, `{path: '/var/data/message.txt'}`).
- **html** - The HTML version of the message body. Can be a string, Buffer, Stream, or an attachment-like object (for example, `{path: 'http://example.com/email.html'}`).
- **attachments** - An array of attachment objects. See [Using attachments](/message/attachments) for details. You can also use attachments for [embedding images](/message/embedded-images) in your HTML content.

The following example shows a typical email using only the basic fields:

```javascript
const message = {
  from: "sender@server.com",
  to: "receiver@example.com",
  subject: "Hello World",
  text: "This is the plaintext version of the email.",
  html: "<p>This is the <strong>HTML version</strong> of the email.</p>",
};
```

### More advanced fields

The following sections cover additional options for fine-tuning your email messages.

##### Routing options

These options control how the email is addressed and how replies are handled:

- **sender** - An email address that will appear in the _Sender:_ field. This is typically used when the actual sender differs from the address in the _From:_ field (for example, when sending on behalf of someone else). In most cases, you should use **from** instead.
- **replyTo** - An email address that will appear in the _Reply-To:_ field. When recipients reply to your email, their response will be sent to this address instead of the _From:_ address.
- **inReplyTo** - The Message-ID of the email this message is replying to. This helps email clients thread conversations together.
- **references** - A list of Message-IDs that this email references. Can be an array of strings or a space-separated string. Used for threading related messages together.
- **envelope** - A custom SMTP envelope, if the automatically generated envelope is not suitable for your needs. See [SMTP envelope](/smtp/envelope) for details.
- **dsn** - Request [Delivery Status Notifications](/message/dsn) (RFC 3461) for this message. You can be notified when a message is delivered, delayed, or bounced.
- **requireTLSExtensionEnabled** - When set to `true`, the SMTP `REQUIRETLS` extension (RFC 8689) is used. This ensures TLS encryption is required for the entire delivery chain, not just the first hop. The connection must already be using TLS, and the server must advertise REQUIRETLS support. Can also be set inside the [envelope](/smtp/envelope) object.

##### Content options

These options provide additional ways to control the message content:

- **attachDataUrls** - When set to `true`, Nodemailer automatically converts `data:` URI images in your HTML content into embedded attachments. This is useful when your HTML contains inline images encoded as data URIs.
- **watchHtml** - An Apple Watch-specific HTML version of the message. Note that modern Apple Watches render standard `text/html` content well, so this field is rarely needed.
- **amp** - An AMP4EMAIL-specific HTML version of the message. Works the same way as `text` and `html`. See the [AMP example below](#amp-example) for usage, or read [this blog post](https://blog.nodemailer.com/2019/12/30/testing-amp4email-with-nodemailer/) for more details about sending and rendering AMP emails.
- **icalEvent** - An iCalendar event to include. The event is added both as a `text/calendar` alternative and as an `application/ics` attachment (named `invite.ics` by default). This is useful for sending calendar invitations. See [Calendar events](/message/calendar-events) for details.
- **alternatives** - An array of alternative content representations (in addition to the text and HTML parts). See [Using alternative content](/message/alternatives) for details.
- **encoding** - Sets the `Content-Transfer-Encoding` header for text parts (`text`, `html`, `watchHtml`, `amp`). Only `'base64'` and `'quoted-printable'` are applied as-is; any other value is ignored and Nodemailer falls back to automatic detection (`7bit` for plain ASCII content with short lines, otherwise quoted-printable or base64). This is different from `textEncoding`, which controls which encoding the automatic detection prefers.
- **raw** - An existing MIME message to send instead of generating a new one. Use this when you have a pre-built email message. See [Custom source](/message/custom-source) for details.
- **textEncoding** - Sets the preferred content-transfer-encoding to use when text content actually needs to be encoded. Valid values are `'quoted-printable'` or `'base64'`. Plain 7-bit ASCII content without overly long lines is still sent unencoded as `7bit`. By default, Nodemailer automatically chooses the best option: `quoted-printable` for content with mostly ASCII characters, and `base64` otherwise.

##### Header options

These options let you customize the email headers:

- **priority** - Sets the message importance level. Valid values are `'high'`, `'normal'` (the default), or `'low'`. Setting `'high'` or `'low'` adds the appropriate `X-Priority`, `X-MSMail-Priority`, and `Importance` headers to your message; for `'normal'` no priority headers are added.
- **headers** - Custom header fields to add to the message. Can be an object like `{"X-Key-Name": "key value"}` or an array for multiple values with the same key: `[{key: "X-Key-Name", value: "val1"}, {key: "X-Key-Name", value: "val2"}]`. See [Custom headers](/message/custom-headers) for more details.
- **messageId** - A custom Message-ID value for the email. If not provided, Nodemailer generates a random unique identifier automatically.
- **date** - The date to use for the email's Date header. If not provided, the current date and time (in UTC) is used. You can pass a Date object or a date string.
- **list** - A helper object for setting List-\* headers, commonly used for mailing list messages. See [List headers](/message/list-headers) for more details.
- **otp** - A one-time passcode for the `OTP-Token` header, which lets mail clients and browsers offer the code for autofill on the site it belongs to. Set it as `{code: "123456", origin: "https://example.com"}`. The code must be printable ASCII, and the origin must be an `https:` URL (or `http:` on `localhost` or a loopback address); a full URL is reduced to its origin, so `https://Example.com/login` becomes `https://example.com`. Invalid values fail the send with an [`EOTP`](/errors#eotp) error. The header is included in the DKIM signature by default. Keep the code in the message body as well, since most clients do not read the header yet. The header is defined by the IETF draft [draft-goto-otp-token](https://datatracker.ietf.org/doc/draft-goto-otp-token/), so its format may still change.

##### Security options

These options help protect your application when processing email data from untrusted sources:

- **disableFileAccess** - When set to `true`, prevents Nodemailer from reading files from the filesystem. Use this option when constructing emails from untrusted JSON data to prevent attackers from reading arbitrary files. If an attachment or message node attempts to read from a file path, the send operation will return an error. Note: If this option is also set in the transport configuration, the transport-level setting takes precedence.
- **disableUrlAccess** - When set to `true`, prevents Nodemailer from fetching content from URLs. This is useful for preventing server-side request forgery (SSRF) attacks when processing untrusted email data: by default Nodemailer fetches any URL, internal addresses included, and follows redirects to any host (see [Fetching URLs from untrusted input](/message/attachments#fetching-urls-from-untrusted-input)). Note: If this option is also set in the transport configuration, the transport-level setting takes precedence.
- **maxRecipients** - The largest number of envelope recipients this message may have, counting `to`, `cc`, and `bcc` together after deduplication. Defaults to `100000`; set it to `0` to remove the limit. A message over the limit fails with an [`EMAXRECIPIENTS`](/errors#emaxrecipients) error before anything is sent. This is a backstop against a runaway or hostile recipient list rather than a delivery policy, since RFC 5321 only asks a server to accept 100 recipients per message. Setting it in the transport configuration applies it to every message.

##### Advanced options

These options are rarely needed but provide fine-grained control over the generated MIME message:

- **normalizeHeaderKey** - A function to customize header key casing. The function receives the header key and value as arguments and should return the normalized key. Useful when you need specific header capitalization for compatibility with certain email systems.
- **boundaryPrefix** - A custom prefix for MIME boundary strings. Defaults to `'--_NmP'`. Boundaries separate different parts of a multipart message.
- **baseBoundary** - A shared base string used when generating unique MIME boundaries. Defaults to a random hex string. All boundaries in the message will be derived from this value.
- **newline** - Controls the line ending style in the generated message. Set to `'windows'` (or `'dos'`, `'win'`, `'\r\n'`) for Windows-style CRLF line endings, or `'unix'` (or `'linux'`, `'\n'`) for Unix-style LF line endings.
- **xMailer** - A custom value for the X-Mailer header, which typically identifies the software that generated the email. Nodemailer does not add an X-Mailer header unless this option is set; setting it to `false` only matters for cancelling a value inherited from the transport `defaults`.
- **dkim** - Per-message DKIM signing configuration that overrides the transport-level settings. See [DKIM signing](/dkim/) for details.
- **signal** - An `AbortSignal` that cancels this one send, for example `AbortSignal.timeout(30_000)`. On SMTP and pooled SMTP an abort removes a queued message or closes the connection delivering it, and the send fails with an [`EABORT`](/errors#eabort) error. Other transports honor the signal only until the message is handed to them. An abort does not prove that the server did not accept the message. Added in v10.5.0. See [Cancelling a send](/guides/cancelling-a-send).

The following example demonstrates setting a custom header and a specific date:

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "Custom Headers Example",
  text: "Hello!",
  headers: {
    "X-Custom-Header": "my custom value",
  },
  date: new Date("2000-01-01 00:00:00"),
};
```

You can also use a readable stream as the HTML content. When using streams, make sure to handle errors properly and clean up resources:

```javascript
const htmlStream = fs.createReadStream("content.html");
transporter.sendMail({ html: htmlStream }, function (err) {
  if (err) {
    // If an error occurred, check if the stream is still open and close it
    if (!htmlStream.closed) {
      htmlStream.destroy();
    }
  }
});
```

##### AMP example

AMP4EMAIL allows you to create interactive, dynamic emails. The following example shows how to include an AMP version of your email alongside the standard text and HTML versions. Email clients that support AMP will display the AMP content, while others will fall back to the HTML or plaintext versions:

```javascript
const message = {
  from: "Nodemailer <example@nodemailer.com>",
  to: "Nodemailer <example@nodemailer.com>",
  subject: "AMP4EMAIL message",
  text: "For clients with plaintext support only",
  html: "<p>For clients that do not support AMP4EMAIL or when AMP content is invalid</p>",
  amp: `<!doctype html>
    <html ⚡4email>
      <head>
        <meta charset="utf-8">
        <style amp4email-boilerplate>body{visibility:hidden}</style>
        <script async src="https://cdn.ampproject.org/v0.js"></script>
        <script async custom-element="amp-anim" src="https://cdn.ampproject.org/v0/amp-anim-0.1.js"></script>
      </head>
      <body>
        <p>Image: <amp-img src="https://cldup.com/P0b1bUmEet.png" width="16" height="16"/></p>
        <p>GIF (requires "amp-anim" script in header):<br/>
          <amp-anim src="https://cldup.com/D72zpdwI-i.gif" width="500" height="350"/></p>
      </body>
    </html>`,
};
```

## See Also

- [Addresses](/message/addresses) - every accepted form of `from`, `to`, `cc`, and `bcc`.
- [Attachments](/message/attachments) - attach files from strings, buffers, streams, paths, or URLs.
- [Custom headers](/message/custom-headers) - add or override headers on the message or an attachment.
- [SMTP envelope](/smtp/envelope) - send to addresses that differ from the visible headers.
- [Message Playground](/message/playground) - see how a message object renders before sending it.

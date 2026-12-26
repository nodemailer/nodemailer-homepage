---
title: List headers
sidebar_position: 7
description: Add RFC 2369 List-* headers for mailing list functionality like unsubscribe links.
---

Mailing lists use special [RFC 2369](https://www.rfc-editor.org/rfc/rfc2369) **`List-*` headers** (such as `List-Help`, `List-Unsubscribe`, and others) to help email clients display useful actions like "Unsubscribe" buttons. Instead of manually constructing these headers using the [custom headers](./custom-headers) option, you can use Nodemailer's **`list`** option to define them in a simple, declarative way.

## How it works

Add a `list` object to your `transporter.sendMail()` call. Each property name in this object corresponds to a `List-*` header. The property names are case-insensitive, so `help` creates a `List-Help` header, `unsubscribe` creates `List-Unsubscribe`, and so on.

### Value formats

| Value type                            | Result                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `string` or `URL`                     | A single URL. Nodemailer wraps it in angle brackets (`<...>`) and adds `mailto:` or `http://` if needed. |
| `{ url, comment }`                    | A URL with an optional human-readable comment displayed after it.                                       |
| `Array< string \| { url, comment } >` | Several URLs in a single header, separated by commas. List the preferred one first.                     |

Each `List-*` header is allowed only once per message, so Nodemailer never sends the same one twice. A value in `list` also replaces a header of the same name in the [`headers`](./custom-headers) option.

:::note Changed in v11.3.0
Before v11.3.0, an array produced a separate header for every entry, and only a nested array (`[[a, b]]`) combined the URLs into one header. Both forms now give the same single header.
:::

:::tip URL handling
Nodemailer automatically formats URLs for you:
- Email addresses like `admin@example.com` become `<mailto:admin@example.com>`
- URLs with a scheme are wrapped in angle brackets. Any `scheme://` URL is recognized, as well as `mailto:`, `tel:`, `sms:`, `sip:`, `sips:`, `xmpp:` and `news:`
- Other strings (including bare hostnames like `ftp.example.com`) are treated as domains and prefixed with `http://`
- Spaces become `%20`, non-ASCII domains are converted to Punycode and other non-ASCII characters are percent-encoded
- A string that is already written as in the header, such as `<https://example.com/u>, <mailto:u@example.com>`, is accepted too

Comments that are long or contain non-ASCII characters are automatically encoded for email compatibility.
:::

### One-click unsubscribe

Large mailbox providers such as Gmail and Yahoo require bulk senders to support one-click unsubscribe ([RFC 8058](https://www.rfc-editor.org/rfc/rfc8058)). Set `unsubscribePost` to `true` to add the header for it:

```javascript
list: {
  // List-Unsubscribe: <https://example.com/unsubscribe?id=123>, <mailto:unsubscribe@example.com>
  unsubscribe: ["https://example.com/unsubscribe?id=123", "unsubscribe@example.com"],

  // List-Unsubscribe-Post: List-Unsubscribe=One-Click
  unsubscribePost: true,
}
```

Nodemailer only adds the header. For one-click unsubscribe to work:

- `unsubscribe` must include an `https:` URL that identifies the recipient and the list
- that URL must unsubscribe the recipient on a `POST` request, without a login, a confirmation page or a redirect
- the message must have a valid [DKIM](/dkim/) signature that covers both headers. Nodemailer's own DKIM signer includes them by default

The `unsubscribePost` key requires Nodemailer 11.3.0 or later. With older versions, set `List-Unsubscribe-Post` through [custom headers](./custom-headers).

### Lists that do not allow posting

For an announcement list that subscribers can not post to, set `post` to `NO` (Nodemailer 11.3.0 or later):

```javascript
list: {
  // List-Post: NO (posting not allowed on this list)
  post: { url: "NO", comment: "posting not allowed on this list" },
}
```

### `List-ID` is formatted differently

[RFC 2919](https://www.rfc-editor.org/rfc/rfc2919) gives `List-ID` its own syntax: an optional quoted phrase followed by a bare list identifier in angle brackets, rather than the URL-and-parenthesised-comment shape of the other `List-*` headers. Nodemailer special-cases the `id` key to match, stripping any scheme you pass and moving the comment in front of the identifier:

```javascript
list: {
  // List-ID: "My List" <list.example.com>
  id: { url: "list.example.com", comment: "My List" },
}
```

| Input                                              | Generated header                       |
| -------------------------------------------------- | -------------------------------------- |
| `id: 'list.example.com'`                            | `List-ID: <list.example.com>`          |
| `id: { url: 'list.example.com', comment: 'My List' }` | `List-ID: "My List" <list.example.com>` |
| `id: { url: 'http://list.example.com' }`            | `List-ID: <list.example.com>`          |
| `id: 'My List <list.example.com>'`                  | `List-ID: "My List" <list.example.com>` |

A message has only one list identifier. If `id` is an array, the first value is used and the others are ignored.

Compare this with any other key, where the same input keeps the scheme and appends the comment in parentheses, for example `List-Unsubscribe: <http://list.example.com> (My List)`.

## Complete example

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

// 1. Create a transport (replace with your configuration)
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  auth: {
    user: "username",
    pass: "password",
  },
});

// 2. Send a message with various List-* headers
async function sendListMessage() {
  await transporter.sendMail({
    from: "sender@example.com",
    to: "recipient@example.com",
    subject: "List Message",
    text: "I hope no one unsubscribes from this list!",
    list: {
      // List-Help: <mailto:admin@example.com?subject=help>
      help: "admin@example.com?subject=help",

      // List-Unsubscribe: <http://example.com> (Comment)
      unsubscribe: {
        url: "http://example.com",
        comment: "Comment",
      },

      // Several URLs in a single List-Subscribe header:
      // List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
      subscribe: [
        "admin@example.com?subject=subscribe",
        {
          url: "http://example.com",
          comment: "Subscribe",
        },
      ],

      // List-Post: <mailto:admin@example.com?subject=post> (Post)
      post: {
        url: "admin@example.com?subject=post",
        comment: "Post",
      },
    },
  });

  console.log("List message sent");
}

sendListMessage().catch(console.error);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

// 1. Create a transport (replace with your configuration)
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  auth: {
    user: "username",
    pass: "password",
  },
});

// 2. Send a message with various List-* headers
async function sendListMessage() {
  await transporter.sendMail({
    from: "sender@example.com",
    to: "recipient@example.com",
    subject: "List Message",
    text: "I hope no one unsubscribes from this list!",
    list: {
      // List-Help: <mailto:admin@example.com?subject=help>
      help: "admin@example.com?subject=help",

      // List-Unsubscribe: <http://example.com> (Comment)
      unsubscribe: {
        url: "http://example.com",
        comment: "Comment",
      },

      // Several URLs in a single List-Subscribe header:
      // List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
      subscribe: [
        "admin@example.com?subject=subscribe",
        {
          url: "http://example.com",
          comment: "Subscribe",
        },
      ],

      // List-Post: <mailto:admin@example.com?subject=post> (Post)
      post: {
        url: "admin@example.com?subject=post",
        comment: "Post",
      },
    },
  });

  console.log("List message sent");
}

sendListMessage().catch(console.error);
```

</TabItem>
</Tabs>

### Resulting headers

The example above produces these email headers:

```txt
List-Help: <mailto:admin@example.com?subject=help>
List-Unsubscribe: <http://example.com> (Comment)
List-Subscribe: <mailto:admin@example.com?subject=subscribe>, <http://example.com> (Subscribe)
List-Post: <mailto:admin@example.com?subject=post> (Post)
```

Long header lines may be physically folded onto continuation lines in the generated message; this does not change their meaning.

## See Also

- [Custom headers](/message/custom-headers) - set any header the `list` option does not cover.
- [Message configuration](/message/) - where `list` sits among the message fields.
- [Addresses](/message/addresses) - the address forms these headers accept.
- [DKIM](/dkim/) - signing the headers a mailing list adds.
- [Delivery Status Notifications](/message/dsn) - bounce handling for list mail.

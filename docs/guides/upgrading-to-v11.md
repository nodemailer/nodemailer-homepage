---
title: Upgrading to v11
sidebar_position: 8
description: What changed in Nodemailer 11 - stricter email addresses, and reports for the ones that can not be used.
---

# Upgrading to v11

Nodemailer 11 changes one thing: how email addresses are read. If your addresses look like `john@example.com` or `John <john@example.com>`, you can upgrade without changes.

## Why it changed

Earlier versions searched a malformed value for something that looked like an address. Other programs could find a different address in the same value, so an application could approve `company.com` while the message went to another domain. This caused a series of security advisories.

Nodemailer 11 has a new parser that follows [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322). A value is an address as a whole, or it is not an address.

## What changed

### Some malformed addresses are no longer accepted

| Value                                 | v10                | v11       |
| ------------------------------------- | ------------------ | --------- |
| `john@example.com John`               | `john@example.com` | not valid |
| `<john@example.com> John`             | `john@example.com` | not valid |
| `john@example.com <jane@example.net>` | `jane@example.net` | not valid |
| `"john@example.com"`                  | `john@example.com` | not valid |
| `John <john@exam ple.com>`            | `john@exam`        | not valid |
| `john@example.com (work`              | `john@example.com` | not valid |

If you put an address into the display name, quote it: `"john@example.com" <jane@example.net>` is valid.

See [Addresses that are not valid](/message/addresses#addresses-that-are-not-valid) for the rules and for the mistakes that are still accepted.

### Address objects have to hold an address

In `{ name, address }`, the `address` value has to be an email address and nothing else. Earlier versions quoted whatever they were given, so `{ address: "john doe@example.com" }` was sent to `"john doe"@example.com`. If you need such an address, write it with the quotes: `{ address: '"john doe"@example.com' }`.

### Recipients that can not be used are reported

Earlier versions left them out without telling you. Now they are listed in `info.rejected` and `info.rejectedErrors`, with every transport:

```javascript
const info = await transporter.sendMail({
  from: "app@example.com",
  to: ["john@example.com", "jane@example.com Jane"],
  subject: "Hello",
  text: "Hello!",
});

console.log(info.rejected);
// [ 'jane@example.com Jane' ]
console.log(info.rejectedErrors[0].message);
// Invalid recipient "jane@example.com Jane"
```

If recipients were given and none of them is valid, `sendMail()` fails with an [`EENVELOPE`](/errors#eenvelope) error. This includes a recipient that is only a name, such as `to: "Undisclosed recipients"`. An empty group, `to: "Undisclosed recipients:;"`, is fine.

### A sender that is not valid fails the send

Earlier versions sent the message with an empty return path, or used the `replyTo` address instead. Now `sendMail()` fails with an `EENVELOPE` error. To use an empty return path on purpose, set [`envelope.from`](/smtp/envelope) to `false` or an empty string.

## What to check

1. **Error handling.** Handle `EENVELOPE` from `sendMail()`, and look at `info.rejected` even if you do not use SMTP.
2. **Stored addresses.** Run your saved senders and recipients through the parser and fix the ones that come back without an address:

   ```javascript
   import addressparser from "nodemailer/lib/addressparser";

   const broken = values.filter((value) =>
     addressparser(value, { flatten: true }).some((entry) => !entry.address)
   );
   ```

3. **Domain checks.** If you check the domain of an address yourself, [check the parsed result](/message/addresses#checking-addresses-from-user-input), not the input string. This applies to every version.
4. **Your own use of `addressparser`.** An entry that is not an address has an empty `address` and the original text in `name`, as before. More values end up this way now. This includes values that are not addresses at all, such as the URLs of a `List-Unsubscribe` header (`<mailto:unsubscribe@example.com>`), so do not use `addressparser` for these.

## See Also

- [Address object](/message/addresses) - the address formats and the rules for them.
- [SMTP envelope](/smtp/envelope) - set the return path and the recipients yourself.
- [Error reference](/errors) - every error code and what causes it.

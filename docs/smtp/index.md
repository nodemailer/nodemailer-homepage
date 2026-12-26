---
title: SMTP transport
sidebar_position: 3
description: Main transport in Nodemailer for delivering messages via the SMTP protocol.
---

SMTP is the main transport in Nodemailer for delivering messages. SMTP (Simple Mail Transfer Protocol) is also the standard protocol that email servers use to communicate with each other, making it truly universal. Almost every email delivery provider supports SMTP-based sending, even when they primarily advertise API-based sending. While APIs may offer additional features, they also create vendor lock-in. With SMTP, you can switch providers by changing your configuration object or connection URL.

## Creating a transport

To send emails via SMTP, create a transporter object by calling `nodemailer.createTransport()`:

<Tabs groupId="module-system">
<TabItem value="cjs" label="CommonJS">

```javascript
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport(options[, defaults]);
```

</TabItem>
<TabItem value="esm" label="ESM">

```javascript
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport(options[, defaults]);
```

</TabItem>
</Tabs>

- **`options`** - an object that defines the SMTP connection settings (detailed in the sections below).
- **`defaults`** - an optional object whose properties are merged into every [message](/message/) you send. This is useful for setting a common **from** address or other repeated values.

Instead of an options object, you can also pass a connection URL. Use the **smtp:** protocol for standard connections or **smtps:** for connections that use TLS from the start (typically port 465). The URL can also be supplied as the `url` property of the options object, in which case the remaining options are merged with the parsed URL values.

```javascript
// Pooled connection via TLS
const transporter = nodemailer.createTransport(
  "smtps://username:password@smtp.example.com/?pool=true"
);
```

Other settings go into the query of the URL. Since v11.3.1, only these parameters are used:

| Group                  | Parameters |
| ---------------------- | ---------- |
| Connection             | `service`, `name`, `localAddress`, `proxy`, `lmtp`, `connectionTimeout`, `greetingTimeout`, `socketTimeout`, `socketCloseTimeout`, `dnsTimeout`, `allowInternalNetworkInterfaces` |
| TLS and authentication | `servername`, `ignoreTLS`, `requireTLS`, `opportunisticTLS`, `authMethod`, `forceAuth` |
| `tls.*`                | `tls.rejectUnauthorized`, `tls.servername`, `tls.minVersion`, `tls.maxVersion`, `tls.ciphers`, `tls.ca`, `tls.cert`, `tls.key`, `tls.passphrase` and other TLS settings with a plain value |
| Pooling                | `pool`, `maxConnections`, `maxMessages`, `maxRequeues`, `rateLimit`, `rateDelta`, `idleTimeout` |
| Logging                | `logger`, `debug`, `transactionLog`, `component` |
| Messages               | `disableFileAccess`, `disableUrlAccess`, `maxRecipients`, `attachDataUrls` |

Any other option, for example `sendmail`, `streamTransport` or `dkim`, has to be set in the options object. A URL can not select another transport.

A parameter that needs a number is ignored if its value is not one.

Escape special characters in the user name and password with `encodeURIComponent()`. An unescaped `/`, `?` or `#` in a password ends the host early, and Nodemailer would connect to a different server:

```javascript
const url = `smtp://${encodeURIComponent(user)}:${encodeURIComponent(pass)}@smtp.example.com:587`;
```

Since v11.4.0:

- `smtp://` with port 465 uses TLS from the start. Add `?secure=false` if the server expects plain text on this port.
- A URL with only a user name uses the password from `auth` in the options object.

If you use the `url` property together with other options, the URL wins when both set the same option, but it can not weaken protections. If the options object turns on `secure`, `requireTLS`, `disableFileAccess` or `disableUrlAccess`, or limits `maxRecipients`, the URL can not undo it. The same goes for everything in `tls` except `tls.servername`.

### Values and warnings

Since v11.4.0, text in a boolean option is read as a boolean, both in a URL and in the options object, so you can pass values of environment variables as they are. `"true"`, `"yes"`, `"on"` and `"1"` mean `true`, and `"false"`, `"no"`, `"off"` and `"0"` mean `false`. Before, any text counted as `true`. An empty text means that the option is not set.

Nodemailer logs a warning about settings it can not use, for example an unknown `service`, a URL without a host or a misspelled URL parameter. It goes to the configured `logger`. Without one it is printed once per process with `process.emitWarning()`, under the name `NodemailerWarning`. The warnings do not include passwords.

### General options

| Name         | Type      | Default                         | Description                                                                                                                                                                         |
| ------------ | --------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `host`       | `string`  | `"localhost"`                   | The hostname or IP address of the SMTP server to connect to.                                                                                                                        |
| `port`       | `number`  | `587` (`465` if `secure: true`) | The port number to connect to.                                                                                                                                                      |
| `secure`     | `boolean` | `false` (auto-`true` for port 465) | If `true`, the connection uses TLS immediately upon connecting. Set this to `true` when connecting to port 465 (if `secure` is left unset and `port` is 465, it defaults to `true` automatically). For port 587 or 25, leave this as `false` and let STARTTLS upgrade the connection. |
| `service`    | `string`  | --                              | A shortcut to configure well-known email services like `"gmail"` or `"outlook"`. When set, this overrides `host`, `port`, and `secure` with predefined values. See the [well-known services list](/smtp/well-known-services). |
| `auth`       | `object`  | --                              | Authentication credentials (see [Authentication](#authentication) below).                                                                                                           |
| `authMethod` | `string`  | first advertised method         | The preferred SASL authentication method. Common values include `"PLAIN"`, `"LOGIN"`, and `"CRAM-MD5"`. If unset, the first method advertised by the server is used (falling back to `"PLAIN"`). |
| `customAuth` | `object`  | --                              | A map of custom SASL mechanism names to handler functions. See [Custom authentication](/smtp/customauth).                                                                            |
| `url`        | `string`  | --                              | Connection URL (same syntax as the string form of `createTransport()`); other options are merged with the parsed URL values.                                                         |

:::info
When you specify a hostname, Nodemailer resolves it using DNS before connecting (falling back to the OS resolver, which also consults **/etc/hosts**). If you use an IP address as `host`, you should also set `tls.servername` to the server's hostname so TLS certificate validation works correctly.
:::

### TLS options

| Name             | Type      | Default | Description                                                                                                                    |
| ---------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `secure`         | `boolean` | `false` (auto-`true` for port 465) | See **General options** above.                                                                                                 |
| `tls`            | `object`  | --      | Additional options passed directly to [Node.js `TLSSocket`](https://nodejs.org/api/tls.html#class-tlstlssocket). For example, `{ rejectUnauthorized: false }` to accept self-signed certificates. |
| `tls.servername` | `string`  | --      | The hostname to use for TLS certificate validation. Required when `host` is set to an IP address. Can also be set as a top-level `servername` option outside the `tls` object. |
| `ignoreTLS`      | `boolean` | `false` | If `true`, Nodemailer will not use STARTTLS even if the server advertises support for it. The connection remains unencrypted.  |
| `requireTLS`     | `boolean` | `false` | If `true`, Nodemailer requires a STARTTLS upgrade. If the server does not support STARTTLS, sending fails with an error.       |

:::info
Setting **`secure: false`** does **not** mean your emails are sent unencrypted. Most modern SMTP servers support [STARTTLS](https://datatracker.ietf.org/doc/html/rfc3207), which upgrades an unencrypted connection to an encrypted one after connecting. Nodemailer automatically uses STARTTLS when available, unless you explicitly disable it with `ignoreTLS: true`.
:::

### Connection options

| Name                | Default        | Description                                                                                                                                    |
| ------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`              | local hostname | The hostname sent in the `EHLO` (or `HELO`) greeting. The server uses this to identify your client. Defaults to your machine's hostname if it is a fully-qualified domain name; otherwise `[127.0.0.1]` is used.      |
| `localAddress`      | --             | The local network interface to bind when making the connection. Useful when your machine has multiple network interfaces.                      |
| `connectionTimeout` | 120000 ms      | How long (in milliseconds) setting up the connection may take as a whole: the DNS lookup, a proxy handshake, the TCP connection, TLS, the server greeting and a STARTTLS upgrade. |
| `greetingTimeout`   | 30000 ms       | How long to wait (in milliseconds) for the server greeting, and for a STARTTLS handshake, within the time `connectionTimeout` leaves.            |
| `socketTimeout`     | 600000 ms      | How long a connection can remain idle (in milliseconds) before Nodemailer closes it. The default is 10 minutes.                                |
| `dnsTimeout`        | 30000 ms       | Maximum time (in milliseconds) for the DNS lookup as a whole. The IPv4 and IPv6 lookups run at the same time.                                  |
| `dnsTtl`            | 300000 ms      | DNS lookup results are cached for 5 minutes. This TTL is currently not configurable for the SMTP transport.                                    |
| `lmtp`              | `false`        | If `true`, use the LMTP (Local Mail Transfer Protocol) instead of SMTP. LMTP is typically used for local mail delivery.                        |
| `opportunisticTLS`               | `false`        | If `true`, Nodemailer continues with an unencrypted connection when STARTTLS upgrade fails, instead of aborting. Authentication is then skipped over the unencrypted connection unless `forceAuth` is set. |
| `forceAuth`                      | `false`        | If `true`, attempt authentication even when the server does not advertise AUTH capability. Some misconfigured servers require this.            |
| `allowInternalNetworkInterfaces` | `false`        | If `true`, internal (loopback) network interfaces are also counted when Nodemailer determines whether the machine supports IPv4/IPv6 lookups. By default, an address family is only resolved if the machine has at least one non-internal interface of that family (relevant for offline or loopback-only environments). |

### Debug options

| Name             | Type                 | Description                                                                                                                                  |
| ---------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `logger`         | `object` / `boolean` | Set to `true` to enable console logging, or pass a [Bunyan](https://github.com/trentm/node-bunyan)-compatible logger instance for custom logging. Set to `false` or leave unset to disable logging. |
| `debug`          | `boolean`            | If `true`, logs the raw SMTP protocol traffic (commands and responses) **and the transmitted message content**. When `false`, only high-level transaction events are logged.         |
| `transactionLog` | `boolean`            | If `true`, logs SMTP commands and responses like `debug`, but without the message content - lighter logging suitable for production. |
| `component`      | `string`             | The component name used in log output (e.g., `'smtp-transport'`, `'smtp-pool'`). Useful when running multiple transporters to identify which one generated a log entry. |

**Custom logger**

If you want to use a logging library like [Pino](https://github.com/pinojs/pino) or another custom logger, you can wrap it in a Nodemailer-compatible logger object. The logger should implement methods for each log level: `trace`, `debug`, `info`, `warn`, `error`, and `fatal`; if a level method is missing, Nodemailer falls back to another available level method instead of throwing.

```js
const smtpLogger = {};

// Set up logger wrapper for each log level
for (let level of ['trace', 'debug', 'info', 'warn', 'error', 'fatal']) {
    smtpLogger[level] = (data, message, ...args) => {
        if (args && args.length) {
            message = util.format(message, ...args);
        }
        data.msg = message;
        data.src = 'nodemailer';
        if (typeof pinoLogger[level] === 'function') {
            pinoLogger[level](data);
        } else {
            pinoLogger.debug(data);
        }
    };
}

nodemailer.createTransport({
    // ... other options
    logger: smtpLogger
})
```

### Security options

These options restrict how Nodemailer handles attachments and content sources:

| Name                | Type      | Description                                                                                                   |
| ------------------- | --------- | ------------------------------------------------------------------------------------------------------------- |
| `disableFileAccess` | `boolean` | If `true`, prevents Nodemailer from reading attachment content from the filesystem (paths like `/path/to/file.pdf`). |
| `disableUrlAccess`  | `boolean` | If `true`, prevents Nodemailer from fetching attachment content from URLs (like `https://example.com/file.pdf`).  |
| `maxRecipients`     | `number`  | The largest number of envelope recipients a message may have, applied to every message sent through this transporter. Defaults to `100000`, and `0` removes the limit. See [maxRecipients](/message/#security-options). |

### Pooling options

Connection pooling keeps multiple SMTP connections open to send messages faster. See [Pooled SMTP](/smtp/pooled) for the complete list of pooling options. The most important option is:

| Name   | Type      | Description                                                                                      |
| ------ | --------- | ------------------------------------------------------------------------------------------------ |
| `pool` | `boolean` | If `true`, enables connection pooling. Pooled connections are reused for multiple messages.      |

### Proxy options

You can route SMTP connections through HTTP or SOCKS proxies. Read more in [Using proxies](/smtp/proxies).

## Examples {#examples}

### 1. Single connection

This is the simplest configuration. A new SMTP connection is created for each message you send. The connection starts unencrypted but is automatically upgraded via STARTTLS if the server supports it.

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false, // Start unencrypted, upgrade via STARTTLS
  auth: {
    user: "username",
    pass: "password",
  },
});
```

### 2. Pooled connections

For better performance when sending multiple messages, use connection pooling. This keeps connections open and reuses them, avoiding the overhead of establishing a new connection for each message.

```javascript
const transporter = nodemailer.createTransport({
  pool: true,
  host: "smtp.example.com",
  port: 465,
  secure: true, // Use TLS from the start (required for port 465)
  auth: {
    user: "username",
    pass: "password",
  },
});
```

### 3. Allow self-signed certificates

In development environments or internal networks, you may need to connect to servers using self-signed certificates. Disable certificate validation with `rejectUnauthorized: false`. Note that this reduces security and should not be used in production.

```javascript
const transporter = nodemailer.createTransport({
  host: "my.smtp.host",
  port: 465,
  secure: true,
  auth: {
    user: "username",
    pass: "password",
  },
  tls: {
    // Accept self-signed or invalid certificates
    rejectUnauthorized: false,
  },
});
```

## Authentication {#authentication}

Most SMTP servers require authentication before accepting messages. Nodemailer supports several authentication methods.

If you omit the **auth** object entirely, Nodemailer attempts to send without authentication. This works only with servers that allow unauthenticated sending (typically internal relay servers).

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
});
```

### Login

The most common authentication method uses a username and password. Nodemailer automatically selects a mechanism supported by the server (preferring PLAIN, then LOGIN, then CRAM-MD5); use the `authMethod` option to force a specific one.

```javascript
auth: {
  type: "login", // Optional, this is the default
  user: "username",
  pass: "password",
}
```

### OAuth 2.0

For services like Gmail or Outlook that support OAuth 2.0, you can authenticate using an access token instead of a password. This is more secure because you do not need to store your password.

```javascript
auth: {
  type: "oauth2",
  user: "user@example.com",
  accessToken: "generated_access_token",
  expires: 1484314697598, // Token expiration timestamp in milliseconds
}
```

See the dedicated [OAuth 2.0 guide](/smtp/oauth2) for complete setup instructions, including how to automatically refresh tokens. If you need to use an authentication protocol that Nodemailer does not support natively, you can implement a [custom authentication handler](/smtp/customauth) (see the [NTLM handler](https://github.com/nodemailer/nodemailer-ntlm-auth) for an example).

## Verifying the configuration

Before sending your first email, you can test whether your SMTP configuration is correct using **`transporter.verify()`**. This method attempts to connect to the server and authenticate without sending any message.

```javascript
// Using async/await
try {
  await transporter.verify();
  console.log("Server is ready to take our messages");
} catch (err) {
  console.error("Verification failed", err);
}

// Using callbacks
transporter.verify((error, success) => {
  if (error) {
    console.error(error);
  } else {
    console.log("Server is ready to take our messages");
  }
});
```

The `verify()` method tests DNS resolution, the TCP connection, TLS upgrade (if applicable), and authentication. However, it does **not** verify whether the server will accept messages from a specific sender address - that can only be determined when you actually send a message, and depends on the server's policies.

## See Also

- [Message configuration](/message/) - the message object you pass to `sendMail()`.
- [Well-known services](/smtp/well-known-services) - use a provider name instead of host and port.
- [Pooled connections](/smtp/pooled) - reuse connections for high-volume sending.
- [OAuth2](/smtp/oauth2) - authenticate with tokens instead of a password.
- [Error reference](/errors) - what each connection and authentication error means.

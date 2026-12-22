---
title: Error reference
sidebar_position: 9
description: Every Nodemailer error code, what triggers it, and how to resolve it.
---

This page documents all error codes and error types that Nodemailer and related packages can produce. Understanding these errors will help you diagnose issues and implement proper error handling in your application.

## Error object structure

When Nodemailer encounters an error, it creates an Error object with additional properties that provide context about what went wrong.

| Property       | Type     | Description                                                                                          |
| -------------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `message`      | `string` | A human-readable description of the error.                                                           |
| `code`         | `string` | An error code that identifies the type of error (such as `ECONNECTION` or `EAUTH`).                  |
| `command`      | `string` | The SMTP command that was being executed when the error occurred (such as `CONN`, `AUTH LOGIN`).     |
| `response`     | `string` | The raw response string from the SMTP server, if available.                                          |
| `responseCode` | `number` | The numeric SMTP response code from the server (such as `535` for authentication failure).           |
| `permanent`    | `boolean` | Set on every error that carries `responseCode`, from the reply class: `true` when the server rejected the message for good (a `5xx` reply other than `503`), `false` when the same message may be accepted on a later attempt (a `4xx` reply, a `503`, or an unexpected `2xx` or `3xx` reply). Not set when no server reply was received, see [Permanent and transient failures](#permanent-and-transient-failures). |
| `originalCode` | `string` | The code of the system error that Nodemailer replaced with its own (such as `ECONNREFUSED` for an `ESOCKET` error). |
| `timeoutType`  | `string` | For `ETIMEDOUT` errors, which wait ran out: `CONNECT_TIMEOUT`, `GREETING_TIMEOUT`, `UPGRADE_TIMEOUT` or `SOCKET_TIMEOUT`. |

Example error object:

```javascript
{
  message: 'Invalid login: 535 5.7.8 Authentication failed',
  code: 'EAUTH',
  command: 'AUTH PLAIN',
  response: '535 5.7.8 Authentication failed',
  responseCode: 535
}
```

## Error codes

Nodemailer uses specific error codes to categorize different types of failures. These codes are set on the `error.code` property.

### Quick reference

| Code | Category | Description |
| ---- | -------- | ----------- |
| `ECONNECTION` | Connection | Connection closed unexpectedly |
| `ETIMEDOUT` | Connection | Connection or operation timed out |
| `EDNS` | Connection | DNS resolution failed |
| `ESOCKET` | Connection | Socket-level error |
| `ETLS` | TLS/Security | TLS handshake or STARTTLS failed |
| `EREQUIRETLS` | TLS/Security | REQUIRETLS not supported (RFC 8689) |
| `EAUTH` | Authentication | Authentication failed |
| `ENOAUTH` | Authentication | Authentication not provided |
| `EOAUTH2` | Authentication | OAuth2 token error |
| `EENVELOPE` | Envelope | Invalid mail envelope |
| `EMAXRECIPIENTS` | Envelope | Recipient count exceeds maxRecipients |
| `EMESSAGE` | Message | Message delivery error |
| `EABORT` | Message | Send cancelled through its `signal` |
| `EOTP` | Message | Invalid `otp` message property |
| `ESTREAM` | Stream | Stream processing error |
| `EPROTOCOL` | Protocol | Invalid SMTP server response |
| `EMAXLIMIT` | Pool | Pool resource limit reached |
| `ECONFIG` | Configuration | Invalid configuration |
| `EPROXY` | Proxy | Proxy connection error |
| `EFILEACCESS` | Content | File access rejected |
| `EURLACCESS` | Content | URL access rejected |
| `EFETCH` | Content | HTTP fetch error |
| `ESENDMAIL` | Transport | Sendmail command error |
| `ESES` | Transport | AWS SES error |
| `ERR_ACCESS_DENIED` | Runtime | Denied by the Node.js permission model |

### Connection errors

#### ECONNECTION

A general connection error occurred. This typically happens when:

- The connection to the SMTP server failed to establish
- The connection was closed unexpectedly during a transaction
- The server terminated the connection (response code 421)
- Creating the socket failed (runtime socket errors are reported as `ESOCKET` instead)

**Common causes:**
- Incorrect hostname or port configuration
- Firewall blocking the connection
- Server is down or unreachable
- Network connectivity issues

**Troubleshooting:**
- Verify the `host` and `port` settings in your transport configuration
- Check if your network allows outbound connections on the specified port
- Try using `telnet hostname port` to test basic connectivity
- Ensure the SMTP server is running and accepting connections

#### ETIMEDOUT

The operation timed out. This can occur in several scenarios:

- Connection timeout (`timeoutType: 'CONNECT_TIMEOUT'`): setting up the connection, from the DNS lookup and any proxy handshake to the TCP and TLS connection, took longer than `connectionTimeout`
- Greeting timeout (`timeoutType: 'GREETING_TIMEOUT'`): the server did not send its greeting within `greetingTimeout`, or within what was left of `connectionTimeout`
- Upgrade timeout (`timeoutType: 'UPGRADE_TIMEOUT'`): a STARTTLS handshake did not finish within the same limits
- Socket timeout (`timeoutType: 'SOCKET_TIMEOUT'`): no activity on the connection for too long

**Default timeout values:**
- Connection timeout: 2 minutes (120000 ms)
- Greeting timeout: 30 seconds (30000 ms)
- Socket timeout: 10 minutes (600000 ms)

**Troubleshooting:**
- Increase timeout values in your transport configuration if network is slow
- Check for network latency issues between your server and the SMTP server
- Verify that the SMTP server is responsive

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  connectionTimeout: 60000, // 1 minute
  greetingTimeout: 30000,   // 30 seconds
  socketTimeout: 300000,    // 5 minutes
});
```

#### EDNS

DNS resolution failed. The hostname could not be resolved to an IP address.

**Common causes:**
- Incorrect hostname (typo in the domain name)
- DNS server is unreachable
- The domain does not exist

**Troubleshooting:**
- Verify the hostname is correct
- Test DNS resolution: `nslookup smtp.example.com`
- Check your DNS server configuration

#### ESOCKET

A low-level socket error occurred. This is typically an error passed through from Node.js net or tls modules.

**Common causes:**
- Network interruption during communication
- Connection reset by peer (ECONNRESET)
- Broken pipe (EPIPE)

### TLS/SSL errors

#### ETLS

A TLS-related error occurred. This can happen during:

- Initial TLS connection (when using `secure: true` with port 465)
- STARTTLS upgrade (when upgrading from unencrypted to encrypted connection)
- TLS certificate validation

**Common causes:**
- Invalid or self-signed TLS certificate
- Certificate hostname mismatch
- TLS version incompatibility
- STARTTLS command failed

**Troubleshooting:**
- For self-signed certificates in development, use `tls: { rejectUnauthorized: false }`
- Ensure the server certificate is valid and not expired
- Set `tls.servername` if connecting via IP address
- Check if the server supports your TLS version

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 465,
  secure: true,
  tls: {
    // Do not fail on invalid certs (use only in development!)
    rejectUnauthorized: false,
    // Specify server name for SNI
    servername: "smtp.example.com",
  },
});
```

### Authentication errors

#### EAUTH

Authentication failed. The server rejected the provided credentials or authentication method.

**Common causes:**
- Incorrect username or password
- Account is locked or disabled
- Authentication method not supported by server
- OAuth2 token expired or invalid
- Two-factor authentication enabled without app-specific password

**The `command` property indicates which authentication step failed:**
- `AUTH LOGIN` - LOGIN authentication method
- `AUTH PLAIN` - PLAIN authentication method
- `AUTH CRAM-MD5` - CRAM-MD5 authentication method
- `AUTH XOAUTH2` - OAuth2 authentication

**Troubleshooting:**
- Verify your username and password are correct
- For Gmail, use an App Password if 2FA is enabled
- For OAuth2, ensure your access token is valid and not expired
- Check if the server supports your chosen authentication method

```javascript
// Using App Password for Gmail
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: "your.email@gmail.com",
    pass: "your-16-char-app-password", // Not your regular password!
  },
});
```

#### ENOAUTH

Authentication credentials were not provided when the server requires authentication (and `forceAuth` option is set).

**Troubleshooting:**
- Add the `auth` object to your transport configuration
- Ensure both `user` and `pass` properties are set

#### EOAUTH2

An OAuth2-specific error occurred during token generation or refresh.

**Common causes:**
- Missing required options (`privateKey` and `user` for service accounts)
- Refresh token is invalid or revoked
- JWT signing failed
- OAuth server returned an error response
- No access token in server response

**Troubleshooting:**
- Verify your OAuth2 credentials are correct
- Check if the refresh token is still valid
- For service accounts, ensure the private key is properly formatted
- Review the error message for specific OAuth server error details

```javascript
// OAuth2 configuration example
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    type: "OAuth2",
    user: "your.email@gmail.com",
    clientId: "your-client-id",
    clientSecret: "your-client-secret",
    refreshToken: "your-refresh-token",
  },
});
```

### Envelope errors

#### EENVELOPE

The message envelope is invalid. This relates to the MAIL FROM and RCPT TO commands.

**Common causes:**
- No recipients defined (empty `to`, `cc`, and `bcc`)
- The sender is [not a valid address](/message/addresses#addresses-that-are-not-valid)
- None of the recipients is a valid address
- All recipients were rejected by the server
- Server rejected the sender address
- An internationalized address was rejected by the server despite SMTPUTF8 being used

**Error scenarios:**
- `No recipients defined` - No valid recipients in the envelope
- `Invalid sender` - The `from` value is not a valid address. The message is not sent
- `Invalid recipient` - A recipient is not a valid address. Reported in `info.rejectedErrors` while the message goes to the other recipients
- `Can't send mail - none of the recipients is a valid address` - Recipients were given, but none of them can be used
- `Can't send mail - all recipients were rejected` - Server rejected every recipient
- `Mail command failed` - Server rejected the sender address
- `Recipient command failed` - Server rejected a recipient address
- `Data command failed` - Server rejected the DATA command
- `Internationalized mailbox name not allowed` - The SMTPUTF8 extension was used for a Unicode address, but the server still rejected it (response code 550 for the sender, or 553 for a recipient)

**Troubleshooting:**
- Ensure at least one recipient is specified
- Look at the value quoted in the error message. An address must not have text after it, a second address in front of it, or a space in its domain
- Check server logs for why addresses were rejected
- For rejected recipients, check the `rejected` and `rejectedErrors` arrays in the error (these are only attached when every recipient was rejected). Errors with `command: 'API'` come from Nodemailer, before anything was sent to the server

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  if (err.code === 'EENVELOPE') {
    console.log('Rejected recipients:', err.rejected);
    console.log('Rejection details:', err.rejectedErrors);
  }
}
```

#### EMAXRECIPIENTS

The message has more recipients than `maxRecipients` allows. Recipients that are not valid addresses count as well. The check runs after the envelope is built and before the transport is given the message, so nothing is sent.

Recipients are counted across `to`, `cc`, and `bcc` together, after duplicates are removed. The limit defaults to `100000` and can be set per message or on the transporter; `0` removes it. See [maxRecipients](/message/#security-options).

**Error scenario:**
- `Message has N recipients, which is over the M allowed by maxRecipients`

**Troubleshooting:**
- Split the recipient list across several messages, which is what most providers expect in any case. RFC 5321 only asks a server to accept 100 recipients per message.
- Raise `maxRecipients` if the large list is intentional, or set it to `0` to remove the limit.
- If the count is higher than you expect, check for the same address appearing in more than one field, and remember that `bcc` recipients are counted too.

```javascript
try {
  await transporter.sendMail({ ...message, maxRecipients: 500 });
} catch (err) {
  if (err.code === 'EMAXRECIPIENTS') {
    console.error('Recipient list too large:', err.message);
  }
}
```

### Message errors

#### EMESSAGE

The message content is invalid or was rejected by the server.

**Common causes:**
- Empty message body
- Message size exceeds server limit
- Server rejected the message after DATA command
- Message content violated server policies

**Troubleshooting:**
- Ensure message has content (text or html body)
- Check if message size exceeds the server's SIZE limit
- Review message content for policy violations (spam filters, etc.)

#### EOTP

The [`otp`](/message/#header-options) message property can not be turned into an `OTP-Token` header. The check runs while the message is built, so nothing is sent.

**Error scenarios:**
- `The otp code must be a non-empty string of printable ASCII characters`
- `The otp origin must be an absolute https URL`
- `The otp origin must be an https URL, or an http URL on a loopback host`

**Troubleshooting:**
- Pass the code as a string, not a number, so leading zeros are kept.
- Pass the origin with its scheme and without a user name or password, for example `https://example.com` rather than `example.com`.
- Use `http:` only for local development on `localhost` or a loopback address.

#### EABORT

The send was cancelled because the [`signal`](/guides/cancelling-a-send) passed in the message options aborted. The error is named `AbortError`, and its `cause` is the signal's `reason`. Added in v10.5.0.

**Error scenarios:**
- `Message sending aborted`

**Troubleshooting:**
- Check `err.cause` to see why the signal aborted, for example a `TimeoutError` from `AbortSignal.timeout()`.
- Do not resend the message automatically. An abort that lands while the message data is being sent, or while waiting for the server's final reply, does not mean the server rejected the message, so a resend may deliver it twice.

### Stream errors

#### ESTREAM

An error occurred while reading the message stream. This typically happens when using streams for message content or attachments.

**Common causes:**
- Source stream emitted an error
- A content stream was already read to the end or destroyed before Nodemailer got to it. A stream can be used for one message only
- A content stream was destroyed before it ended
- File not found when using file path for attachment
- Network error when fetching URL content

**Troubleshooting:**
- Verify file paths exist and are readable
- Handle stream errors before passing to Nodemailer
- Check network connectivity for URL-based content

### Protocol errors

#### EPROTOCOL

The server response did not follow the expected SMTP protocol format.

**Common causes:**
- Invalid greeting response (not starting with 220)
- Invalid HELO (or LMTP LHLO) response (a failed EHLO falls back to HELO or produces `ECONNECTION` instead)
- Unexpected response to a command
- Server is not actually an SMTP server

**Troubleshooting:**
- Verify you are connecting to an SMTP server (not HTTP, IMAP, etc.)
- Check the port number is correct for SMTP
- Review server logs for protocol issues

### Pool-specific errors

#### EMAXLIMIT

A pooled connection reached the `maxMessages` limit (default 100) and was closed with the message `Resource exhausted`. This is normally handled internally by the pool - the connection is replaced with a fresh one.

**Troubleshooting:**
- Increase `maxMessages` in the pool configuration if connections are recycled too aggressively

Note that the `Reached maximum number of retries after connection was closed` failure (controlled by the `maxRequeues` pool option) is a plain `Error` without an error code.

### Configuration errors

#### ECONFIG

The transport configuration is invalid or uses a deprecated format.

**Common causes:**
- Using legacy SES configuration format (pre-v7.0.0)
- Invalid transport options
- A `signal` message option that is not an `AbortSignal` (`The signal option must be an AbortSignal`)

**Troubleshooting:**
- Update your configuration to use the current API format
- For SES, use `@aws-sdk/client-sesv2` instead of the legacy SDK
- Review the Nodemailer documentation for current options

### Proxy errors

#### EPROXY

An error occurred while connecting through a proxy server.

**Common causes:**
- Invalid proxy URL or configuration
- Proxy server returned an error response
- SOCKS module not loaded for SOCKS proxy
- Unknown proxy protocol

**Troubleshooting:**
- Verify your proxy URL is correct (e.g., `http://proxy.example.com:3128`)
- For SOCKS proxies, ensure the `socks` module is installed
- Check proxy server logs for connection issues

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  proxy: "http://proxy.example.com:3128",
});
```

### Content access errors

#### EFILEACCESS

File access was rejected because `disableFileAccess` option is enabled.

**When this occurs:**
- Attempting to use a file path for attachment content when `disableFileAccess: true`
- This is a security feature to prevent reading local files

**Troubleshooting:**
- If you need file attachments, set `disableFileAccess: false` (default)
- Use Buffer or stream content instead of file paths

```javascript
// This will throw EFILEACCESS if disableFileAccess is true
const message = {
  attachments: [{ path: "/path/to/file.pdf" }],
};

// Safe alternative - use content directly
const message = {
  attachments: [{ content: fs.readFileSync("/path/to/file.pdf") }],
};
```

#### EURLACCESS

URL access was rejected because `disableUrlAccess` option is enabled.

**When this occurs:**
- Attempting to use a URL for attachment content when `disableUrlAccess: true`
- This is a security feature to prevent fetching remote content

**Troubleshooting:**
- If you need URL-based attachments, set `disableUrlAccess: false` (default)
- Fetch the content yourself and pass it as a Buffer

```javascript
// This will throw EURLACCESS if disableUrlAccess is true
const message = {
  attachments: [{ href: "https://example.com/file.pdf" }],
};
```

#### EFETCH

An HTTP fetch error occurred when retrieving remote content.

**Common causes:**
- Network error while fetching URL content
- HTTP request timeout, or a response larger than 64 MB (see the [limits](/message/attachments#what-the-built-in-http-client-is-for))
- Invalid status code from server
- More than 5 redirects, or a redirect pointing at a non-HTTP(S) URL
- A redirect from `https:` to `http:`, since v11.1.0
- Any redirect from an OAuth2 token endpoint, since v11.0.2
- TLS certificate validation failure on an `https:` URL (self-signed, expired, or hostname mismatch)

**Troubleshooting:**
- Verify the URL is accessible
- Check network connectivity
- Ensure the server returns a successful status code
- For an internal host with a private CA, pin it with the per-attachment [`tls` option](/message/attachments#fetching-over-https) rather than disabling validation

The error carries a `sourceUrl` property naming the URL that failed, which is useful when a message has several remote attachments. Since v11.1.0 the user name, password and query are left out of it and of the error message, so that credentials and signed URLs do not end up in logs.

### TLS extension errors

#### EREQUIRETLS

The REQUIRETLS extension (RFC 8689) was requested but not supported by the server.

**When this occurs:**
- `requireTLSExtensionEnabled: true` is set in the message options
- The SMTP server does not advertise REQUIRETLS capability
- The connection is not TLS-encrypted (error: `REQUIRETLS can only be used over TLS connections (RFC 8689)`) - REQUIRETLS can only be requested on a connection that is already secured

**Troubleshooting:**
- Check if your SMTP server supports RFC 8689 REQUIRETLS
- Remove `requireTLSExtensionEnabled` option if the server does not support it
- Use a server that supports REQUIRETLS for high-security email delivery

```javascript
const message = {
  from: "sender@example.com",
  to: "recipient@example.com",
  subject: "Secure message",
  text: "This requires TLS throughout delivery",
  requireTLSExtensionEnabled: true, // Requires server support
};
```

### Transport-specific errors

#### ESENDMAIL

An error occurred with the sendmail transport.

**Common causes:**
- Sendmail process exited with a non-zero code (exit code 127 typically means an invoked wrapper script could not find sendmail)
- Invalid envelope addresses (addresses starting with `-`)
- Spawning returned no process handle (`sendmail was not found`); note that a missing binary usually surfaces as a `spawn ... ENOENT` system error without the `ESENDMAIL` code

**Troubleshooting:**
- Verify sendmail is installed and in the system PATH
- Check the sendmail path configuration
- Ensure envelope addresses are valid

```javascript
const transporter = nodemailer.createTransport({
  sendmail: true,
  path: "/usr/sbin/sendmail", // Explicit path if needed
});
```

#### ESES

Reserved for AWS SES transport errors. In practice, errors from the SES transport are raw AWS SDK errors passed through unchanged - inspect `err.name` (or `err.Code`) for AWS error identifiers rather than `err.code`.

### Runtime permission errors

#### ERR_ACCESS_DENIED

The [Node.js permission model](/guides/node-permission-model) denied an operation. This is the code Node.js sets, and Nodemailer keeps it instead of the code of the step that failed (`EDNS`, `ESOCKET`, `EFETCH`, `ESTREAM`), so a missing grant is easy to tell apart from a real network or file problem.

**Common causes:**
- The process runs with `--permission` on Node.js 25 or later without `--allow-net`, and Nodemailer tries to connect to an SMTP server or fetch a URL
- An attachment or other content is loaded with `path` from a file that `--allow-fs-read` does not cover
- The sendmail transport is used without `--allow-child-process`

**Troubleshooting:**
- Read `err.message`, it names the flag that is missing
- Add the grant listed for the feature in the [permission model guide](/guides/node-permission-model#permissions)

Nodemailer 10.0.16 and earlier report these errors with the code of the step that failed. The message contains `ERR_ACCESS_DENIED` there as well.

## SMTP response codes

When communicating with SMTP servers, you may receive numeric response codes. The `responseCode` property on errors contains this value.

### Success codes (2xx)

| Code | Meaning                                       |
| ---- | --------------------------------------------- |
| 220  | Service ready                                 |
| 221  | Service closing transmission channel          |
| 235  | Authentication successful                     |
| 250  | Requested mail action completed               |
| 251  | User not local; will forward                  |
| 252  | Cannot VRFY user, but will accept message     |
| 354  | Start mail input                              |

### Temporary failure codes (4xx)

These indicate temporary failures. The operation may succeed if retried later.

| Code | Meaning                                                |
| ---- | ------------------------------------------------------ |
| 421  | Service not available, closing transmission channel    |
| 450  | Requested mail action not taken: mailbox unavailable   |
| 451  | Requested action aborted: local error in processing    |
| 452  | Requested action not taken: insufficient storage       |
| 454  | Temporary authentication failure                       |

### Permanent failure codes (5xx)

These indicate permanent failures. The operation will not succeed without changes.

| Code | Meaning                                                                    |
| ---- | -------------------------------------------------------------------------- |
| 500  | Syntax error, command unrecognized                                         |
| 501  | Syntax error in parameters or arguments                                    |
| 502  | Command not implemented                                                    |
| 503  | Bad sequence of commands                                                   |
| 504  | Command parameter not implemented                                          |
| 530  | Authentication required                                                    |
| 535  | Authentication credentials invalid                                         |
| 538  | Encryption required for requested authentication mechanism                 |
| 550  | Requested action not taken: mailbox unavailable (not found, no access)     |
| 551  | User not local; please try forwarding                                      |
| 552  | Requested mail action aborted: exceeded storage allocation                 |
| 553  | Requested action not taken: mailbox name not allowed (invalid syntax)      |
| 554  | Transaction failed (or no SMTP service here)                               |
| 555  | MAIL FROM/RCPT TO parameters not recognized                                |

## SES transport errors

When using the Amazon SES transport, the original AWS SDK error object is passed through intact - inspect `err.name` for the AWS error identifier. AWS SDK v3 errors carry no `code` property of their own, so Nodemailer tags them with `code: 'ESES'` to keep transport errors uniformly identifiable. An error that already has a `code` keeps it. Common AWS error names include:

| Code                   | Meaning                                            |
| ---------------------- | -------------------------------------------------- |
| `InvalidParameterValue`| Invalid parameter in the API request               |
| `MessageRejected`      | SES rejected the message (content policy violation)|

## Sendmail transport errors

When using the sendmail transport, errors have the code `ESENDMAIL`. Errors are generated based on the sendmail process exit code:

| Exit Code | Error Message                                           |
| --------- | ------------------------------------------------------- |
| 127       | Sendmail command not found, process exited with code 127|
| Other     | Sendmail exited with code X                             |

Additional sendmail errors:
- `Can not send mail. Invalid envelope addresses.` - Address starts with `-` (security risk)
- `sendmail was not found` - Spawning returned no process handle. Note: if spawning throws (for example `spawn ... ENOENT` for a missing binary), the original system error is returned without the `ESENDMAIL` code

## OAuth2 errors

When using OAuth2 authentication, errors have the code `EOAUTH2`. Common error messages include:

| Error Message                                      | Cause                                              |
| -------------------------------------------------- | -------------------------------------------------- |
| `Can't create new access token for user`           | No refresh mechanism available and token expired   |
| `Can't generate token. Check your auth options`    | JWT signing failed (service account)               |
| `Invalid authentication response`                  | OAuth server returned invalid response             |
| `No access token`                                  | OAuth server response did not include access token |
| `Options "privateKey" and "user" are required...`  | Missing required options for service account       |

OAuth error responses from the server follow RFC 6749 format and are included in the error message:
```
error: error_description (error_uri)
```

## Error handling best practices

### Basic error handling

```javascript
try {
  const info = await transporter.sendMail(message);
  console.log('Message sent:', info.messageId);
} catch (err) {
  console.error('Send failed:', err.message);
  console.error('Error code:', err.code);

  if (err.responseCode) {
    console.error('SMTP response:', err.responseCode, err.response);
  }
}
```

### Permanent and transient failures

`EENVELOPE`, `EMESSAGE` and `EAUTH` are set whatever the reply class, so a greylisting `450` on `RCPT TO` and a `550 No such user` carry the same code. Use `err.permanent` to decide whether retrying the same message can succeed. It follows RFC 5321: a `5xx` reply is a permanent rejection and a `4xx` reply a transient one. `503` (bad sequence of commands) is treated as transient, since it reports a session in the wrong state rather than a refused message, and the same message can go through on a new connection.

The property is only present when the server replied. An error without a reply, such as a refused connection, a timeout or missing credentials, has no `permanent` property, so decide those by `err.code`:

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  if (err.permanent === true) {
    // the server refused the message, do not retry it unchanged
  } else if (err.permanent === false) {
    // the server deferred the message, retry later
  } else {
    // no server reply, look at err.code
  }
}
```

Each entry of `err.rejectedErrors` and `info.rejectedErrors` carries its own `permanent` value. When every recipient was rejected and at least one of them was only deferred, the error itself is marked transient.

The same rule is available as `isPermanentResponseCode(code)` from `nodemailer/lib/errors`.

### Handling specific error types

```javascript
try {
  await transporter.sendMail(message);
} catch (err) {
  switch (err.code) {
    case 'ECONNECTION':
    case 'ETIMEDOUT':
    case 'EDNS':
    case 'ESOCKET':
      console.error('Network error - will retry later');
      // Schedule retry
      break;

    case 'EAUTH':
    case 'ENOAUTH':
      console.error('Authentication failed - check credentials');
      // Do not retry without fixing credentials
      break;

    case 'EOAUTH2':
      console.error('OAuth2 error - check token configuration');
      // Refresh token or re-authenticate
      break;

    case 'EENVELOPE':
      console.error('Invalid recipients:', err.rejected);
      // Remove invalid recipients and retry
      break;

    case 'EMESSAGE':
      console.error('Message rejected by server');
      // Check message content
      break;

    case 'ETLS':
    case 'EREQUIRETLS':
      console.error('TLS/Security error');
      // Check TLS configuration
      break;

    case 'ECONFIG':
      console.error('Configuration error');
      // Review transport configuration
      break;

    case 'ESENDMAIL':
      console.error('Sendmail error');
      // Check sendmail installation
      break;

    default:
      console.error('Unexpected error:', err);
  }
}
```

### Verifying configuration before sending

Use `transporter.verify()` to test your configuration:

```javascript
try {
  await transporter.verify();
  console.log('Server is ready to accept messages');
} catch (err) {
  console.error('Configuration error:', err.message);
}
```

### Handling partial failures

When some recipients are rejected but others accepted:

```javascript
const info = await transporter.sendMail(message);

if (info.rejected && info.rejected.length > 0) {
  console.log('Message sent, but some recipients were rejected:');
  console.log('Accepted:', info.accepted);
  console.log('Rejected:', info.rejected);

  if (info.rejectedErrors) {
    info.rejectedErrors.forEach(err => {
      console.log(`  ${err.recipient}: ${err.message}`);
    });
  }
}
```

## See Also

- [SMTP transport](/smtp/) - the connection, timeout, and TLS options behind most connection errors.
- [SMTP envelope](/smtp/envelope) - how `MAIL FROM` and `RCPT TO` are built, which is what `EENVELOPE` reports on.
- [Pooled connections](/smtp/pooled) - pool limits and the errors a saturated pool raises.
- [OAuth2](/smtp/oauth2) - token refresh, the usual source of `EAUTH` against Gmail and Microsoft 365.
- [Delivery Status Notifications](/message/dsn) - ask the server to report on delivery rather than inferring it from errors.

# Avant SMTP (`avant-smtp`)

Pure-Avant SMTP client (RFC 5321, RFC 5322, RFC 2045, RFC 2047, RFC 3207, RFC 4954) built on `std.tls`, `std.net`, and `std.base64` with zero external C dependencies.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
   - [Config.build](#configbuild)
   - [Config.from_env](#configfrom_env)
   - [Config.from_lookup](#configfrom_lookup)
3. [TLS Modes](#tls-modes)
   - [TlsMode.starttls (default, port 587)](#tlsmodestarttls-default-port-587)
   - [TlsMode.implicit (port 465)](#tlsmodeimplicit-port-465)
   - [TlsMode.none (port 25)](#tlsmodenone-port-25)
   - [Custom CA and mTLS Client Certificates](#custom-ca-and-mtls-client-certificates)
4. [Building Emails](#building-emails)
   - [Plain Text Email](#plain-text-email)
   - [Multipart Text + HTML with Cc, Bcc, and Reply-To](#multipart-text--html-with-cc-bcc-and-reply-to)
5. [Sending with Client](#sending-with-client)
6. [Authentication](#authentication)
   - [AUTH PLAIN](#auth-plain)
   - [AUTH LOGIN](#auth-login)
7. [Security Guarantees](#security-guarantees)
8. [Testing, Coverage, and Mutation Score](#testing-coverage-and-mutation-score)
9. [License](#license)

---

## Installation

Add `smtp` to `avant.toml`:

```toml
[dependencies]
smtp = { git = "https://github.com/avant-lang/smtp.git", tag = "v0.1.0" }
```

Import the public API:

```avant
import smtp { Client, Config, ConfigError, Email, SmtpError, TlsMode }
```

---

## Configuration

`Config` is an immutable `const class` validated upfront. Invalid configuration returns `ConfigError`.

### `Config.build`

Builds a validated `Config` from explicit parameters (`host` is positional; all other parameters are optional):

```avant
cfg = Config.build(
  "smtp.example.com",
  port: 587,
  tls: TlsMode.starttls,
  username: "apikey",
  password: "secret",
  helo_name: "app.example.com",
  connect_timeout_ms: 10000,
  read_timeout_ms: 30000,
  write_timeout_ms: 30000
) else e { panic(e.message()) }
```

Default port follows `tls`: `587` (`starttls`), `465` (`implicit`), `25` (`none`). Default `helo_name` is `net.hostname()`.

### `Config.from_env`

Reads process environment variables with configurable `prefix` (default `"SMTP_"`): `<P>HOST` (required), `<P>PORT`, `<P>TLS` (`starttls` | `implicit` | `none`, case-insensitive), `<P>USERNAME`, `<P>PASSWORD`, `<P>CA_FILE`, `<P>CLIENT_CERT`, `<P>CLIENT_KEY`. An optional variable set to `""` returns `ConfigError`.

```avant
client = Client.from_env(prefix: "SMTP_") else e { panic(e.message()) }
```

### `Config.from_lookup`

Same validation as `Config.from_env`, reading from a caller-supplied `fn(String): String?` (useful for custom config stores and tests):

```avant
cfg = Config.from_lookup((k: String) { my_map[k] }, prefix: "MAIL_") else e { panic(e.message()) }
```

---

## TLS Modes

### `TlsMode.starttls` (default, port 587)

Connects over plain TCP, sends `EHLO`, requires `STARTTLS` in the server's capabilities, upgrades in place to TLS, and re-issues `EHLO` before `AUTH` and `MAIL FROM`. Never downgrades to cleartext if `STARTTLS` is absent.

```avant
cfg = Config.build("smtp.example.com", tls: TlsMode.starttls) else e { panic(e.message()) }
```

### `TlsMode.implicit` (port 465)

Establishes TLS immediately from the first byte before reading the `220` greeting.

```avant
cfg = Config.build("smtp.example.com", tls: TlsMode.implicit) else e { panic(e.message()) }
```

### `TlsMode.none` (port 25)

Cleartext TCP for local or trusted relays (e.g., Mailpit, local Postfix). `AUTH` is unconditionally refused in this mode.

```avant
cfg = Config.build("127.0.0.1", port: 1025, tls: TlsMode.none) else e { panic(e.message()) }
```

### Custom CA and mTLS Client Certificates

Pass `ca_file:` for a private CA and `client_cert:` + `client_key:` (both required together) for mutual TLS:

```avant
cfg = Config.build(
  "mail.internal",
  tls: TlsMode.starttls,
  ca_file: "/etc/ssl/internal-ca.pem",
  client_cert: "/etc/ssl/client.pem",
  client_key: "/etc/ssl/client.key"
) else e { panic(e.message()) }
```

---

## Building Emails

`Email` is an immutable `const class`. `Email.build` rejects empty `from`, `to`, `subject`, or `text`, and rejects CR, LF, or NUL in all header fields.

### Plain Text Email

```avant
email = Email.build(
  "App <noreply@example.com>",
  "user@example.com",
  "Verify your account",
  "Open the link to verify your email."
) else e { panic(e.message()) }
```

### Multipart Text + HTML with `Cc`, `Bcc`, and `Reply-To`

When `html:` is non-empty, `avant-smtp` emits `multipart/alternative` (`text/plain` first, `text/html` second) with UTF-8 Quoted-Printable encoding. `bcc:` recipients are delivered via `RCPT TO` and never appear in message headers.

```avant
email = Email.build(
  "App <noreply@example.com>",
  ["a@example.com", "b@example.com"],
  "Welcome",
  "Plain text version.",
  html: "<p>HTML version.</p>",
  reply_to: "support@example.com",
  cc: ["cc@example.com"],
  bcc: ["audit@example.com"]
) else e { panic(e.message()) }
```

---

## Sending with `Client`

`Client` is a thread-safe `const class` that can be shared across `spawn` tasks. Each `send` opens one fresh connection, runs one SMTP dialog, and closes it.

```avant
client = Client.new(cfg)
client.send(email) else err {
  puts("send failed: ${err.message()}")
}
```

---

## Authentication

When `username:` and `password:` are configured (TLS required), `avant-smtp` negotiates authentication from the post-TLS `EHLO` extensions.

### `AUTH PLAIN`

Preferred when the server advertises `PLAIN` (RFC 4616). Sends `AUTH PLAIN <base64(\0user\0pass)>` in one round trip.

### `AUTH LOGIN`

Fallback when the server advertises `LOGIN` without `PLAIN` (supports both `AUTH LOGIN` and legacy `AUTH=LOGIN`).

---

## Security Guarantees

- **No plaintext credentials:** `AUTH` is refused when `tls == TlsMode.none` (enforced in both `Config.build` and `Session.run`).
- **No STARTTLS downgrade:** Refuses to continue if the server omits `STARTTLS`.
- **CVE-2011-0411 protection:** Rejects any buffered pipelined plaintext bytes before upgrading to TLS.
- **Credential redaction:** Raw and Base64-encoded `username`, `password`, and `AUTH PLAIN` tokens are replaced with `[redacted]` in all `SmtpError` messages.
- **Header & command injection defense:** Rejects CR, LF, and NUL in headers/credentials; validates bare envelope and `Reply-To` addresses as printable ASCII before opening a socket; RFC 2047 encodes non-ASCII or RFC 5322-special display names; enforces 998-byte header line limits.
- **Strict reply framing:** Enforces 1024-byte line cap, 100-line multiline cap, matching multiline status codes, per-line read deadlines, and rejects mid-line EOF without CRLF.
- **Dot-stuffing-free DATA:** Quoted-Printable encodes leading `.` at column 0 (after both hard and soft breaks) as `=2E`, and uses `=_<random-hex>` MIME boundaries that cannot collide with QP output.

---

## Testing, Coverage, and Mutation Score

```sh
avant test --coverage
avant test --mutate tests/test_unit.av
```

- **Bottom-up unit suite** (`tests/test_unit.av`, 157 assertions) + **top-down scripted-server integration suite** (`tests/test_integration.av`, 18 assertions): **100% statement, 100% branch, 100% function, and 100% line coverage** across all modules (`smtp.av`, `header.av`, `message.av`, `quoted_printable.av`, `session.av`), covering TCP, `STARTTLS`, implicit TLS, mTLS, `AUTH PLAIN` (1-step & RFC 4954 2-step) / `AUTH LOGIN`, downgrade refusal, CVE-2011-0411 pipelined injection, `RSET` on `550`, overlong lines, read timeouts, and mid-line EOF rejection.

---

## License

MIT — see [LICENSE](LICENSE).

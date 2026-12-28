# Changelog

## 0.1.1 - 2026-12-28

### Fixed

- Changed `Transport.close_fn` signature from `fn(): Void` to `fn(): Void | TransportError` so `tls_transport`'s `tls.Conn` capture does not collide with `fn(): Void` closures crossing `spawn` boundaries in downstream frameworks (such as Alumna Backend).

## 0.1.0 - 2026-12-26

### Added

- Pure-Avant SMTP client (`smtp.av`, `smtp/quoted_printable.av`, `smtp/header.av`, `smtp/message.av`, `smtp/session.av`) supporting `TlsMode.starttls` (default, port 587), `TlsMode.implicit` (port 465), and `TlsMode.none` (port 25, AUTH refused).
- `Config.build`, `Config.from_env`, and `Config.from_lookup` with custom CA and mTLS client certificate support.
- `Email.build` with plain-text and `multipart/alternative` (text + HTML) MIME serialization, `Cc`, `Bcc` (envelope-only), `Reply-To`, RFC 2045 Quoted-Printable encoding (`=2E` dot protection), RFC 2047 UTF-8 header encoding, and RFC 5322 998-byte line-limit enforcement.
- `AUTH PLAIN` (including RFC 4954 two-step `334` exchange when > 512 octets) and `AUTH LOGIN`, STARTTLS downgrade refusal, CVE-2011-0411 pipelined plaintext rejection, credential redaction in errors, per-line read deadlines, and mid-line EOF rejection.
- Full unit (157 assertions) and real-socket scripted-server integration (18 assertions) suites achieving 100% statement, branch, function, and line coverage.

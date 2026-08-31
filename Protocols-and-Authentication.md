> [!NOTE]
> JAMS - v0.2.1-beta | Experimental  
> Repository: [DeTraced-Security/JAMS](https://github.com/DeTraced-Security/JAMS)  
> Security Contact: [detraced-sec@proton.me](mailto:report@mail.detraced.org)  

---

# Table of Contents
- [Protocol Support](#protocol-support)
- [Email Validation (DKIM/SPF/DMARC)](#email-validation-dkimspfdmarc)
- [Authentication](#authentication)
- [TLS & Encryption](#tls--encryption)

---

# Protocol Support
### ESMTP Inbound - Port 25
Receives mail from remote MTAs with the following commands:
- EHLO, HELO
- MAIL FROM, RCPT TO, DATA
- REST, NOOP, QUIT
- STARTTLS

Limits:

| Limit                   | Value      |
| ----------------------- | ---------- |
| Max Line Length         | 2048 bytes |
| Max Message Size        | 50MB       |
| Max Recipients Per Mail | 100        |
### ESMTP Outbound (Submission) - Port 587
For authenticated users sending mail. Differences from Inbound:
- `STARTTLS` must be negotiated before AUTH
- AUTH PLAIN or AUTH LOGIN is required before MAIL FROM
- No SPF/DKIM/DMARC checking - User is Trusted. Will correct this in future

### IMAP4(S) - Ports 143/993
Commands available per connection state:

| State             | Commands                                                      |
| ----------------- | ------------------------------------------------------------- |
| Any               | CAPABILITY, NOOP, LOGOUT                                      |
| Not Authenticated | STARTTLS (143 only), LOGIN, AUTHENTICATE                      |
| Authenticated     | SELECT, EXAMINE, LIST, LSUB, STATUS, CREATE                   |
| Selected          | FETCH, STORE, EXPUNGE, CHECK, CLOSE, UID SEARCH, APPEND, IDLE |
Standard mailboxes are created automatically per user on first access: `INBOX`/`Inbox`, `Drafts`, `Sent`, `Trash`, `Spam`, `Archive`.

#### IDLE
JAMS supports `IDLE` for push-like notifications. While a client is in IDLE, the server polls `Maildir/new` and sends `* N EXISTS` upon new arrivals.

#### Encrypted Storage (Planned)
JAMS, when implemented, will hold message bodies at rest under LZ-Compressed AES-256-GCM encrypted ciphertext. The server will never hold the decryption keys or plaintext data on the disk, unless where necessary and no other route can be taken. Compatible clients will detect the `X-JAMS-Encrypted` header and decrypt locally, on the user’s device.

# Email Validation (DKIM/SPF/DMARC)
All three major anti-spoofing standards are implemented for inbound mail. DNS queries are issued asynchronously via the build-in `io_uring` stub resolver.

### SPF - RFC-7208
Evaluates the connecting server’s IP against the sender’s domain’s DNS Records.
- Supported mechanisms: `all`, `include`, `a`, `mx`, `ip4`, `ip6`
- IPv4 and IPv6 CIDR matching
- Enforces the RFC 7208 limit of **10 DNS lookups** per evaluation

### DKIM - RFC 6376
Verifies the cryptographic signatures on inbound messages.
- Algorithms: `rsa-sha256`, `ed25519-sha256`
- Canonicalisations: `relaxed` and `simple` (header + body)
- Public keys fetched via async DNS and cached per session

### DMARC - RFC 7489
Evaluates alignment between the `FROM:` domain and SPF/DKIM results.

| Property  | Detail                                       |
| --------- | -------------------------------------------- |
| Policies  | `none`, `quarantine`, `reject`               |
| Alignment | `relaxed` (default) or `strict` for SPF/DKIM |
| Sampling  | `pct=` field partially implemented           |

> [!WARNING]
> Parsing and verification are complete. Policy enforcement is not yet wired together into the delivery pipeline

---

# Authentication
### Credential Store

| Property   | Value                                   |
| ---------- | --------------------------------------- |
| Backend    | SQLite3                                 |
| Algorithm  | PBKDF2-HMAC-SHA256                      |
| Iterations | 100,000                                 |
| Salt       | Random (Per-User)                       |
| Comparison | Constant-Time (Timing-Attack Resistant) |
### SASL Mechanism
Supported on ESMTP (Submission) Outbound (587) and IMAP4:

| Mechanism | RFC      | Notes                       |
| --------- | -------- | --------------------------- |
| PLAIN     | RFC-4616 | Requires Active TLS Session |
| LOGIN     | RFC-4954 | Challenge-Response Variant  |
Maximum authentication attempts before disconnect: 3

> [!WARNING]
> `AUTH` on port 587 requires an active `STARTTLS` session. Credentials will never be transmitted in plaintext.

# TLS and Encryption
| Property         | Value                                |
| ---------------- | ------------------------------------ |
| Minimum Version  | TLS 1.2+                             |
| Compression      | Disabled                             |
| Preferred Suites | ECDHR FS suites (to be implemtented) |
| Implementation   | OpenSSL with memory BIOs             |
The memory BIO pattern decouples the TLS state from the sockets. `TlsConn` object is completely independent from the file descriptors making it testable and reusable across connection types.
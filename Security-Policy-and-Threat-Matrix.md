# Security Policy

## Supported Versions

JAMS is currently in active pre-release development. Security fixes are applied to the `main` branch only. Once stable releases are tagged, this table will be updated to reflect the support window.

| Version | Supported |
|---------|-----------|
| `main` (pre-release) | ✅ Yes |
| Any tagged release | ✅ Yes (latest only) |
| Older tagged releases | ❌ No |

We strongly recommend always running the latest commit on `main` or the most recent tagged release until a long-term support policy is established.

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

### Private Disclosure

Report vulnerabilities privately via GitHub's built-in security advisory system:

1. Navigate to the [JAMS repository](https://github.com/DeTraced-Security/JAMS)
2. Click **Security** → **Advisories** → **Report a vulnerability**
3. Fill in the details described below

If you are unable to use GitHub's advisory system, contact the maintainers directly via the email address listed in the repository's `CODEOWNERS` file.

### What to Include

A useful report includes as much of the following as possible:

- A clear description of the vulnerability and its potential impact
- The affected component (e.g. SMTP state machine, TLS handshake path, Maildir writer, io_uring loop)
- Steps to reproduce, including any proof-of-concept code or packet captures
- The version or commit hash where the issue was observed
- Any suggested mitigations or fixes

The more detail you provide, the faster we can triage and respond.

### Response Timeline

| Milestone | Target |
|-----------|--------|
| Acknowledgement of report | Within 48 hours |
| Initial triage and severity assessment | Within 7 days |
| Fix developed and reviewed | Within 30 days for critical/high; 90 days for medium/low |
| Public disclosure | Coordinated with reporter; typically after fix is released |

We follow a coordinated disclosure model. We ask that reporters allow us reasonable time to develop and release a fix before publishing details publicly. We will credit reporters in the security advisory unless anonymity is requested.

---

## Scope

The following are considered in scope for security reports:

- **SMTP engine** -> command injection, state machine bypass, envelope spoofing, DoS via malformed input
- **TLS implementation** -> downgrade attacks, certificate validation issues, memory BIO mishandling
- **STARTTLS** -> stripping attacks, premature upgrade, post-upgrade state confusion
- **Maildir storage** -> path traversal, symlink attacks, TOCTOU races on `tmp/` → `new/` rename
- **io_uring event loop** -> use-after-free, SQ overflow handling, user_data confusion between connections
- **Memory safety** -> buffer overflows, use-after-free, double-free in any component
- **Email/Storage encryption** (once implemented) -> key leakage, weak key derivation, oracle attacks
- **Authentication** (once implemented) -> SASL bypass, credential exposure, timing attacks
- **Denial of service** -> resource exhaustion, connection floods, malformed packet handling

The following are currently out of scope:

- Vulnerabilities in third-party dependencies (OpenSSL, liburing) -> report these upstream
- Issues requiring physical access to the server
- Social engineering of maintainers
- Vulnerabilities in GitHub Actions CI configuration that do not affect the JAMS binary itself

---

## Security Design Principles

JAMS is built with the following security properties as explicit design goals:

**Memory safety.** All builds enable `-fsanitize=address,undefined` in Debug mode. The codebase avoids raw `new`/`delete` in favour of `std::unique_ptr` and RAII throughout. Buffer bounds are validated at every protocol parsing boundary.

**TLS enforcement.** JAMS enforces a minimum of TLS 1.2 on all encrypted connections. TLS 1.0 and 1.1 are disabled at the `SSL_CTX` level. TLS compression is disabled to prevent CRIME-class attacks. The cipher list prefers ECDHE forward-secrecy suites and explicitly excludes deprecated algorithms.

**No cleartext secrets.** Authentication credentials are never logged. The planned zero-access encryption layer ensures mail bodies are encrypted client-side before reaching disk; the server never holds plaintext message content.

**Least privilege.** JAMS is designed to run without root after initial socket binding. `CAP_NET_BIND_SERVICE` is the only elevated capability required for production deployment on ports 25/587/993.

**Input validation.** The SMTP parser enforces RFC 5321 line length limits (2048 bytes), recipient count limits (100 per envelope), and message size limits (configurable, default 50 MB). The DNS message decoder enforces pointer depth limits to prevent decompression loops.

**Atomic delivery.** Maildir delivery writes to `tmp/` and renames to `new/` atomically. A crash between these two steps leaves an orphan in `tmp/` but never corrupts `new/`, ensuring no partial messages are delivered.

---

## Known Limitations (Current Pre-Release)

The following security features are planned but not yet implemented. Deployments should be aware of these gaps:

- **Email/Storage encryption** is not yet implemented. Mail bodies are stored in plaintext on disk.
- **SPF, DKIM, and DMARC** validation is not yet implemented. Inbound mail is not authenticated.
- **SASL authentication** for the submission server is not yet implemented. Port 587 should not be exposed publicly in the current build.
- **Rate limiting and connection throttling** are not yet implemented. The server is susceptible to connection exhaustion under high load.
- **Outbound DKIM signing** is not yet implemented.

We do not recommend exposing a JAMS instance to the public internet until the project is complete and a formal security audit has been conducted.

---

## Static Analysis and CI

JAMS runs GitHub CodeQL analysis on every pull request targeting `main`. The workflow analyses the C++ codebase for memory safety issues, format string vulnerabilities, use-after-free, and other CWE-mapped vulnerability classes. Pull requests that introduce CodeQL findings will not be merged without review and remediation.

Additional static analysis tooling (clang-tidy, cppcheck) is planned for integration in a future CI update.

---

# Threat Matrix
Our current working threat matrix is defined as below, and may be subject to change.
 
| **Threat** | **Risk Description** | **Mitigation/Control** | **ASVS Reference** |
|---|---|---|---|
| **1. Command Injection** | Malformed EHLO/MAIL FROM input may allow injection into the SMTP command parser, bypassing envelope handling. | RFC 5321 line length enforced (2048 bytes). Input validated at every parse boundary. | ASVS 4.0.3, 5.2.1 |
| **2. SMTP State Machine Bypass** | Out-of-order commands may allow a client to skip authentication or DATA validation steps. | State transitions validated in session handler. Unexpected commands return 503. | ASVS 4.0.3, 5.2.1 |
| **3. Envelope Spoofing** | Without SPF/DKIM/DMARC, inbound mail headers can be trivially forged by any sender. | SPF, DKIM, DMARC inbound validation not yet implemented. Do not expose publicly. | ASVS 4.0.3, 5.2.3 |
| **4. Recipient Count Exhaustion** | Sending a single message with thousands of recipients exhausts memory and processing time. | 100 recipient limit enforced per envelope. | ASVS 4.0.3, 11.1.6 |
| **5. Message Size Exhaustion** | Oversized message bodies can exhaust available memory or disk before rejection. | Configurable size limit enforced, default 50 MB. | ASVS 4.0.3, 11.1.6 |
| **6. Connection Exhaustion** | No rate limiting means a single host can open unlimited connections, starving legitimate clients. | Rate limiting and connection throttling not yet implemented. | ASVS 4.0.3, 11.1.6 |
| **7. STARTTLS Stripping** | A MITM attacker may strip the STARTTLS advertisement, forcing a plaintext session without client awareness. | Explicit STARTTLS enforcement needed. Current posture unverified. | ASVS 4.0.3, 9.2.1 |
| **8. Post-Upgrade State Confusion** | Failure to reset session state after TLS upgrade may allow pre-TLS commands to affect post-TLS session. | Session state reset on upgrade. Requires audit. | ASVS 4.0.3, 9.2.1 |
| **9. TLS Downgrade** | A MITM attacker may negotiate TLS 1.0/1.1 to exploit weaknesses in older protocol versions. | TLS 1.0 and 1.1 disabled at SSL_CTX level. TLS compression disabled (CRIME). | ASVS 4.0.3, 9.1.2 |
| **10. Plaintext Auth on Port 587** | SASL PLAIN/LOGIN over an unencrypted submission port exposes credentials to any network observer. | Port 587 must not be exposed publicly in current build. No submission auth implemented. | ASVS 4.0.3, 2.1.1 |
| **11. Brute Force / Credential Stuffing** | Unlimited authentication attempts allow offline-equivalent online attacks against any account. | 5-attempt limit per session enforced. No IP-level rate limiting yet. | ASVS 4.0.3, 2.2.1 |
| **12. Timing Attack on Credential Verify** | Non-constant-time comparison of password hashes leaks information about hash similarity. | CRYPTO_memcmp constant-time comparison used in credential verification. | ASVS 4.0.3, 2.2.2 |
| **13. Login from Unknown IP** | Successful authentication from an unrecognised IP may indicate credential compromise. | Alert sent via MTA on successful auth from unknown IP. Last known IP tracked per user. | ASVS 4.0.3, 7.2.1 |
| **14. DB Dump + Pepper Compromise** | If both the database and pepper are leaked, all password hashes become crackable offline. | PBKDF2-SHA512 with 100,000 iterations. Pepper stored outside the database. | ASVS 4.0.3, 2.4.1 |
| **15. Use-After-Free on Connection Close** | Completed io_uring operations referencing a freed connection object cause memory corruption. | ASAN enabled in debug builds. RAII patterns used throughout. Requires ongoing audit. | ASVS 4.0.3, 1.14.3 |
| **16. SQ Overflow Under Load** | Submission queue overflow under high connection rates may cause dropped events or undefined behaviour. | Queue depth set to 256. Overflow handling unverified under load. | ASVS 4.0.3, 11.1.6 |
| **17. user_data Confusion Between Connections** | Incorrect user_data tagging between concurrent connections may cause cross-connection data leakage. | Listed as active concern in security policy. Requires explicit audit. | ASVS 4.0.3, 1.14.3 |
| **18. Path Traversal via Recipient Address** | A malformed recipient address containing `../` sequences may allow writes outside the mailroot. | Recipient path sanitisation required. Current posture unverified. | ASVS 4.0.3, 12.3.1 |
| **19. Plaintext Mail at Rest** | Mail bodies stored in plaintext on disk are fully exposed if the filesystem is compromised. | Zero-access encryption not yet implemented. Planned for future release. | ASVS 4.0.3, 6.1.1 |
| **20. TOCTOU on Maildir Delivery** | A race between `tmp/` write and `new/` rename may allow a symlink attack to redirect delivery. | Atomic Maildir delivery. Crash leaves orphan in `tmp/` but never corrupts `new/`. | ASVS 4.0.3, 1.14.3 |
| **21. Buffer Overflow at Parse Boundary** | Insufficient bounds checking on protocol input buffers allows heap or stack corruption. | Bounds validated at every protocol parse boundary. CodeQL analysis on all PRs. | ASVS 4.0.3, 5.2.1 |
| **22. Double-Free in Connection Teardown** | Releasing an already-freed session object during teardown causes heap corruption. | RAII and `unique_ptr` throughout. ASAN in debug builds catches double-free at runtime. | ASVS 4.0.3, 1.14.3 |
| **23. DNS Decompression Loop** | A crafted DNS response with circular pointer references causes infinite decompression recursion. | Pointer depth limits enforced in the DNS message decoder. | ASVS 4.0.3, 5.2.1 |
| **24. DNS Cache Poisoning** | Without DNSSEC validation, spoofed DNS responses may redirect outbound mail to attacker infrastructure. | No DNSSEC validation implemented. Using 1.1.1.1 as resolver reduces exposure. | ASVS 4.0.3, 9.2.1 |
| **25. Inconsistent Logging Practices** | Improper or inconsistent logging may obscure security incidents or make them harder to detect. | Standardised logger with level-based filtering. Credentials never logged. | ASVS 4.0.3, 7.1.1 |
| **26. Outdated Components in Build Pipeline** | Outdated or vulnerable dependencies introduce risk to the application. | CodeQL analysis on all PRs. Dependency review planned for future CI update. | ASVS 4.0.3, 1.14.3 |

---

## Acknowledgements

We are grateful to all researchers who responsibly disclose vulnerabilities in JAMS. Contributors who report valid security issues will be credited in the relevant GitHub Security Advisory unless they request otherwise.

---

*This policy is versioned alongside the JAMS codebase. This page is an extended form of the [`SECURITY.md`](./SECURITY.md) file on the `main` branch.*

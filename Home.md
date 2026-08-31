> [!NOTE]
> JAMS - v0.2.1-beta | Experimental  
> Repository: [DeTraced-Security/JAMS](https://github.com/DeTraced-Security/JAMS)  
> Security Contact: [detraced-sec@proton.me](mailto:report@mail.detraced.org)  

---
# Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Building from Source](#building-from-source)
- [Initial Setup](#initial-setup)
- [Running the Server](#running-the-server)

---
# Overview
JAMS is a self-hosted mail server designed to be an alternative to providers such as Proton Mail. It’s a client-agnostic project, meaning it can connect to any mail client, such as Thunderbird, Outlook, Apple Mail, etc. over IMAP4 and SMTP. JAMS is written in C++23 and utilises `io_uring` for system-based asynchronous I/O.

### Design Goals
- No Bundled Client - BYOC
- Strong security primitives: TLS1.2+, DKIM/SPF/DMARC, PBKDF2 Password Hashing
- Zero-Access Storage: Messages are encrypted at rest and the server never holds the key
- Minimal dependencies: To eliminate supply-chain vectors, we rely on as little dependencies as possible

---

# Architecture
JAMS spawns four independent threads, each through the `io_uring` event loop:

| Thread | Protocol       | Default Port | Purpose                              |
| ------ | -------------- | ------------ | ------------------------------------ |
| 1      | ESMTP Inbound  | 25           | Receives mail from remote MTAs       |
| 2      | ESMTP Outbound | 587          | Authenticated outbound mail          |
| 3      | IMAP4          | 143          | Client Access (plaintext + STARTTLS) |
| 4      | IMAP4S         | 993          | Client Access (TLS from Connect)     |

```
External MTA -- (25) --> ESMTP Inbound --> Maildir Storage
Mail Client -- (587) --> ESMTP Outbound --> Outbound Relay
Mail Client -- (143) --> IMAP4 --> Maildir Read/Write
Mail Client -- (993) --> IMAP4S --> Maildir Read/Write
```

No mutable state is shared between threads to ensure data integrity and security. The SQLite3 credential store and TLS context are initialised once at start-up and accessed as read-only form thereafter.

### Source Layout
```
src/

├── main.cpp # Entry point, thread spawning, signal handling
├── globals.hpp # Global shutdown flag
├── io/ 
├── io_uring_loop.hpp/.cpp # Core async event loop (io_uring wrapper)
│ └── session_factory.hpp # Pluggable session factory pattern
├── smtp/
│ ├── smtp_session.hpp/.cpp # Inbound SMTP (port 25)
│ └── submission_server.hpp/.cpp # Submission server (port 587)
├── imap/
│ └── imap_session.hpp/.cpp # IMAP4 + IMAP4S (ports 143 / 993)
├── tls/
│ ├── tls_context.hpp/.cpp # OpenSSL context management
│ └── tls_conn.hpp/.cpp # TLS wrapper (memory BIO pattern)
├── auth/
│ ├── cred_store.hpp/.cpp # SQLite-backed user database
│ ├── sasl.hpp/.cpp # SASL PLAIN / LOGIN
│ ├── dkim_verifier.hpp/.cpp # DKIM signature verification (RFC 6376)
│ ├── spf_checker.hpp/.cpp # SPF evaluation (RFC 7208)
│ └── dmarc_checker.hpp/.cpp # DMARC policy (RFC 7489)
├── dns/
│ ├── dns_resolver.hpp/.cpp # Async stub resolver (io_uring UDP)
│ ├── dns_message.hpp/.cpp # DNS message parsing/encoding
│ └── dns_types.hpp # DNS record types
├── storage/
│ └── maildir.hpp/.cpp # Maildir format delivery
```

---

# Prerequisites
### Build Dependencies

| Dependency      | Min Version                | Ubuntu/Debian                                                                                | Fedora/RHEL                                                                 |
| --------------- | -------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| CMake           | 3.22                       | `apt install cmake`                                                                          | `dnf install cmake`                                                         |
| GCC/Clang/Ninja | C++23 (GCC 13+, Clang 17+) | - `apt install g++` (or `apt install gcc`)<br>- `apt install clang`<br>- `apt install ninja` | - `dnf install gcc`<br>- `dnf install clang`<br>- `dnf install ninja-build` |
| liburing        | Any Recent                 | `apt install liburing-dev`                                                                   | `dnf install liburing-devel`                                                |
| OpenSSL         | 1.1+                       | `apt install libssl-dev`                                                                     | `dnf install openssl-devel`                                                 |
| SQLite3         | 3.x+                       | `apt install libsqlite3-dev`                                                                 | `dnf install sqlite`                                                        |

### Runtime Requirements
- Linux Kernel 5.1+ - Required for `io_uring`
- Directories `/var/lib/jams`, `/var/mail/vhosts/` (see [Initial Setup](#initial-setup))
- A TLS Certificate and Private Key (for IMAP4S and STARTTLS)
- `CAP_NET_BIND_SERVICE` to bind ports below 1024
- `JAMS_PEPPER` to be set as an environment variable

---

# Building From Source
```sh
git clone https://github.com/DeTraced-Security/JAMS.git
cd JAMS

# Release build (optimised, -O3)
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# Debug build (AddressSanitizer + UBSan)
cmake .. -DCMAKE_BUILD_TYPE=Debug
make -j$(nproc)
```
The output binary is `build/mailserver`

---

# Initial Setup
1. Create required directories
```sh
sudo mkdir -p /var/lib/jams
sudo mkdir -p /var/mail/vhosts

# Set ownership to the user running JAMS
sudo chown -R mailserver:mailserver /var/lib/jams /var/mail/vhosts
```

<br>

2. Grant port-binding capability
```sh
sudo setcap cap_net_bind_service=+ep ./build/mailserver
```

<br> 

3. Obtain a TLS certificate
JAMS requires a certificate and private key for IMAP4S and STARTTLS, it’s recommended to use Certbot for this, but if such a service is unavailable, you can self-sign with the following:
```sh
sudo openssl req -x509 -newkey rsa:4096 \
	-keyout /etc/jams/key.pem \
	-out /etc/jams/cert.pem \
	-days 365 -nodes \
	-subj "/CN=your.maildomain.com"
```

<br>

4. Add Users
The SQLite DB is created automatically by JAMS at `/var/lib/jams/users.db` or next to the mailserver binary on first run. The Schema is as follows:
```sql
CREATE TABLE IF NOT EXISTS users (
    username TEXT PRIMARY KEY,
    hash TEXT NOT NULL,
    iterations INTEGER NOT NULL DEFAULT 100000,
    active INTEGER NOT NULL DEFAULT 1,
    created_at INTEGER NOT NULL,
    last_known_ip TEXT
);

CREATE TABLE IF NOT EXISTS aliases (
    alias TEXT PRIMARY KEY, -- full address
    username TEXT NOT NULL, -- target account
    active INTEGER NOT NULL DEFAULT 1,
    max_uses INTEGER,
    uses_count INTEGER NOT NULL DEFAULT 0,
    expires_at INTEGER,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (username) REFERENCES users(username) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS alias_allowed_domains (
    alias TEXT NOT NULL,
    domain TEXT NOT NULL,
    PRIMARY KEY (alias, domain),
    FOREIGN KEY (alias) REFERENCES aliases(alias) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS message_purge_queue (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    alias TEXT NOT NULL,
    username TEXT NOT NULL,
    maildir_path TEXT NOT NULL,
    purge_at INTEGER NOT NULL,
    FOREIGN KEY (alias) REFERENCES aliases(alias) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_purge_queue_time ON message_purge_queue(purge_at);
CREATE INDEX IF NOT EXISTS idx_aliases_username ON aliases(username);
```

<br> 

> [!WARNING]
> Never insert plaintext passwords. Passwords must be stored as PBKDF2-HMAC-SHA256 (100,000 iterations). An admin tool is provided [here (JAMS-Tools)](https://github.com/DeTraced-Security/JAMS-Tools)
>  
> You can also do so with the following after the CredentialStore initialisation:

```cpp
const bool user_create = cred_store.add_user("username", "password");
if (!user_create) {
	std::cerr << "[JAMS - CredStore] Failed to create user!" << std::endl;
}
```

---

# Running the Server
```sh
./build/mailserver [options]
```

### Command-Line Options

| Flag                 | Default                  | Description          |
| -------------------- | ------------------------ | -------------------- |
| `--no-logs`          | —                        | Disable logging      |
| `--help`             | —                        | Print Usage and Exit |

#### Example
```sh
./build/mailserver --no-logs
```

The server will print the start banner, initialise all four listeners and run until an issued `SIGINT` or `SIGTERM` signal is received. All threads will then proceed to gracefully shutdown.

#### Systemd Service
```service
# /etc/systemd/system/jams.service
[Unit]
Description=JAMS Mail Server
After=network.target

[Service]
Type=simple
User=mailserver
EnvironmentFile=/etc/jams/jams.env
ExecStart=/usr/local/bin/mailserver --db /var/lib/jams/users.db
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

#### JAMS Environment File
```env
# /etc/jams/jams.env
JAMS_PEPPER=6aacb5f1e60d31b6
```

## Starting the daemon
```sh
sudo systemctl daemon-reload
sudo systemctl enable --now jams
sudo systemctl start jams
```

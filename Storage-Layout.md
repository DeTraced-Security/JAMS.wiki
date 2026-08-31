> [!NOTE]
> JAMS - v0.2.1-beta | Experimental  
> Repository: [DeTraced-Security/JAMS](https://github.com/DeTraced-Security/JAMS)  
> Security Contact: [detraced-sec@proton.me](mailto:report@mail.detraced.org)  

---


# Storage Layout
Mail is stored in the Maildir format under `/var/mail/vhosts/<domain>/<user>/`
```
/var/mail/vhosts/
└── example.com/
└── alice/

├── INBOX/
│ ├── tmp/ <- in-flight delivery (incomplete writes)
│ ├── new/ <- delivered, unread
│ └── cur/ <- read messages (with flag suffixes)
├── Sent/
├── Drafts/
├── Trash/
├── Spam/
└── Archive/
```
Atomic Delivery: messages are written to `tmp/` before being renamed to `new/`, meaning a crash mid-way through the delivery leaves an orphaned `tmp/` file that cannot corrupt the rest of the mail system.

Message filenames are encoded with a UNIX timestamp (unique), byte size, and IMAP Flag Suffix.

> [!NOTE]
> JAMS also supports Outlooks own `.*/` paths for Sent, Drafts, Trash, Spam, etc.
> Currently, These directories aren't reported to other clients, such as Thunderbird, and are planned to be iterated in the SEARCH 
> command

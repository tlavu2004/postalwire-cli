# PostalWire MVP Blueprint — Java CLI Mail Client

> Build a résumé-ready CLI mail client that demonstrates raw socket programming and practical SMTP/POP3 knowledge. All mail-protocol traffic must use Java socket APIs—never JavaMail, Jakarta Mail, or another SMTP/POP3 library.

## Delivery rules

- Each `PW-n` section is one pull request and one delivery step; complete them in order.
- Each checkbox should normally be one focused commit. Combine checks only when separation would leave the project uncompilable.
- Squash each PR using its suggested title.
- Use one Maven module. Do not add Spring, a database, or a frontend to the MVP.
- Non-protocol libraries are allowed for JSON parsing and testing.
- Keep `protocol/` independent of `cli/`; the CLI may depend on services and protocol code, never the reverse.
- Run `test-mail-server-1.0.jar` separately with Java 8. The client may use JDK 25 or an available LTS JDK.
- Keep credentials, downloaded mail, attachments, logs, and the server JAR out of Git.

## Milestones

| Milestone | PRs | Demonstration |
| --- | --- | --- |
| M1 — Networking core | PW-1–6 | Send and retrieve a test message over raw sockets from the CLI. |
| M2 — Mail client | PW-7–12 | Sync, browse received and sent mail offline, export files and run periodic sync. |
| M3 — Portfolio | PW-13–14 | Reproduce the tests and demo from a clean checkout. |

Run each PR's tests as features land. PW-13 consolidates evidence and closes coverage gaps.
Use only a local test server and disposable credentials. The MVP sends plaintext traffic without TLS.

## Testing Strategy

Use JUnit 5 under `src/test/java/io/github/tlavu2004/postalwire/`. Mirror production packages and keep shared fixtures in `support/`. Add tests in the PR that introduces each behavior.

| Level | Example | Runner | Scope |
| --- | --- | --- | --- |
| Unit | `SmtpResponseTest.java` | Surefire, test | Parsing, validation, MIME and filtering with deterministic inputs |
| Integration | `SmtpClientIT.java` | Failsafe, integration-test and verify | Real loopback sockets, temporary storage, restart and recovery |
| End-to-end | `MailRoundTripE2EIT.java` | Failsafe via the same `*IT.java` pattern | Drive CLI input through send, sync, restart, read and export |

Run `./mvnw test` for quick feedback and `./mvnw -B clean verify` for the full suite. On Windows PowerShell use `.\mvnw.cmd -B clean verify`. Include E2E tests once. Bind Failsafe to both integration-test and verify so failures fail the build.

Use disposable accounts, temporary directories and a scripted Java ServerSocket on loopback with an OS-assigned port. Bound waits and close sockets and executors after each test. Keep the Java 8 server JAR for separate local compatibility checks. CI needs no external mailbox, secrets or private JAR.

## CI/CD

- **PW-1** — Run `.github/workflows/ci.yml` on pull requests targeting main and pushes to main. Check out the code, set up the project JDK with Maven dependency caching and run the full wrapper command above. Use read-only contents permission.
- **PW-3–11** — Extend the same build with each feature. Publish sanitized Surefire and Failsafe reports even on failure when available. Generate JaCoCo HTML/XML for unit and integration runs, preserving both sets of execution data. Exclude mailbox data, credentials, attachments and raw transcripts from artifacts.
- **PW-13** — Require a successful clean build and passing tests. Inspect coverage of protocol branches and error paths without imposing an initial percentage threshold.
- **PW-14** — Trigger `.github/workflows/release.yml` on version tags such as `v1.0.0`. Verify the tagged commit, match the tag to the Maven version and smoke-test the executable JAR with dependencies. Generate a SHA-256 checksum and publish both files to GitHub Releases only after success. Grant contents write permission only to the publishing job.

## Target structure

The JAR and mailbox are local only. The optional compose.yaml is planned after PW-14.

```text
postalwire-cli/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
├── docs/
│   └── blueprint/
│       └── mvp-blueprint.md
├── scripts/
│   ├── start-server.ps1
│   └── start-server.sh
├── tools/
│   └── test-mail-server/
│       └── test-mail-server-1.0.jar
├── data/
│   └── mailbox/
├── compose.yaml
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/io/github/tlavu2004/postalwire/
    │   │   ├── cli/
    │   │   │   └── Main.java
    │   │   ├── config/
    │   │   ├── model/
    │   │   ├── transport/
    │   │   │   └── SocketLineTransport.java
    │   │   ├── mime/
    │   │   ├── protocol/
    │   │   │   ├── smtp/
    │   │   │   │   ├── SmtpClient.java
    │   │   │   │   └── SmtpResponse.java
    │   │   │   └── pop3/
    │   │   │       ├── Pop3Client.java
    │   │   │       └── Pop3Response.java
    │   │   ├── service/
    │   │   └── storage/
    │   └── resources/
    │       └── config.example.json
    └── test/
        └── java/io/github/tlavu2004/postalwire/
            ├── protocol/
            │   ├── smtp/
            │   │   ├── SmtpResponseTest.java
            │   │   └── SmtpClientIT.java
            │   └── pop3/
            │       └── Pop3ClientIT.java
            ├── e2e/
            │   └── MailRoundTripE2EIT.java
            └── support/
                └── ScriptedMailServer.java
```

---

The CLI calls services. Services coordinate protocol clients, MIME codecs and storage. Only protocol clients use the shared socket transport. Add packages as their responsibilities appear.

## PW-1 — Bootstrap the Java CLI project

**Outcome:** a reproducible one-module build with intentional package boundaries.

- [ ] Add Maven configuration, select the JDK, enforce UTF-8, and add JUnit 5. (`chore(build): initialize Maven project`)
- [ ] Use io.github.tlavu2004.postalwire consistently in source and README and a minimal `Main` entry point. (`chore(structure): add application boundaries`)
- [ ] Add ignores for build/IDE output, secrets, local mail, attachments, logs, and the fake-server JAR. (`chore(repo): ignore generated and local files`)
- [ ] Add `scripts/start-server.ps1` for PowerShell and executable `scripts/start-server.sh` for POSIX shells. Enforce LF for shell scripts with .gitattributes. Resolve paths from the repository root via the script location, including paths with spaces. (`build(scripts): add portable mail server launchers`)
- [ ] Require Java 8 under `JAVA8_HOME` without changing JAVA_HOME or PATH. Validate the runtime, local JAR and distinct valid ports. Create the mailbox directory and run the server in foreground console mode with `-c -s <smtp> -p <pop3> -m <mailbox>`. Report actionable errors and propagate exits. (`feat(scripts): validate local server settings`)
- [ ] Use the same defaults for both scripts and future Compose setup. SMTP_PORT defaults to 2225, POP3_PORT to 3335 and MAIL_DIR to data/mailbox. Ignore generated data and keep the JAR at tools/test-mail-server/test-mail-server-1.0.jar outside version control. (`docs(setup): define shared server settings`)
- [ ] Smoke-test both launchers with defaults, overrides and missing prerequisites. Verify shutdown releases both ports and the client JDK remains unchanged. Keep these checks separate from the JAR-free CI suite. (`test(scripts): verify launcher parity`)
- [ ] Document the Java 8 fake-server command and verify its SMTP/POP3 ports with `telnet`, recording EHLO and UIDL support with a test mailbox. (`docs(setup): document local mail server`)

- [ ] Commit Maven Wrapper scripts and configuration. Wire Surefire, Failsafe and JaCoCo with a smoke test for each runner. (`chore(build): configure verification lifecycle`)
- [ ] Add CI with Maven caching and sanitized test and coverage artifacts. (`ci(github): verify pull requests and main builds`)

**Acceptance:** CI runs both smoke tests and produces reports, the CLI starts, and each launcher passes the local smoke checks including both protocol greetings.

**Squash title:** `PW-1: bootstrap the Java CLI project`

## PW-2 — Add configuration and domain models

**Outcome:** load only the connection settings and plain-text message data needed for the first send.

- [ ] Define `AppConfig`: identity, password, host, SMTP/POP3 ports, and connect/read timeouts. (`feat(config): define application configuration`)
- [ ] Add a structured `config.example.json` without real credentials. (`feat(config): add example JSON configuration`)
- [ ] Load and validate required fields, ports, timeouts, and email identity. (`feat(config): load and validate configuration`)
- [ ] Define `MailAddress` and `OutgoingMessage` with multiple To recipients, subject and plain-text body. Reject CR/LF in header inputs. (`feat(model): model plain-text mail`)

**Acceptance:** valid config loads, invalid config fails clearly, and no secret is committed.

**Squash title:** `PW-2: add configuration and mail models`

## PW-3 — Build socket protocol foundations

**Outcome:** SMTP and POP3 share reliable, testable line-oriented transport.

- [ ] Open raw sockets with connect/read timeouts. (`feat(protocol): add timed socket connection`)
- [ ] Build `SocketLineTransport` on buffered byte streams. Append one CRLF per write, strip only the delimiter on read, bound line length and distinguish clean EOF from truncated lines. Decode text only in protocol or MIME code. (`feat(transport): frame lines over TCP`)
- [ ] Record client/server transcript events with command names and reply codes only. Omit credentials, recipient arguments, message data and sensitive error text. (`feat(protocol): add safe protocol tracing`)
- [ ] Guarantee resource cleanup on every success and failure path. (`fix(protocol): close protocol resources safely`)
- [ ] Add a reusable ScriptedMailServer fixture for loopback protocol tests. (`test(support): script local mail exchanges`)
- [ ] Test fragmented replies, split CRLF, coalesced lines, oversized lines and EOF mid-reply with scripted streams. (`test(transport): cover TCP framing boundaries`)
- [ ] Test CRLF, timeouts, redaction, and cleanup. (`test(protocol): cover socket transport`)

**Acceptance:** transport tests pass and traces never expose credentials.

**Squash title:** `PW-3: add raw socket protocol foundations`

## PW-4 — Implement basic SMTP delivery

**Outcome:** send plain-text mail to one or more To recipients through raw SMTP.

- [ ] Model SMTP responses and validate replies per command and state. Distinguish transient 4xx from permanent 5xx failures. (`feat(smtp): model server responses`)
- [ ] Parse single-line and multi-line replies, including `250-` followed by `250 `. (`feat(smtp): parse multiline responses`)
- [ ] Connect, validate `220`, and issue `EHLO`. (`feat(smtp): establish SMTP session`)
- [ ] Implement `MAIL FROM`, multiple `RCPT TO`, and `DATA`. (`feat(smtp): add envelope commands`)
- [ ] Track each RCPT result. Send DATA only if at least one recipient was accepted. Require 354 before writing and report partial delivery without retrying accepted recipients. (`feat(smtp): handle partial recipient rejection`)
- [ ] Normalize CRLF and dot-stuff every serialized DATA line starting with a dot, including a lone dot, before appending the terminator. Test round trips. (`feat(smtp): frame SMTP data safely`)
- [ ] Serialize headers and body, append exactly one terminator line, require final 250 for acceptance and send QUIT. Report an unknown outcome if the final DATA reply is lost. (`feat(smtp): confirm message acceptance`)
- [ ] Expose a minimal `send` command through the mail service. (`feat(cli): send plain-text mail`)
- [ ] Test accepted and rejected command sequences with a scripted server. (`test(smtp): cover SMTP delivery`)

**Acceptance:** CLI delivery preserves dot-prefixed lines. Tests cover mixed and all-rejected recipients, unexpected replies and loss of the final acknowledgement.

**Squash title:** `PW-4: implement basic SMTP delivery`

## PW-5 — Complete recipients and MIME attachments

**Outcome:** outgoing mail satisfies To, CC, BCC, and attachment requirements.

- [ ] Extend OutgoingMessage with CC and BCC lists. Add CC to the envelope and visible `Cc` header. (`feat(smtp): support CC recipients`)
- [ ] Add BCC to the envelope while omitting any `Bcc` header. (`feat(smtp): support private BCC recipients`)
- [ ] Define `Attachment` and a MIME writer for UTF-8 `text/plain` and single-level `multipart/mixed` with Base64 attachments. Pass serialized bytes through PW-4 framing once. (`feat(mime): serialize multipart messages`)
- [ ] Support multiple `.txt`, `.docx`, `.pdf`, `.jpg`, `.zip`, and other binary files. (`feat(mime): support multiple attachment types`)
- [ ] Reject unreadable files and enforce a maximum of 3 MB per attachment before SMTP starts. (`feat(validation): validate attachments`)
- [ ] Encode non-ASCII subjects and filenames safely with UTF-8 MIME encoding. (`feat(mime): encode internationalized headers`)
- [ ] Test BCC privacy, dot-stuffing, Base64, multiple files, and size limits. (`test(mime): cover outgoing MIME messages`)

**Acceptance:** all recipients receive intact mail, To/CC cannot discover BCC addresses, and multiple valid attachments arrive intact.

**Squash title:** `PW-5: support recipients and MIME attachments`

## PW-6 — Implement POP3 retrieval

**Outcome:** authenticate and retrieve complete messages through raw POP3.

- [ ] Model `+OK`/`-ERR` replies and useful protocol errors. (`feat(pop3): model server responses`)
- [ ] Validate the greeting and authenticate with `USER`/`PASS`, redacting the password. (`feat(pop3): authenticate mailbox session`)
- [ ] Implement `STAT` and multi-line `LIST`. (`feat(pop3): list mailbox messages`)
- [ ] Model `RemoteMessageInfo` with session number, size and optional UIDL. Use UIDL when supported. Never use session numbers as persistent keys. (`feat(pop3): identify remote messages`)
- [ ] Implement `RETR`, dot-terminator handling, and POP3 dot-unstuffing. (`feat(pop3): retrieve raw messages`)
- [ ] Add `list` and `retr <number>` for a live session and verify a PW-4 message round trip against the local server. (`feat(cli): inspect remote mail`)
- [ ] Send `QUIT`, clean up safely, and test success/error flows. (`test(pop3): cover mailbox retrieval`)

**Acceptance:** retrieve intact raw messages with and without UIDL support. A missing terminator fails retrieval.

**Squash title:** `PW-6: implement POP3 mailbox retrieval`

## PW-7 — Parse and persist mail without duplicates

**Outcome:** keep mail available offline and avoid duplicate local records across retries and restarts.

- [ ] Configure and validate the mailbox root. Separate raw mail, Inbox metadata and account state. Define `StoredMessage` and `MessageMetadata` independently of outgoing mail. (`feat(storage): model local mail`)

- [ ] Parse sender, recipients, subject, date, Message-ID, and plain-text content. (`feat(mime): parse received messages`)
- [ ] Parse the PW-5 subset, decoding UTF-8 subjects, filenames and text before filtering. Preserve raw mail and flag unsupported MIME structures without guessing. (`feat(mime): parse received multipart mail`)
- [ ] Stage raw mail and metadata together, publish the complete record by atomic rename on the same filesystem, then update a rebuildable index. (`feat(storage): publish complete mail records`)
- [ ] Scope UIDLs by server and mailbox. Skip RETR only for committed records. If UIDL is unsupported, retrieve first and deduplicate by raw content hash. Document that identical copies can merge and Message-ID alone is unreliable. (`feat(storage): deduplicate local records`)
- [ ] Add `sync` and offline `read <id>` commands. (`feat(cli): sync and read local mail`)
- [ ] Recover clearly from partial or corrupt local state. (`fix(storage): handle interrupted writes`)
- [ ] Test repeated sync, renumbering, missing UIDL and crashes before publication or before index update. (`test(storage): verify durable deduplication`)

**Acceptance:** restart preserves one local record per identity. Committed UIDLs skip RETR. Interrupted downloads can retry and fallback sync may download again.

**Squash title:** `PW-7: persist mail without duplicates`

## PW-8 — Add folders, filters, and spam handling

**Outcome:** every message is routed deterministically from structured config.

- [ ] Add FilterRule and MailFolder, validate configured folder names and define Spam and Inbox defaults. (`feat(filter): model mailbox rules`)
- [ ] Implement case-insensitive sender matching. (`feat(filter): classify by sender`)
- [ ] Implement case-insensitive subject matching. (`feat(filter): classify by subject`)
- [ ] Implement case-insensitive body matching. (`feat(filter): classify by content`)
- [ ] Give spam matches precedence and route them to Spam. (`feat(filter): route spam messages`)
- [ ] Use the first matching ordinary rule in configuration order and unmatched mail to Inbox. (`feat(filter): apply folder rules`)
- [ ] Persist assignments and test precedence, multiple matches, and safe folder names. (`test(filter): cover classification rules`)

**Acceptance:** mail lands in Spam, a configured folder, or Inbox according to documented precedence.

**Squash title:** `PW-8: add configurable mailbox filtering`

## PW-9 — Manage read state and received attachments

**Outcome:** unread state and attachment handling survive restarts.

- [ ] Mark newly downloaded messages unread and show that state in listings. (`feat(mailbox): track unread messages`)
- [ ] Mark opened messages read and persist the transition atomically. (`feat(mailbox): persist read state`)
- [ ] Restore read/unread state after restart. (`feat(mailbox): restore message state`)
- [ ] Decode text and binary MIME attachments. (`feat(mime): decode received attachments`)
- [ ] Configure an export directory and export selected attachments without path traversal or accidental overwrite. (`feat(storage): save attachments safely`)
- [ ] Test persistence and byte-for-byte attachment integrity. (`test(mailbox): cover state and exports`)

**Acceptance:** read state survives restart and attachments export without corruption.

**Squash title:** `PW-9: add read state and attachment export`

## PW-10 — Deliver the interactive CLI

**Outcome:** all core features are usable through console menus.

- [ ] Reuse existing command handlers in menu actions for send, manual sync, browse mail, and exit. (`feat(cli): add main menu`)
- [ ] Prompt for multiple To/CC/BCC recipients, subject, multi-line body, and attachments. (`feat(cli): add composition flow`)
- [ ] Show a readable redacted SMTP trace and exact failure stage. (`feat(cli): display send progress`)
- [ ] List folders and show sender, subject, and unread markers. (`feat(cli): add mailbox browser`)
- [ ] Add message navigation, reading, refresh, and attachment-save prompts. (`feat(cli): add reading flow`)
- [ ] Turn config, validation, network, auth, and storage failures into concise messages. (`feat(cli): handle errors clearly`)
- [ ] Test input parsing and service orchestration. (`test(cli): cover interactive workflows`)

**Acceptance:** users can send, sync, browse, read, and save attachments entirely from the CLI.

**Squash title:** `PW-10: deliver the interactive mail client CLI`

## PW-11 — Add automatic mailbox sync

**Outcome:** periodically download mail using the interval from config.

- [ ] Add SyncConfig with enablement and a validated positive interval in seconds, defaulting to 10 seconds for the assignment scenario. (`feat(config): configure automatic sync`)
- [ ] Schedule the same idempotent sync service used by manual sync. (`feat(sync): schedule mailbox downloads`)
- [ ] Prevent overlapping runs and coordinate background work with CLI access. (`fix(sync): serialize synchronization`)
- [ ] Report results without corrupting prompts or revealing credentials. (`feat(cli): report background sync`)
- [ ] Stop the scheduler cleanly on exit. (`fix(sync): shut down background work`)
- [ ] Test timing, overlap, deduplication, recovery, and shutdown. (`test(sync): cover automatic downloads`)

**Acceptance:** new mail arrives at the configured interval without duplicates or overlapping syncs.

**Squash title:** `PW-11: add configurable automatic mailbox sync`

## PW-12 — Save outgoing mail in a local Sent folder

**Outcome:** after sending a message, the sender can open it in Sent on the same device, even while offline.

- [ ] Save one copy per send in the current account's local Sent folder after the final SMTP `250` reply to DATA, even if QUIT fails. Skip rejected sends and sends with an unknown outcome. (`feat(sent): save accepted messages locally`)
- [ ] Preserve the outgoing MIME message with its attachments before SMTP dot-stuffing. Keep BCC addresses in private local metadata only. (`feat(sent): preserve message content and recipient privacy`)
- [ ] Let the user list and open Sent messages from the CLI. Keep Sent separate from POP3 downloads, incoming filters and unread counts. (`feat(cli): browse sent mail offline`)
- [ ] If local storage fails after SMTP acceptance, tell the user the server accepted the message but the copy could not be saved. Never resend automatically. (`fix(sent): distinguish local save failures from send failures`)
- [ ] Test acceptance, rejection, missing final reply, failed QUIT, local write failure and offline access after restart. Verify that repeated sync leaves Sent unchanged. (`test(sent): cover local sent history`)

**Acceptance:** send one message to several recipients, restart offline and open one copy in Sent with intact attachments. The client never adds the sender as an extra SMTP recipient.

**Squash title:** `PW-12: save and browse sent mail locally`

## PW-13 — Harden and verify the MVP

**Outcome:** every required success and failure scenario has evidence.

- [ ] Add end-to-end coverage for To/CC/BCC, Unicode, multiple attachments, filters, Spam, read state, and repeated sync. (`test(e2e): cover required workflows`)
- [ ] Test server offline, timeout, invalid address, empty fields, bad credentials, malformed replies, and empty mailbox. (`test(errors): cover failure scenarios`)
- [ ] Exchange UTF-8 messages with binary attachments in both directions with Thunderbird on the local server. Compare filenames and bytes and record unsupported MIME forms. (`test(interop): verify Thunderbird compatibility`)
- [ ] Compare SMTP/POP3 traces with `telnet` or Wireshark and document fake-server behavior. (`test(protocol): verify wire exchanges`)
- [ ] Verify passwords and BCC recipients never leak through logs, headers, or errors. (`test(security): prevent sensitive data disclosure`)
- [ ] Verify a clean-clone build using only documented prerequisites. (`test(release): verify reproducible setup`)

- [ ] Check that failing integration tests fail CI, reports contain no secrets and coverage includes both runners. (`test(ci): verify quality gates and artifacts`)

**Acceptance:** `./mvnw -B clean verify` passes from a clean checkout and every graded feature has manual or automated evidence.

**Squash title:** `PW-13: harden and verify the MVP`

## PW-14 — Prepare documentation and portfolio evidence

**Outcome:** reviewers can run, understand, and assess the project from the repository.

- [ ] Document purpose, raw-socket constraint, features, architecture, prerequisites, config, and run commands in `README.md`. (`docs(readme): document PostalWire MVP`)
- [ ] Explain protocol flows, MIME, storage, deduplication, filter precedence, and read-state persistence. (`docs(design): explain technical decisions`)
- [ ] Add an honest complete/partial/missing feature table and known limitations. (`docs(status): report completion`)
- [ ] Add sanitized traces and screenshots/GIF showing send, sync, folders, unread state, and attachments. (`docs(demo): add working evidence`)
- [ ] Document test accounts without passwords and cite protocol/reference sources. (`docs(references): add setup and sources`)
- [ ] Document release packaging and keep academic report/submission rules separate from public source. (`docs(release): add packaging guidance`)

- [ ] Build a self-contained executable JAR and test its entry point. (`build(release): package executable mail client`)
- [ ] Add the version-tag workflow and verify the JAR and checksum in a dry run before publishing. (`ci(release): publish verified CLI artifacts`)

**Acceptance:** the release dry run succeeds and a new reviewer can build, run, understand, and evaluate the project without private guidance.

**Squash title:** `PW-14: document and present the completed MVP`

---

## MVP completion gate

- [ ] All SMTP/POP3 traffic uses raw Java sockets and no forbidden protocol library.
- [ ] Sending supports multiple To/CC, private BCC, and multiple attachments up to 3 MB each.
- [ ] Each accepted send has one local Sent copy available offline after restart, or the CLI explicitly reports a local save failure.
- [ ] Repeated sync keeps one committed record per mailbox identity across restarts. Known UIDLs skip retrieval. Fallback limitations are documented.
- [ ] Sender, subject, content, and spam rules route messages persistently; Inbox is the fallback.
- [ ] Read state and downloaded-message identities survive restarts.
- [ ] Received attachments export intact.
- [ ] Manual and periodic sync work without duplication or overlap.
- [ ] Failures are useful and do not leak credentials.
- [ ] CI verifies a clean checkout and publishes sanitized reports. The release dry run produces a runnable JAR and matching SHA-256 checksum.
- [ ] Documentation and demo evidence match actual behavior.

## Post-MVP options

### Priority follow-up — Docker Compose for the fake server

- Add `compose.yaml` with a pinned Java 8 runtime image. Mount the user-supplied JAR read-only and MAIL_DIR as writable persistent storage. Run the server in console mode without a host Java 8 installation.
- Publish both ports on 127.0.0.1 only using the PW-1 defaults and overrides. Run either Compose or a native launcher at a time. Document `docker compose up -d`, logs and `docker compose down`.
- Verify both greetings, then send a message and retrieve it after container recreation. Confirm the mailbox survives shutdown. Keep Docker optional for the client and CI.

### Other extensions

Defer nested multipart, HTML rendering, inline images and full MIME compliance. Add quoted-printable only if required for test-server interoperability.

Create new `PW-n` items only after PW-14 for real TLS with `SSLSocket`, a REST adapter, multi-module extraction after a second delivery mechanism exists, a React/SQL application, or WebSocket protocol traces.

**Guiding principle:** add a module or layer only when a real responsibility boundary exists. Preserve the raw-protocol learning value and avoid infrastructure that does not serve an MVP requirement.

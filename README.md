# PostalWire

> Local testing only. The MVP uses plaintext SMTP and POP3 without TLS. Use disposable test accounts and never enter real email credentials.

PostalWire is a small command-line mail client implemented from scratch in Java. It communicates directly with an SMTP server to send mail and a POP3 server to retrieve it, using raw `Socket` connections rather than JavaMail/Jakarta Mail.

The project is intentionally an MVP: its purpose is to demonstrate application-layer protocol knowledge, text-based network communication, and careful resource/error handling without prematurely adding Spring, a database, or a frontend.

## What it demonstrates

- SMTP flow: `EHLO` → `MAIL FROM` → `RCPT TO` → `DATA` → `QUIT`
- POP3 flow: `USER` → `PASS` → `STAT`/`LIST` → `RETR` → `QUIT`
- Response-code parsing, multi-line responses, socket timeouts, and clean shutdown
- A clear separation between protocol logic, the CLI, and the message model

## Architecture

Planned Maven layout. Start at the repository root with pom.xml and the Java entry point in PW-1. Add packages as features land and the release workflow in PW-14.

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

`protocol/` uses the shared socket transport in `transport/` and must not depend on the CLI. This boundary keeps a future REST adapter or other delivery mechanism from requiring changes to the protocol layer.

## Requirements

- JDK 25 or another supported LTS JDK for the client
- Java 8 to run the supplied `test-mail-server-1.0.jar`
- Maven (if the project uses Maven) or a JDK with `javac`/`java`
- `telnet` for a quick manual port/connectivity check

## Local mail server

**Planned for PW-1.** Place the [test server JAR](https://github.com/eugenehr/test-mail-server/releases/download/1.0/test-mail-server-1.0.jar) in `tools/test-mail-server/`. Set `JAVA8_HOME` to the Java 8 installation directory and keep the client JDK in `JAVA_HOME`. Once implemented, run one launcher from the repository root.

| Environment | Command |
| --- | --- |
| Windows PowerShell | `.\scripts\start-server.ps1` |
| Linux, macOS or Git Bash | `./scripts/start-server.sh` |

Both scripts will use `SMTP_PORT=2225`, `POP3_PORT=3335` and `MAIL_DIR=data/mailbox` unless overridden. Use disposable accounts and keep the JAR and mailbox out of Git.

**Planned after PW-14.** The optional `compose.yaml` will run the same JAR with Java 8 inside Docker. Use `docker compose up -d` and `docker compose down` for this mode. Stop the native server first to avoid port conflicts.

## Build and run

The implementation is still being built from the MVP checklist. Once the Maven build is present:

```bash
mvn test
mvn package
java -cp target/classes io.github.tlavu2004.postalwire.cli.Main
```

The CLI should ask for the recipient, subject, and body, print a redacted SMTP trace, retrieve the message through POP3, and print the retrieved content for comparison. Configure the server host, SMTP/POP3 ports, and test credentials through the project’s chosen configuration mechanism; never hard-code real credentials.

## Testing checklist

- Send a message to a test mailbox and retrieve it through POP3.
- Verify the content against Thunderbird or a direct `telnet` session.
- Verify connection-refused, malformed-address, timeout, and empty-`DATA` cases.
- Add JUnit 5 tests for response parsing, especially `250-` versus `250 ` multi-line responses.

## Why raw sockets?

Using a mail library would make sending mail easier, but would hide the protocol exchange this project is intended to study. Implementing the client directly makes the SMTP/POP3 command sequence, response codes, line termination, and socket lifecycle explicit. It is an educational and portfolio project, not a replacement for a production mail library.

## Scope and roadmap

See the [MVP blueprint](docs/blueprint/mvp-blueprint.md) for the 13 planned PRs and post-MVP options.

## License

No license has been selected yet. Add one before publishing the repository for reuse by others.

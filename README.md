# PGP vs. S/MIME: Can Stronger Email Security Reduce Phishing and Spam?

**Leonardo Fabio Sandoval Lozano — University of Central Florida (UCF), 2025**  
Graduate research project, Foundations of Computer Security and Privacy (CAP 5150).

## Research question

How do OpenPGP and S/MIME improve message confidentiality, integrity and sender authentication compared with transport-layer encryption alone? What technical and human trust limitations prevent these protections from eliminating phishing and spam?

This project compares three controlled email-submission scenarios using a shared experimental mail infrastructure. It distinguishes transport security from message-layer cryptographic protection.

## Experimental environment

The lab uses a Postfix/Dovecot server, Bob (macOS) as sender and Alice (Ubuntu) as recipient. The study uses Swaks for SMTP submission, GnuPG for OpenPGP, OpenSSL for S/MIME/CMS, and Wireshark for protocol inspection. The companion [SMTP-IMAP repository](https://github.com/leofab701/SMTP-IMAP) contains server documentation and selected lab certificate artifacts.

```mermaid
flowchart LR
    B["Bob: sender"] -->|"SMTP submission / STARTTLS"| S["Postfix / Dovecot"]
    S -->|"Mailbox access"| A["Alice: recipient"]
    B -.->|"Optional message signing and encryption"| A
```

The diagram is conceptual; the dotted edge represents message-layer protection, not a direct network connection.

## Experimental design and recorded observations

| Scenario | Message-layer mechanism | Recorded SMTP evidence |
| --- | --- | --- |
| 1. Baseline | Plain application-layer body; no end-to-end cryptography | STARTTLS, TLS 1.3, successful authentication and message queue acceptance |
| 2. OpenPGP | GnuPG signing and encryption; inline ASCII-armored OpenPGP payload | TLS 1.3, successful authentication, armored PGP message accepted by server |
| 3. S/MIME | OpenSSL signing followed by encryption; PEM PKCS#7/CMS envelope | TLS 1.3, successful authentication, encrypted envelope accepted by server |

All three transcripts show a successful TLS negotiation and SMTP authentication. **They also report failed CA verification for the self-signed server certificate.** An encrypted connection is not equivalent to an authenticated server connection; this is an important trust-validation limitation of the recorded experiment.

The academic report describes successful recipient-side decryption and signature verification for the two protected scenarios. The committed SMTP transcripts primarily demonstrate payload representation and server queue acceptance, not independent proof of final delivery or recipient-side verification.

## Repository contents

| Exhibit | Description |
| --- | --- |
| [SMTP_Baseline.rtf](SMTP_Baseline.rtf) | Transport-protected baseline SMTP transcript |
| [Scenerio2_PGP_signed_encrypted.rtf](Scenerio2_PGP_signed_encrypted.rtf) | GnuPG signing/encryption and SMTP submission exhibit |
| [Scenerio3_S:MIME_signed_encrypted.rtf](Scenerio3_S%3AMIME_signed_encrypted.rtf) | OpenSSL sign-then-encrypt and SMTP submission exhibit |

Original filenames are retained for provenance. The OpenPGP exhibit uses inline armor rather than demonstrating a complete RFC 3156 PGP/MIME message; the S/MIME exhibit uses a PEM envelope rather than establishing full mail-client interoperability.

## Security properties and trust assumptions

| Property | TLS-only baseline | OpenPGP | S/MIME |
| --- | --- | --- | --- |
| Transport confidentiality | Yes, on the tested connection | Same | Same |
| Message-body confidentiality beyond the mail server | No | Intended, subject to correct encryption and key protection | Intended, subject to correct encryption and key protection |
| Cryptographic sender signature | No | OpenPGP signing key | X.509-associated signing key |
| Identity validation | SMTP authentication and server certificate validation | Verified public-key identity/fingerprint | Trusted certificate chain and identity checks |

For the signed-and-encrypted messages, Bob's private signing key signs the content; Alice's public encryption key protects it. Alice's private key decrypts it, and Bob's verified public key verifies the signature. The sender's signature does not establish that the message is benign, and conventional outer email headers may remain exposed.

## Reproducibility and responsible use

This repository is an experimental evidence archive, not an automated test suite. To repeat the study, build an isolated mail environment, create fresh lab identities and certificates, establish certificate and public-key trust, and compare the three scenarios using the same transport configuration and benign message content. Independently verify recipient-side decryption and signatures, and preserve sanitized logs.

**Historical exhibits contain authentication material. Do not reuse the credentials or publish additional unredacted logs.** Rotate any credentials that remain valid, and use fresh lab-only secrets. Do not disable certificate verification or bypass public-key trust checks outside a controlled test.

## Limitations and implications

- No measured phishing or spam reduction, user study, or statistical comparison is established by these exhibits.
- SMTP queue acceptance does not establish inbox delivery, correct rendering, or successful signature verification.
- The tested certificate-validation failure and inline/PEM formats limit conclusions about production deployments.
- Cryptographic protection cannot prevent malicious content from a compromised or legitimately authenticated sender.
- Future work: verified certificate chains, interoperable MIME formats, controlled tampering tests, repeatable recipient-side verification, and usability evaluation.

The project demonstrates security experiment design, protocol analysis and investigation of trust-boundary failures. These are complementary to trustworthy AI research, but this is a cybersecurity study, not an AI experiment.

## References

- [SMTP — RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)
- [SMTP STARTTLS — RFC 3207](https://www.rfc-editor.org/rfc/rfc3207)
- [TLS 1.3 — RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
- [OpenPGP — RFC 9580](https://www.rfc-editor.org/rfc/rfc9580)
- [PGP/MIME — RFC 3156](https://www.rfc-editor.org/rfc/rfc3156)
- [S/MIME 4.0 — RFC 8551](https://www.rfc-editor.org/rfc/rfc8551)

Academic project, not a peer-reviewed publication. No software license is specified.

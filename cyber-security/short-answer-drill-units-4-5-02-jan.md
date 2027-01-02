# Cyber Security (BCC301) — Short-Answer Drill, Units 4–5 (2 Jan)

Cover the right column, answer in 3–5 lines, then check.

## Unit 4 — Understanding Computer Forensics

| Question | Answer skeleton |
| --- | --- |
| What is computer forensics? | Scientific collection, preservation, analysis and presentation of digital evidence for legal use. |
| Forensics life cycle | Identification → preservation → collection → examination → analysis → presentation/reporting. |
| Chain of custody | Documented record of who handled evidence, when and why — proves evidence was not tampered with. |
| Volatile vs non-volatile evidence | Volatile is lost on power-off (RAM, running processes, network connections); collect it first. Non-volatile survives (hard disk, files). |
| Order of volatility | CPU/cache → RAM → network state → running processes → disk → backups/archival media. |
| Hashing in forensics | A hash (e.g. SHA-256) fingerprints data; matching hashes prove the copy is identical to the original. |
| Write blocker | Hardware/software preventing any writes to the evidence disk during imaging. |
| Deleted file recovery | Deleted data often remains until overwritten; file carving recovers it from unallocated space. |
| Digital evidence requirements | Admissible, authentic, complete, reliable, believable. |
| Locard's principle | Every contact leaves a trace — attacker activity leaves artefacts (logs, timestamps, registry). |
| Live vs dead analysis | Live: on a running system (captures volatile data). Dead: on a powered-off disk image (safer, repeatable). |

## Unit 5 — Security Policies and Cyber Laws

| Question | Answer skeleton |
| --- | --- |
| What is a security policy? | Formal rules defining acceptable use, responsibilities and protection of information assets. |
| Components of security policy | Purpose/scope, acceptable use, access control, password policy, incident response, roles, enforcement, review. |
| Need for cyber laws | Define offences/punishments, legal recognition of electronic records/signatures, jurisdiction, deterrence. |
| IPR | Intellectual Property Rights — copyright, patent, trademark, trade secret protection for creations. |
| Copyright vs patent | Copyright protects expression (software code, text); patent protects inventions/processes. |
| DPDP Act 2023 | India's Digital Personal Data Protection Act — consent-based processing of personal data, rights of data principals, duties of data fiduciaries, penalties via Data Protection Board. |
| CERT-In | Indian Computer Emergency Response Team — national nodal agency for incident response and advisories. |
| Digital signature | Cryptographic proof of authenticity/integrity of an electronic record; legally recognised under IT Act. |

## IT Act 2000 — section table (reproduce from memory)

| Section | What it covers |
| --- | --- |
| 43 | Penalty for unauthorised access, damage, data theft from a computer system |
| 43A | Compensation for failure to protect sensitive personal data |
| 65 | Tampering with computer source documents |
| 66 | Computer-related offences (dishonest/fraudulent acts under Sec. 43) |
| 66B | Receiving stolen computer resource/communication device |
| 66C | Identity theft (fraudulent use of password/digital signature/unique ID) |
| 66D | Cheating by personation using computer resource |
| 66E | Violation of privacy (publishing/transmitting private images) |
| 66F | Cyber terrorism |
| 67 | Publishing/transmitting obscene material electronically |
| 69 | Government power to intercept/monitor/decrypt information |
| 72 | Breach of confidentiality and privacy by persons with authorised access |
| 72A | Disclosure of information in breach of lawful contract |

## One-line traps examiners love

- Phishing is a *type* of social engineering, not a separate category.
- A worm does not need a host file; a virus does.
- Volatile evidence is collected *first*, before switching the machine off.
- Hash proves integrity, not confidentiality.
- MFA needs factors from *different* categories — password + PIN is still one factor type.
- Section 66C = identity theft; 66D = cheating by personation. Do not swap them.

## Closed-book check

- [ ] I can write the forensics life cycle and chain of custody from memory
- [ ] I can reproduce the IT Act section table (43, 65, 66, 66B–66F, 67, 69, 72, 72A)
- [ ] I can explain all six one-line traps without looking

# ETERIVA | Digital legacy pilot
Technical whitepaper 1.2 · December 2026 · Public draft

## What happens to a letter when its author goes quiet?
A lost phone, a long trip and a death can look identical to software. ETERIVA tests whether a waiting period and trusted contacts make the release of an encrypted message easier to understand. Silence is not proof of death. This pilot is not a legal will, an executor, an asset custodian or a service for real secrets.

## Roles and timing
The sender designates one recipient and three distinct guardian accounts. Different accounts do not prove independent human identities. Let D be the current check-in deadline. A successful sign-in renews it. At D + 15 days, guardians may confirm that the sender is unreachable. Before D + 30 days the recipient cannot retrieve the packet, even with unanimous votes. From D + 30 days, two distinct current votes are required. A pause blocks new votes and retrieval. Resuming starts a fresh period. Renewing makes votes for the old deadline inapplicable. These rules cannot undo a previous download.

A 30-day interval makes days 45 and 60 the first voting and retrieval boundaries. Eligibility lets a recipient request a packet. It does not automatically email the letter.

## Data and keys
The browser generates a fresh AES-256-GCM message key and a 96-bit random IV. Sender and recipient identifiers are authenticated as additional data. The service stores the encrypted packet and operational metadata, including relationships, deadlines and votes. The sender must arrange separate, secure delivery of the key. The optional EV1 backup protects the key with a passphrase-derived key using PBKDF2-HMAC-SHA256, 600,000 iterations, a random 16-byte salt and AES-GCM bound to the deposit identifier. Weak passphrases are vulnerable to guessing. Account recovery cannot restore missing message keys.

## Trust assumptions and failure modes
The design relies on the delivered client, device, service clock, access controls and database availability. A compromised client could capture plaintext. Guardian collusion, mistaken votes, duplicate identities and loss of access remain risks. The pilot has not received an independent audit. Use only invented examples. Never share credentials, wallet secrets or real documents with the project.

## Token experiment
The vault requires no wallet or token. The experimental SPL mint on Solana Devnet is E4HMmmzwPioVVc5aPFDTeoA3rgGrpfEAtDNGzvhFJGdm. The initial test supply was 1,000,000 units with six decimals. This is not an offer, a mainnet allocation or a promise of future tokens. Optional founder support is separate from the test token and confers no ownership, returns or product rights.

## Pilot evaluation
We test whether visitors distinguish voting from release, recognize the effect of a new check-in and understand the difference between login recovery and message-key recovery. The optional Day 45 poll counts answers by UTC day and source. Repeat answers are possible. We do not equate these totals with unique users. Public feedback must contain only fictional examples.

## Before real use
Independent review, recovery and outage drills, real-device validation, verified notification delivery and jurisdiction-specific legal review remain open. Android 1.0 is an experimental build, separate from this web release. No launch date is promised.

[Try the pilot](https://eteriva-vault-81e47.viridhill1024.chatgpt.site/testing.html?utm_source=github) · [Project](https://github.com/Mahdilore/ETERIVA) · [Updates](https://t.me/ETERIVAETRV)

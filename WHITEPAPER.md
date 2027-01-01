# ETERIVA | Digital legacy pilot — Technical whitepaper 2.0
Public discussion draft · 1 January 2027 · No offer of tokens or financial services.

## 1. Purpose
ETERIVA explores a simple question: can someone prepare a message today, retain control during life and let a chosen person receive it later under carefully reviewed conditions? Inactivity is not proof of death. A missed check-in can be caused by an outage, loss of access, illness or deliberate absence. This project is a fictional-data pilot, not a will, executor, trust, asset custodian, certified preservation service or a legal determination of death.

## 2. Product
The public pilot contains a browser-based Day 45 challenge, a multilingual test vault, a portable local encryption lab and an experimental token tracker. The web vault currently uses five languages (English, Persian, Arabic, Simplified Chinese, Japanese). Its public landing page supports additional languages. The guide bot package has ten languages and is not yet connected. The Android 1.0 experimental APK is separately downloadable and has not been validated on a physical device. The Legacy Lab is installable on compatible browsers and caches only its public static shell; device-specific offline installation still needs testing. It creates and restores an ETV1 archive locally with an optional file up to 700 KB and a note up to 2,000 characters. Nothing is uploaded by this workflow. This is not the timed release vault. The online vault supports text and one small encrypted attachment; direct email, shipping, gifts, cryptocurrency inheritance and real asset transfers are not enabled.

## 3. Roles and timing
A sender selects one different recipient and three distinct guardian accounts. Different accounts do not establish independent human identities. D is the check-in deadline set on the service. Successful login resets D; a valid check-in renews D; a pause blocks new votes and recipient access; resumption starts a fresh period. From D+15 days guardians may attest that the sender is unreachable. From D+30 days at least two current votes are required for a recipient request. Previous votes tied to an earlier deadline are invalid. No automatic email or irreversible transfer follows the timer. Revocation cannot claw back a packet already downloaded. Before a real service, require authenticated guardians, multi-channel notification evidence, manual dispute/hold and independent legal verification of release conditions. No production release on timer alone.

## 4. Cryptography and availability
Online: a fresh random AES-256-GCM key encrypts each deposit with a 96-bit random IV and sender/recipient identifiers as authenticated additional data. The service stores ciphertext and operational metadata, not the message key. Sender must arrange separate secure key delivery. EV1 wraps the message key using a passphrase-derived PBKDF2-HMAC-SHA256 key (600,000 iterations), fresh salt and IV, and deposit ID binding. ETV1 local archives are a different format: AES-256-GCM directly protects a JSON payload including the note and base64 file, with PBKDF2-HMAC-SHA256, fresh 16-byte salt and 12-byte IV and authenticated format parameters. Both formats need strong independent passphrases; loss of a key or passphrase means loss of access. Account recovery codes rotate a login credential once and cannot recover encryption keys or authenticator seed. No blockchain key, token balance or seed phrase is used for these functions.
The server may see relationships, deadlines, votes, ciphertext and IP-derived rate-limit identifiers. The delivered client, device, runtime, server clock and database are trusted parts of this prototype. A malicious client update can capture plaintext; two colluding guardian accounts can falsely approve. Availability, audit and key succession are unresolved production risks. Static cache integrity, offline upgrades and physical device testing are required.

## 5. ETRV: optional experiment, not required to use the product
Network: Solana Devnet; standard SPL Token. Mint:
`E4HMmmzwPioVVc5aPFDTeoA3rgGrpfEAtDNGzvhFJGdm`
The archived finalized snapshot at slot 538968008 recorded 1,000,000 units, six decimals, no mint or freeze authority, and full supply held in one founder wallet. The archived snapshot is historical. A separate read-only live check on 1 January 2027 at finalized slot 539450508 matched that baseline, including full supply in the original wallet, no delegated allowance or separate close authority and the archived metadata/logo hashes. Metadata may still be mutable. This is a point-in-time observation, not an audit or guarantee of future state. There is no test-token market price, monetary value, live buy/sell, future token entitlement, equity, dividend, yield or guaranteed return. The open read-only checker rejects mismatching network, mint and supply and reports unavailable data rather than displaying invented balances.
An optional future voucher-like payment utility is being explored: a 10% discount from a USD-denominated service fee. The public lab uses a manually entered hypothetical conversion rate and integer arithmetic, not an oracle or transaction. Free access to the pilot is unaffected by wallet ownership. A token is not needed for encryption, authentication or guardian consent.
Any future mainnet supply, allocation, treasury addresses, distribution, lock schedule, jurisdiction and payment provider must undergo separate approval and independent review. Test units shall not be converted to real units. No exchange listing, market making, public offer or promise of future liquidity is planned for this pilot.

## 6. Economics and limits
Proposed pricing hypotheses, not available for purchase: annual membership $1; email $0.50; voice delivery $1; file delivery $2; domestic postal delivery starting at $7 subject to destination and fulfillment costs. Actual postage, gift cost, customer support, secure storage and dispute review need to be modeled and paid upfront; no indefinite storage or delivery guarantees. Small payments may cost more to process than their face value; a prepaid service credit model or conventional payment may be preferable to a transferable token. Separate optional real SOL support to the founder is not a purchase or investment and provides no product entitlement. No further spending or fundraising change is authorized in this release.

## 7. Research and quality
Evaluate: comprehension of D+15 and D+30, ability to pause/reset, failure of incorrect key or tampered archive, accessibility on RTL and CJK devices, completion rate of local archive restoration, safe feedback. Aggregate optional Day 45 answers are not unique users. The pilot should never collect actual wills, identifying medical documents, personal contacts or wallet secrets. Initial product success is evidence of user understanding and trust, not token price or trading volume.

## 8. Gates, not launch dates
1. Fictional-data product and test coverage.
2. Consented user research, supported devices, key recovery drills, accessibility and dependable notifications with test addresses.
3. Independent security audit, response plan, storage/retention policy, operator succession, transparent data deletion and disclosure; legal assessments of estate, privacy, payments and sanctions.
4. Qualified jurisdiction and lawful service/payment arrangements. Only then consider real product services, token utility or separate mainnet launch, each with explicit approval.
No production availability, financial return, compliance status, partnership or audit is claimed.

## 9. References (reviewed 2027-01-01)
- Solana: [Token authority](https://solana.com/developers/docs/tokens/basics/set-authority); [SPL token program](https://spl.solana.com/token/).
- [MDN Web Crypto AES-GCM parameters](https://developer.mozilla.org/en-US/docs/Web/API/AesGcmParams).
- Google [Inactive Account Manager](https://support.google.com/accounts/answer/3036546?hl=en); Apple [Legacy Contact](https://support.apple.com/en-us/102631).
- European Union [MiCA Regulation](https://eur-lex.europa.eu/eli/reg/2023/1114/oj); European Commission [GDPR principles](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en).
- OFAC [Iran communications authorization FAQ 1110](https://ofac.treasury.gov/faqs/1110/); US SEC [Crypto asset transactions](https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/transactions-involving-crypto-assets).
- [Telegram Bot API](https://core.telegram.org/bots/api).
These references are design/legal issue markers, not endorsements or legal clearance.

[Try Legacy Lab](https://eteriva-vault-81e47.viridhill1024.chatgpt.site/lab/index.html) · [Try Day 45](https://eteriva-vault-81e47.viridhill1024.chatgpt.site/testing.html) · [GitHub](https://github.com/Mahdilore/ETERIVA) · [Telegram](https://t.me/ETERIVAETRV)

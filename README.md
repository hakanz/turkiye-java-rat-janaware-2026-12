# Java RAT targeting Türkiye: traits shared with JanaWare / SoupDealer

[Türkçe](README.tr.md) · **English**

Static analysis of a three-layer malicious JAR distributed on 29 December 2026 through a Turkish "price quote" phishing e-mail with a Google Drive link. It unpacks to an Adwind-derived remote access trojan.

> **No malware is hosted here.** This repository contains reports and indicators only. Malicious addresses are defanged with `[.]`.

## Reports

- [Technical analysis, English (PDF)](reports/Technical_Analysis_EN.pdf)
- [Teknik analiz, Türkçe (PDF)](reports/Teknik_Analiz_TR.pdf)
- [Indicators (CSV)](iocs.csv)

## Key indicators

| Type | Value |
|---|---|
| Layer 1, delivered JAR (SHA-256) | `39429c1ad3a47d006d363e5b7b71cb2150f1484b196f825736b6b990b731fabc` |
| Layer 2 (SHA-256) | `05372cf8d2a7301b03de9040ab7afacab3a554a2bc0ea433fcd1a4fde1c277fd` |
| Layer 3, RAT (SHA-256) | `75fffb385e583c11e85fd86e1e5b2bdeb08a432c5b20f69f84aae765b786fafd` |
| C2 | `logistics[.]monster`, TCP 46567 and 46568 |
| C2 IP (DNS on 30 December 2026) | `143.246.192[.]130` |
| Sender (may be spoofed or compromised) | `vevo[@]vevo[.]fashion` |

## Overlap with published research

These traits match those described by [VMRay Labs](https://www.vmray.com/attacks-on-turkiye-breaking-janaware-and-unmasking-the-soupdealer-developer/) on 4 December 2026:

- C2 password `04d3978c339e5601d4eb7411946b691c746a6438`
- Crypter password `643255381148`
- Hard-coded hardware ID `FD6FADEAE941B539`
- Build machine clock set to UTC+7
- Misspelled identifier `veriableGenerate`

The delivery method, Türkiye geofence and JAR inflation also match the [Acronis TRU report on JanaWare](https://www.acronis.com/en/tru/posts/new-janaware-ransomware-targets-turkey-via-adwind-rat/).

**Assessment:** a common code source is very likely. This is an inference. It does not identify a person, and the developer and the sender may be different people.

## Limitations

- Independent, AI-assisted static analysis. The sample was never executed and the C2 was never contacted.
- No file-encryption code was found in this JAR. It can run server-delivered modules in memory; none were obtained.
- The sample stops working after 4 January 2027, 17:00 UTC.

Corrections are welcome through Issues. Please do not attach malware samples or victims' personal data.

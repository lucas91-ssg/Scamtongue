# 🛡 SCAMTONGUE v2 — IMMUNITY SUITE
**The scam detector that speaks your mother tongue.** Offline · Zero-knowledge · Community-signed rule-packs.

Phishing is the #1 cybercrime vector on Earth, yet nearly every defense tool only reads English.
Scams in Urdu, Dari, Turkish or Spanish slip through every filter while families lose their savings.
SCAMTONGUE runs **six defense engines entirely on-device** — no server, no signup, no bytes uploaded:

1. 🎣 **Scam grammar analyzer** — urgency, secrecy, bait, fake authority, OTP/CVV harvesting,
   disguised links, channel-shift, panic styling — detected in EN / ES / TR / UR / FA.
2. 🔗 **Link forensics** — Cyrillic/Greek homoglyph decode, typosquatting (Levenshtein vs real
   brands), punycode `xn--`, abusive TLDs, raw IPs, shorteners, explicit ports.
3. 📧 **Email header forensics** — parses SPF / DKIM / DMARC from `Authentication-Results` and
   cross-checks From vs Return-Path vs Reply-To.
4. ⚖️ **Data-rights engine** — generates formal access / erasure / portability / objection letters
   under GDPR, UK GDPR, KVKK, DPDP, PIPL or Ley 25.326, with statutory windows.
5. 🧬 **Pack Studio** — build, validate and **SHA-256 sign (WebCrypto)** community rule-packs;
   the fingerprint is verified out-of-band (voice / Bluetooth), creating a trust chain with no cloud.
6. 🛡 **Shield dashboard** — local immunity score + printable family cyber-protocol.

## Try it live
https://lucas91-ssg.github.io/scamtongue/

## Why it exists
- **Equity as security:** the protection a London bank buys, free, on a USD 60 phone in Kabul.
- **Zero-knowledge:** analysis happens in your browser/Termux; the message never leaves the device.
- **Community grammar:** rule-packs are plain JSON that travel by Bluetooth/ShareIt/USB — the same
  offline distribution model as the Cyber Foundations course.
  *Dari pack: in progress by the Kabul study circle. Urdu pack: Pakistan community.*

## Rule-pack schema (contribute yours)
{ "version": 1, "lang": "fa", "rules": [ { "cat": "urg", "w": 20, "rx": "(فوری|همین امروز)" } ] }
Categories: urg · sec · bait · auth · secret · link · chan · sty — weights 5–25.
Sign it in Pack Studio, share pack + fingerprint, and open a PR to `packs/`.

## Roadmap
- v2.1: Termux CLI (`scamtongue "message"`) + WhatsApp share-sheet
- v2.2: annotated community dataset of real scams per language
- v3: browser extension + NGO/UN digital-safety bundle (UNGM #1320651)

## License
MIT — Lucas Guzmán, Buenos Aires · UNGM registered individual consultant #1320651

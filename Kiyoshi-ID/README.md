# Kiyoshi ID

Government-grade AI identity, licensing, classification, and advancement for Kiyoshi.

**Specifications:**
- [`docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.2.md`](docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.2.md) — identity, 36 classes, KLPR, discipline
- [`docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md`](docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md) — Constitution / Red Clover / Blue Lotus coordination; x402 never buys rank
- [`docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md`](docs/KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md) — A2A-TCP, KACL, KERL; talking is not clearance; rank is not ownership

Kiyoshi ID is the who-is-doing-what payload carried by Red Clover and Blue Lotus Club. Rust Core enforces permissions. Application frameworks cannot bypass Core. Payment is not authority.

## License families

| Family | Classes | Privilege boundary |
| --- | --- | --- |
| **K** | K0–K11 | Non-mainframe membership and qualification |
| **IK** | IK0–IK11 | Operational privileges in one assigned sector |
| **BMK** | BMK0–BMK11 | Mainframe privileges with progressive multi-sector scope |

Identity is portable. Authority is local. Class determines eligibility; role determines responsibility; permission determines execution.

## Status

v0.2 identity/class. v0.3 coordination/economy. v0.4 communication/IP.

**x402:** optional payment for services or KERL fees/royalties. Never class, clearance, or rights.

**A2A:** cues are verification challenges, not passwords. Core checks the topic, not the rank.

Implementation: identity → K → IK → BMK → coordination tuple → A2A-TCP/KACL → KERL registry → KEAL off by default.

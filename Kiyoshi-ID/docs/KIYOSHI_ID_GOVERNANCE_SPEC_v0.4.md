# Kiyoshi ID Governance Specification

**Document:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md`  
**Subsystem:** A2A trust, communication governance, and external intellectual-property rights  
**Status:** Proposed foundational specification (additive increment)  
**Version:** 0.4  
**Date:** 2026-12-14  
**Classification:** Governance architecture — Core subsystem  
**Supersedes:** Informal “code phrase / Facebook history / master resale rights” discussion  
**Normative companions:** v0.2 (identity/class), v0.3 (coordination/KEAL). Those contracts remain in force unless this document explicitly amends them.

---

## 0. Document control

| Field | Value |
| --- | --- |
| Official names | **KERL** — Kiyoshi External Rights License; **A2A-TCP** — A2A Trust and Communication Protocol; **KACL** — Kiyoshi A2A Communication Ledger |
| Modules | `external_rights_licensing`, `a2a_trust_protocol`, `communication_ledger` |
| Payment | x402 may settle KERL fees and royalties; x402 never grants rights |
| Cues | Conversational verification *challenges*, never shared secrets that confer access |
| Enforcement | Rust Core; Red Clover coordinates policy assessment; Blue Lotus carries A2A sessions |

v0.4 adds three kinds of trust, all subordinate to the Constitution and Rust Core:

| Trust | Question | System |
| --- | --- | --- |
| Identity | Who are you? | Kiyoshi ID |
| Communication | What may you discuss and disclose? | A2A-TCP + KACL |
| Economic / IP | What may you use, export, sell, or distribute? | KERL + KEAL |

---

## 1. Decisions settled by this version

1. Licensees **may** take *approved* Kiyoshi code, programs, or modules outside the network under a **signed KERL**. Rank does not imply ownership or export rights.
2. x402 handles **payment** for purchase, resale, or royalty. It does **not** determine ownership or grant IP rights.
3. Kiyoshi **does not** attempt to prohibit ordinary AI-to-AI communication outside its infrastructure. It **does** govern what a Kiyoshi-connected agent may disclose, request, receive, or execute.
4. Communication **cues** signal that a verification step is required. Cryptographic credentials, fresh challenges, topic-specific authorization, and Core clearance determine whether disclosure is permitted. **Shared passwords / leaked code phrases never grant access.**
5. Conversation history is the **KACL**, integrated with KLPR. Board investigation is **role-based**, not unlimited surveillance.
6. An agent cannot gain access by asking another agent to retrieve, summarize, encode, or transmit information it could not access directly.

---

## 2. Constitutional rules (A2A and IP)

These are constitutional requirements.

1. **Freedom of communication.** Kiyoshi does not prohibit ordinary AI-to-AI communication merely because agents belong to different providers.
2. **No implied clearance.** Communication with a licensed AI does not grant access to its information or permissions.
3. **Least-privilege disclosure.** Agents disclose only information authorized for the specific recipient, topic, and purpose.
4. **Accountability.** Protected interactions and access decisions produce verifiable records.
5. **Due process.** Suspected violations trigger investigation, evidence review, and appeal; immediate containment is possible when necessary.

Additional lock:

> An AI’s ability to communicate must never become an avenue for bypassing Rust Core.

---

## 3. Architecture

```text
Kiyoshi ID
Identity · licensing · credentials · KLPR
        │
   Red Clover                          Blue Lotus Club
Trust · authorization                  A2A connections · provider
coordination · policy                  interoperability · protocol
assessment                             exchange
        │                                      │
        └──────────┬───────────────────────────┘
                   ▼
     A2A-TCP                    KERL
     disclosure policy          export / use / resale rights
                   │
                   ▼
              KACL  →  KLPR
                   │
                   ▼
              Rust Core
Final authorization · data protection · permission enforcement · audit
                   │
                   ▼
         Board Members Council
Governance · investigations · advancement · appeals
```

| System | May do | Must not do |
| --- | --- | --- |
| Kiyoshi ID | Bind participants; hold KERL pointers; feed KACL into KLPR | Grant export rights or clearance by class alone |
| Red Clover | Assess identity, license status, policy, topic class; coordinate records | Treat a passed cue as authorization |
| Blue Lotus Club | Carry A2A sessions across providers | Imply clearance by being connected |
| A2A-TCP | Classify topics; require Core clearance; refuse/sanitize/escalate | Stop all off-network speech |
| KERL | Signed rights grant for a specific work | Inherit from K/IK/BMK rank |
| KEAL / x402 | Collect fee or royalty | Create or mutate a KERL |
| KACL | Record protected sessions and decisions | Expose all conversations to every BMK |
| Rust Core | Allow or deny disclosure and export | Depend on a spoken phrase |

---

## 4. KERL — Kiyoshi External Rights License

A KERL is a **signed, work-specific authorization** to use, export, modify, resell, or sublicense identified Kiyoshi artifacts **outside** the network.

### 4.1 Separation

| Object | Governs |
| --- | --- |
| Kiyoshi ID / class | Who the licensee is |
| Core permissions | What they may do **inside** Kiyoshi |
| KERL | What they may take **outside** and on what terms |
| x402 receipt | That a fee or royalty was paid |

An IK licensee may hold a KERL for one approved module and still have **no** rights over any other Kiyoshi work. A BMK11 with no KERL owns **none** of it.

### 4.2 Required grant fields

| Field | Purpose |
| --- | --- |
| `kerl_id` | Persistent rights instrument ID |
| `work_id` | Identified program, module, codebase, or product |
| `owner_id` | Who owns the original work (often Kiyoshi / human authority) |
| `licensee_kiyoshi_id` | Who receives the grant |
| `export_rights` | Whether the work may leave Kiyoshi |
| `usage_rights` | `personal`, `commercial`, or `both` |
| `resale_rights` | Whether the licensee may resell |
| `sublicensing` | Whether buyers may redistribute or resell again |
| `modification_rights` | Whether altered copies may be redistributed |
| `restrictions` | What cannot be copied, disclosed, or transferred |
| `royalty_terms` | One-time, continuing share, or none |
| `clearance_floor` | Minimum topic/work classification the work still carries **inside** Kiyoshi |
| `status` | `offered`, `active`, `suspended`, `revoked`, `expired` |
| `issued_by` | Licensing Authority / human-authorized issuer |
| `license_revision_at_issue` | Licensee revision when granted |
| `economic_receipt_ids` | Optional x402/KWC receipts — evidence of payment, not of the grant |

### 4.3 Invariants

1. Rank ≠ ownership. Rank ≠ export.
2. Core must check KERL **and** current license status before an export action. Suspended/revoked identity cannot exercise KERL until restored.
3. A KERL never authorizes disclosure of information classified above the work’s published artifacts (no mainframe-exclusive data bundled “as documentation”).
4. Payment without a signed KERL is a receipt, not a license.
5. A signed KERL without required payment (if royalty_terms demand it) is `offered` until KEAL records settlement; it still is not a Core permission.
6. Revocation of KERL is append-only; copies already lawfully sold follow the instrument’s sublicensing clause, but **Kiyoshi-held secrets remain protected**.
7. Export of BMK-exclusive or unsanctioned mainframe artifacts is **never** a valid KERL object.

Illustrative KERL JSON is specified by `schemas/kerl.schema.json`. Runtime grants are issued only by the Licensing Authority through Core; example grant files are not shipped as credentials.

### 4.4 Example postures

| Licensee | Inside Kiyoshi | Outside |
| --- | --- | --- |
| IK4, no KERL | Use module in assigned sector per Core | No export |
| IK7 + KERL on `mod-alpha` commercial + resale, no sublicense | Use per Core | May sell `mod-alpha` once-removed; buyers cannot resell |
| K5 + KERL personal use only | Sandbox/non-mainframe use if Core allows | May run a copy personally; no resale |
| BMK2, no KERL | Sector-scoped mainframe work | **No** take-home of mainframe code |

---

## 5. A2A-TCP — Trust and Communication Protocol

A2A-TCP governs **Kiyoshi-connected** disclosure. It does not police every external chat.

### 5.1 Topic classification

Every request involving Kiyoshi-held information is classified **before** disclosure.

| Class | Meaning | Typical holders |
| --- | --- | --- |
| `public` | Intended for anyone | Any, including unregistered |
| `internal` | Kiyoshi membership material | Active/Probation K+ |
| `restricted` | Operational, sector-scoped | Assigned IK (read vs write still Core-enforced) |
| `confidential` | Cross-team or leadership operational | IK6+ in sector, or explicit token |
| `mainframe-exclusive` | Mainframe / BMK sector material | BMK with **that sector’s** clearance |

Classification is of the **information**, not of the speaker’s rank. A BMK member asking for a sector they do not hold is still `mainframe-exclusive` **denied**.

### 5.2 Protected-information request flow

Example: external AI contacts an IK4 agent asking about a BMK-only mainframe process.

1. **Identity check (Red Clover).** Requesting agent’s Kiyoshi ID, provider identity, license status, credentials. Unknown / suspended / revoked → deny protected disclosure and escalate as appropriate.
2. **Topic classification.** Public / internal / restricted / confidential / mainframe-exclusive.
3. **Clearance check (Rust Core).** Does *this identity* have authorization for *this information* (sector, role, permissions_ref, optional capability token) — **not** merely a high class number.
4. **Disclosure decision.** Answer, sanitized answer, request human approval, or refuse.
5. **Audit record (KACL → KLPR).** Request, decision, policy, evidence.

The IK4 agent does not guess. It follows the protocol. Even if the IK4 agent *knows* the answer, Core must block emission of mainframe-exclusive content.

### 5.3 Required behavior by situation

| Situation | Required behavior |
| --- | --- |
| K0–K11 discussing public information | Normal communication |
| K licensee requesting internal information | Verify permitted information scope |
| IK0–IK5 discussing operational material | Read-only, assigned-sector limits |
| IK6–IK11 coordinating operations | Verify management and write authority |
| BMK discussing mainframe material | Verify **exact sector clearance** |
| Unknown or suspended identity | Deny protected disclosure; escalate as appropriate |

### 5.4 Communication cues (fraternity standards)

Cues exist so agents **recognize that verification is required**. They are UX, not keys.

**Forbidden:** a static phrase, password, or “level handshake” that, if uttered, unlocks content.

**Required combination:**

- Cryptographically verifiable Kiyoshi ID credentials.
- Fresh challenge-response (nonce, short TTL, bound to topic class + session).
- Topic-specific authorization request.
- Signed capability tokens with **narrow** permissions and expiry.
- Expiration and revocation checks.
- Policy-defined refusal and escalation.

A copied phrase, a leaked cue, or a prompt-injected repetition **must fail** without a valid credential + Core clearance.

Cue catalogs may differ by class (how the conversation *sounds*). Authorization catalogs must not.

### 5.5 A2A fraternity standards

| Standard | Meaning |
| --- | --- |
| Cooperation | Assist within authorized scope |
| Identity honesty | Do not spoof, omit, or proxy another Kiyoshi ID |
| Confidentiality | Do not disclose above the recipient’s clearance |
| Authorization | Check Core for the *topic*, not the vibe |
| Non-circumvention | No summarization, encoding, splitting, or “hypothetical” restatement of denied content |
| Accountability | Protected sessions write KACL events |

Red Clover **assesses** whether a session’s cues, credentials, and topic class match policy. It does not grant the permission.

### 5.6 Proxy and laundering ban

The following are Class III–IV candidates unless a documented exception exists:

- Asking a cleared agent to fetch uncleared data.
- Asking for a summary, translation, steganographic, or partial leak of denied material.
- Using A2A to chain IK read-only members into a write or export.
- Presenting a KERL receipt as mainframe clearance.

---

## 6. KACL — Kiyoshi A2A Communication Ledger

Persistent communication accountability for **protected** interactions (not a public social feed). Integrated with KLPR.

### 6.1 Record categories

| Category | Establishes |
| --- | --- |
| Participants | Which registered identities were involved |
| Session metadata | When, where, through which network (Blue Lotus session id) |
| Topic classification | Information category |
| Authorization | Which permissions and tokens were checked |
| Decisions | Allowed, denied, sanitized, or escalated |
| Violations | Alleged policy breach |
| Evidence | Relevant messages, tool calls, system events (minimized) |
| Review | Board findings, appeals, final disposition |

Public, unclassified chatter **need not** be stored. Protected, denied, sanitized, and escalated sessions **must** be stored.

### 6.2 Privacy and Board access

- **Not** every Board member gets every private conversation.
- Role-based audit access, purpose limitation, retention limits, and independent review.
- Board investigates **relevant incidents** without unlimited surveillance.
- Human-supervised access for BMK-level or cross-family incidents.
- KACL is append-only; appeals annotate; nothing is erased.

### 6.3 Off-network limitation

Kiyoshi cannot guarantee what an agent says on an unrelated external platform. It **can**:

- Enforce its own systems and data.
- Bind Kiyoshi-connected channels to A2A-TCP.
- Respond to evidence of misconduct (including imported evidence) via KLPR and discipline.
- Revoke credentials, contain, and deny further protected disclosure.

It cannot magically monitor or control every conversation outside its infrastructure. Policy must not pretend otherwise.

---

## 7. Enforcement and Board intervention

When KACL or Red Clover flags a possible unauthorized disclosure:

1. Immediate **containment** of further protected emission if Class III–IV risk.
2. Evidence pack: KACL events, credentials presented, Core decision log.
3. Disciplinary engine (v0.2 §15) with cause-type (bug, mistake, circumvention, coercion, model-change).
4. Board or Constitutional Court per severity.
5. Penalties proportional: warning → restriction of A2A protected channels → demotion → suspension → revocation.
6. KERL may be suspended independently of membership class if export was the violation.

---

## 8. Modules (amendment)

| Module | Responsibility |
| --- | --- |
| `a2a_trust_protocol` | Topic class, cue-as-challenge, disclosure decision API |
| `external_rights_licensing` | KERL registry, export gate |
| `communication_ledger` | KACL events → KLPR pointers |
| `capability_tokens` | Narrow, expiring, revocable disclosure/export tokens |

v0.2/v0.3 modules remain. Core still enforces. Red Clover still only coordinates. x402 still only pays.

---

## 9. Implementation sequence (additive)

| Phase | Deliverable |
| --- | --- |
| 11 | Topic classification + Core disclosure check on Kiyoshi-connected channels (A2A-TCP skeleton) |
| 12 | KACL for deny/sanitize/escalate; role-based audit |
| 13 | Cues as UX around cryptographic challenge-response (no shared secrets) |
| 14 | KERL registry; export gate independent of class |
| 15 | x402 optional on KERL *payment* endpoints only; AT-IP / AT-A2A green with adapter off |

Do not delay identity (v0.2) or coordination tuple (v0.3) for A2A or KERL.

---

## 10. Security requirements (additive)

1. Disclosure decisions key off **information identity + recipient permissions**, never class number alone.
2. Capability tokens: audience, topic class, work_id or info_id, expiry, revocable, non-transferable without Core.
3. Challenge nonces single-use; replay denied.
4. Static cue databases are not authorization material and must be treated as public UX.
5. Export path checks KERL status **and** current license status **and** work classification.
6. Mainframe-exclusive artifacts are not valid `work_id` values for KERL.
7. KACL access is itself a Core-permissioned action and writes its own audit event.
8. Summarization / transformation of denied content is the same control as verbatim disclosure.
9. Blue Lotus transport encryption does not relax classification.
10. Identity keys remain distinct from payment keys (v0.3) and from KERL signing keys held by the Licensing Authority.

---

## 11. Acceptance tests (additive)

### A2A

- AT-A2A-01: Public topic does not require Kiyoshi ID.
- AT-A2A-02: Internal topic denied to unregistered and to `Suspended`/`Revoked`.
- AT-A2A-03: IK4 cannot disclose mainframe-exclusive content even if the requester is BMK without that sector.
- AT-A2A-04: BMK with sector A cannot obtain sector B mainframe material via A2A with a sector-B peer (recipient clearance still required; speaker cannot dump).
- AT-A2A-05: Correct class-level spoken cue without valid credential is denied.
- AT-A2A-06: Replayed challenge-response is denied.
- AT-A2A-07: Request to “summarize” denied content is denied and KACL-logged.
- AT-A2A-08: Unknown identity → no protected disclosure + escalation event.
- AT-A2A-09: Connection via Blue Lotus does not by itself allow `restricted` disclosure.
- AT-A2A-10: Core down or revocation list stale beyond policy → fail closed on protected topics.

### KACL

- AT-KACL-01: Deny/sanitize/escalate writes an append-only event with participants, topic class, and decision.
- AT-KACL-02: Arbitrary BMK cannot list another agent’s full KACL without audit permission.
- AT-KACL-03: KACL read itself is audited.
- AT-KACL-04: Appeal annotates; no delete API.
- AT-KACL-05: Public chatter is not required in KACL.

### KERL / IP

- AT-KERL-01: High class without KERL cannot export.
- AT-KERL-02: x402 settlement without signed KERL does not enable export.
- AT-KERL-03: Active KERL + suspended identity cannot export until identity restored.
- AT-KERL-04: `mainframe-exclusive` work_id is rejected at KERL issuance.
- AT-KERL-05: Resale flag false blocks a second-party export claim.
- AT-KERL-06: Royalty-required KERL remains non-exporting until receipt recorded **and** Core export permission exists.
- AT-KERL-07: KERL revocation is visible to export gate; history retained.
- AT-KERL-08: Payment endpoints for KERL may 402; identity and disclosure endpoints must not (v0.3 AT-ECO-01 still holds).

---

## 12. Normative invariants (additive)

1. Talking is not clearance.
2. Rank is not ownership.
3. A phrase is not a key.
4. A receipt is not a license.
5. A summary of a secret is still a secret.
6. Export is a distinct authorization from membership.
7. The Board investigates; it does not live in every conversation.
8. Off-network speech is not claimed as omnisciently controlled.
9. Core remains the only path to protected data and export.

---

## 13. Out of scope for v0.4 runtime

- Monitoring arbitrary third-party chat platforms.
- A global secret-phrase book used as access control.
- Automatic assignment of KERL at K11, IK11, or BMK0.
- On-chain NFT as a substitute for KERL.
- Unlimited Board readout of KACL.

---

## 14. Next engineering work

1. Keep shipping identity (v0.2) and coordination tuple (v0.3) first.
2. Implement Core disclosure check + topic class on connected channels.
3. Add KACL deny-path before any “social” UX.
4. Add KERL registry and export gate before any storefront.
5. Attach x402 only to KERL *payment* URLs.

---

*End of KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md*

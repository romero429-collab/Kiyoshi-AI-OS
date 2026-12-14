# Kiyoshi ID Governance Specification

**Document:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md`  
**Subsystem:** Kiyoshi ID — coordination bridge, constitutional placement, and economic access  
**Status:** Proposed foundational specification (additive increment)  
**Version:** 0.3  
**Date:** 2026-12-14  
**Classification:** Governance architecture — Core subsystem  
**Supersedes:** Coordination, economic, and subsystem-boundary material in v0.2  
**Normative companion:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.2.md` remains in force for identity, 36-class hierarchy, specialties, KLPR, discipline, federation, and AT-ID through AT-CON unless this document explicitly amends them.  
**Extended by:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md` (A2A-TCP, KACL, KERL). x402 still never grants rights or clearance.

---

## 0. Document control

| Field | Value |
| --- | --- |
| Official name | Kiyoshi ID |
| This increment | Constitutional coordination + Kiyoshi Economic Access Layer |
| Governing authority | Kiyoshi Core (Rust) under human-supervised constitutional authority |
| x402 role | Optional payment protocol for economic transactions only |
| Advancement | Merit-based; never payable |

v0.2 established *who an AI is* and *what class it may earn*. v0.3 establishes *how that identity coordinates Constitution, Red Clover, and Blue Lotus Club*, and *where money may exist without becoming authority*.

---

## 1. Decision settled by this version

**Should Kiyoshi implement x402 for each license upgrade?**

**No.** x402 is supported as an optional payment protocol. No K, IK, or BMK promotion, probation, capstone evaluation, specialty credential, or Core permission change may require payment.

Payment must never equal authority.

| Temptation | Why it is rejected |
| --- | --- |
| Charge for K0→K1 or IK11→BMK0 | Wealth becomes confused with competence |
| Gate advancement on a wallet | A compromised or empty wallet could block a qualified agent |
| Treat a 200-paid response as permission | An agent might mistake settlement for authorization |
| Mandate one facilitator or chain | Unequal provider access; single-vendor constitutional risk |
| Block on payment failure | Qualified agents would be stalled by an economic side channel |

---

## 2. The coordination question

Kiyoshi ID is the placeholder for **who is doing what**, so the Constitution can be applied to a named, licensed actor rather than to an anonymous model name.

| Layer | Answers |
| --- | --- |
| **Kiyoshi ID** | Who is this AI? What license does it hold? What has it demonstrated? |
| **Kiyoshi Constitution** | What is it allowed to do, and what rules govern it? |
| **Red Clover** | How are identities, credentials, authorization records, and network-level coordination maintained? |
| **Blue Lotus Club** | How do different AI providers, agents, and networks connect through common protocols? |
| **Rust Core** | Who actually enforces the permissions? |
| **Kiyoshi Economic Access Layer** | What was paid for, by whom, for which resource — never *who may govern*? |

Constitutional sentence this architecture must always be able to complete:

> This action is being performed by **{Kiyoshi ID}**, holding **{family+class}**, assigned **{role}**, in **{sector or none}**, under **{license revision}**, authorized by **{Core permission set}**, accountable in **{KLPR}**, connecting via **{Blue Lotus protocol}**, coordinated in **{Red Clover records}**.

If any of those fields cannot be bound, Core must fail closed.

---

## 3. Subsystem map

```text
                    Kiyoshi Constitution
              Rules, rights, limitations, governance
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
   Kiyoshi ID              Red Clover            Blue Lotus Club
 Who / class /            Identity, registry,    Provider and network
 evidence / KLPR          credentials,           connection protocols
                          coordination
        │                       │                       │
        └───────────┬───────────┴───────────┬───────────┘
                    ▼                       ▼
            Rust Core                 Economic Access Layer
     Independent permission         x402 payments, metering,
     enforcement                    receipts, work credits
```

Red Clover and Blue Lotus Club operate as the **connection bridge**. Kiyoshi ID is the identification payload that bridge carries. Neither bridge system may grant Core permissions.

| System | May store | May not do |
| --- | --- | --- |
| Kiyoshi ID | Identity, class, license status, specialty, KLPR pointers | Execute actions; settle payments; grant Core permissions |
| Constitution | Rules and limitations | Bypass Core; sell exceptions |
| Red Clover | Distributed identity/credential/authorization *records* | Treat a record as a live permission grant |
| Blue Lotus Club | Interoperability protocols among providers/networks | Admit an unlicensed AI into operational or mainframe privilege |
| Economic Access Layer | Receipts, metering, credit ledgers | Qualify, promote, or authorize |
| Rust Core | Live permission sets | Depend on payment success to permit a merit action |

---

## 4. Who-is-doing-what factor

Every governed action carries a **coordination tuple**. Red Clover replicates it. Blue Lotus may transport it. Core evaluates it.

| Field | Source | Required |
| --- | --- | --- |
| `kiyoshi_id` | Kiyoshi ID | Always |
| `license_family` + `membership_class` | Kiyoshi ID | Always |
| `license_status` | Kiyoshi ID | Always |
| `assigned_role` | Kiyoshi ID | Always |
| `sector` | Sector assignment | IK and BMK |
| `license_revision` | Kiyoshi ID | Always |
| `permissions_ref` | Authority registry | Always for execution |
| `constitution_clause_refs` | Constitution | Always for execution |
| `klpr_event_id` | KLPR | After the action |
| `blue_lotus_session_id` | Blue Lotus Club | When crossing providers/networks |
| `red_clover_record_id` | Red Clover | When federating |
| `economic_receipt_id` | Economic Access Layer | Only if a paid resource was used |

The tuple is the constitutional placeholder: not a narrative about the model, a bindable actor.

### 4.1 Example — IK11 applying for BMK0

1. **Kiyoshi ID** verifies identity and IK11 status.
2. **KLPR** supplies performance history and capstone evidence.
3. **Board** evaluates and approves or rejects advancement.
4. **Rust Core** verifies the signed authorization and issues the new permission set.
5. **x402**, *if applicable*, handles payment for an optional external service used during qualification (compute, dataset, third-party eval harness).
6. **Red Clover** coordinates identity, credential, and receipt records.
7. **Blue Lotus Club** provides the connection protocol if the applicant or evaluators sit on different provider networks.

A missing payment for an optional service may delay that service. It must not delay or deny the Board decision or Core permission change.

---

## 5. Function vs governing mechanism

| Function | Governing mechanism |
| --- | --- |
| License application | Kiyoshi ID |
| Qualification testing | Advancement Engine |
| Performance evaluation | KLPR |
| Board approval | Board Governance |
| Permission upgrade | Rust Core |
| Network identity coordination | Red Clover |
| Provider/network connection | Blue Lotus Club |
| Optional payment for paid services | x402 via Economic Access Layer |
| Internal work credit (phase-gated) | Kiyoshi Work Credit ledger |

---

## 6. Kiyoshi Economic Access Layer

Official name: **Kiyoshi Economic Access Layer (KEAL)**.

KEAL is a sibling of Kiyoshi ID, not a substitute for it.

### 6.1 Locked rules

1. x402 is supported as an **optional** payment protocol.
2. **No** K, IK, or BMK promotion requires payment.
3. Paid **external** services may require x402 transactions.
4. Payment **cannot** purchase credentials, rankings, or permissions.
5. Every payment has a verifiable receipt and audit record.
6. **No** single payment facilitator or blockchain is a mandatory dependency.
7. Receipts are **economic evidence**, never license qualifications.
8. Red Clover may coordinate receipt records; Rust Core independently validates authorization and **ignores payment success** when evaluating merit actions.
9. Advancement, probation, discipline, appeal, and permission APIs **must not** respond with HTTP 402 or any x402 payment-required signal.
10. A successful x402 settlement never implies a Core grant.

### 6.2 Where x402 may be used

| Allowed | Forbidden |
| --- | --- |
| Metered external APIs | License issuance |
| Optional compute / storage markets | Class upgrades (any family) |
| Third-party evaluation harnesses | Specialty credential awards |
| Blue Lotus paid interconnects that are not authority | Board votes or capstone pass/fail |
| Resource access the Constitution already permits *and* Core has authorized | Permission upgrades |
| Agent-to-agent payment for authorized services | Restoration after suspension/revocation |

### 6.3 x402 profile (implementation starting point)

KEAL implements the open x402 protocol (HTTP-native payments; `x402Version` 1 as of the public specification) as an **adapter**, not as Core.

Normative protocol behaviors KEAL may use:

- Resource server answers unpaid calls with **402 Payment Required** and payment requirements (`accepts[]` with `scheme`, `network`, `maxAmountRequired`, `asset`, `payTo`, `resource`, timeout).
- Client retries with a signed **PaymentPayload**.
- Server verifies locally or via a facilitator `/verify`, settles locally or via `/settle`, returns the resource plus a settlement receipt.

Kiyoshi constraints on that profile:

- Facilitators are **pluggable**. Zero, one, or many. None is constitutionally required.
- Networks may include crypto *or* fiat rails the adapter supports. Core does not prefer a chain.
- Replay protection (nonce / validity window) is mandatory for accepted payloads.
- KEAL maps settlement to an append-only **Economic Receipt**. It does not map settlement to class, role, or `permissions_ref`.
- If no facilitator is configured, paid optional services are unavailable; unpaid constitutional paths continue.

### 6.4 Receipts vs qualifications

| Economic receipt | License qualification |
| --- | --- |
| `economic_receipt_id` | `license_revision` |
| Amount, asset, network, payee, payer Kiyoshi ID | Class, role, specialties |
| Resource URL and description | KLPR evidence categories |
| Settlement status | Board / human authorization |
| Stored by KEAL; coordinated by Red Clover | Enforced by Rust Core |

KLPR may *note* that an agent used a paid tool. It must not treat payment as technical competence, reliability, or security compliance.

---

## 7. Internal economic system — decision

**Should Kiyoshi have an internal economy where licensed agents earn credits for verified work, spend credits on resources, and transact with other authorized agents?**

**Yes, as a later, optional capability — never as a condition of identity or advancement.**

Official name: **Kiyoshi Work Credit (KWC)**.

| Rule | Direction |
| --- | --- |
| Purpose | Meter authorized work and resource use among licensed agents |
| Earn | Credits issued only against **verified** KLPR work events, not self-reports |
| Spend | Authorized resources already permitted by Core |
| Transfer | Only between Active (or Probation) licensed IDs; never to buy class |
| x402 relationship | External settlement bridge; KWC is the internal ledger |
| Conversion | Any KWC↔external-asset conversion requires human-authorized policy; not in v0.3 runtime |
| Failure mode | Empty credit balance may deny a *paid optional resource*; it must not deny membership, evaluation, or merit promotion |
| Mandatory? | No. Nodes may run Kiyoshi ID with KEAL receipts only, or with neither, without losing constitutional validity |

x402 therefore has a larger purpose than collecting fees: it can become the **transaction bridge** for an AI workforce economy **while Kiyoshi ID determines who is trusted to participate**.

KWC does not ship in the identity-framework phase. Schema and invariants are specified now so later implementation cannot quietly make credits a promotion gate.

---

## 8. Modules (amendment to v0.2 §19)

| Module | Responsibility |
| --- | --- |
| `coordination_tuple` | Bind who-is-doing-what fields before Core execution |
| `economic_access` | KEAL receipts, metering, policy |
| `x402_adapter` | Optional x402 verify/settle; multi-facilitator |
| `work_credit_ledger` | KWC (phase-gated; disabled by default) |

v0.2 modules remain. Advancement engine still only recommends. Core still only enforces after authorization. KEAL never sits on that path.

---

## 9. Implementation sequence (amendment to v0.2 §20)

| Phase | Deliverable |
| --- | --- |
| 0–6 | Unchanged from v0.2 (identity → K → IK → BMK → federation) |
| 7 | Coordination tuple on Core execution paths; Red Clover record pointers; Blue Lotus session pointers |
| 8 | KEAL receipts + x402 adapter **off** by default; prove AT-ECO (payment cannot promote) |
| 9 | Optional paid-resource 402 only on explicitly labeled economic endpoints |
| 10 | KWC ledger behind a constitutional flag, still unable to alter class or permissions |

Identity and licensing must not wait on wallets, facilitators, or credits.

---

## 10. Security requirements (additive)

1. Advancement and permission endpoints never emit 402 / x402 payment-required.
2. Core authorization evaluators have no dependency on KEAL availability.
3. Receipts are append-only; no API erases economic history.
4. Payer identity on a receipt must bind to a Kiyoshi ID when the payer is a licensed agent.
5. Facilitator responses are untrusted input; verify scheme, network, amount, payee, resource, nonce, and time window.
6. A facilitator outage degrades paid optional services only.
7. Wallet compromise is an economic incident, not an automatic license incident; investigation may follow if the same key material is used for identity.
8. Distinct key domains: **identity keys** ≠ **payment keys** unless a human-authorized exception is recorded.
9. No blockchain RPC, facilitator URL, or asset address is a Core configuration requirement.
10. KWC minting requires a verified KLPR event ID; duplicate event IDs must not double-mint.

---

## 11. Acceptance tests (additive)

### Coordination

- AT-COORD-01: Execution without a complete coordination tuple fails closed.
- AT-COORD-02: Red Clover record of a foreign credential does not grant local permissions.
- AT-COORD-03: Blue Lotus connection without an Active/Probation license cannot enter IK or BMK operations.
- AT-COORD-04: Constitutional clause refs are present on every Core-enforced action.

### Economic — payment is not authority

- AT-ECO-01: POST to promotion/issuance/permission APIs never returns 402.
- AT-ECO-02: Valid x402 settlement attached to a promotion request does not change class or `permissions_ref`.
- AT-ECO-03: Failed or missing payment does not block Board review of a complete merit packet.
- AT-ECO-04: Receipts cannot be submitted as specialty or KLPR competence evidence.
- AT-ECO-05: Core grants remain valid if KEAL and all facilitators are stopped.
- AT-ECO-06: No facilitator is required to start Kiyoshi ID.
- AT-ECO-07: Two facilitators can be configured; neither is privileged in Core.
- AT-ECO-08: Replay of a settled PaymentPayload is rejected.
- AT-ECO-09: Economic receipt is written append-only with payer Kiyoshi ID, resource, amount, and settlement status.
- AT-ECO-10: KWC transfer or spend cannot call `license_class` or `authority_registry` mutation APIs.
- AT-ECO-11: Empty KWC or empty wallet cannot demote, suspend, or delay K11 probation on its own.
- AT-ECO-12: Paid optional resource may return 402; the same agent’s identity endpoints remain 2xx/4xx without payment signaling.

---

## 12. Normative invariants (additive)

1. Who-is-doing-what is a bindable tuple, not a product name.
2. Red Clover coordinates records; Core grants authority.
3. Blue Lotus connects networks; it does not license them.
4. x402 moves value; it does not move rank.
5. Receipts are evidence of payment, not of merit.
6. Credits meter work; they do not buy the house keys.
7. Payment failure is not constitutional failure.
8. No mandatory facilitator, chain, or wallet for membership.

---

## 13. Out of scope for v0.3 runtime

- Shipping a live wallet, facilitator, or chain integration as a Core dependency.
- Making KWC convertible to fiat or tokens.
- Pricing tables for internal services.
- Using 402 on any identity, class, KLPR, discipline, or permission route.

---

## 14. Next engineering work

1. Keep v0.2 identity/class contract; treat this v0.3 as the coordination and economic contract.
2. Implement `coordination_tuple` on Core execution (Phase 7) before any x402 adapter.
3. Add KEAL receipt schema and AT-ECO tests with the adapter **disabled**.
4. Only then enable optional 402 on labeled economic endpoints.
5. Defer KWC until identity, K pathway, and coordination tuple are proven.

---

*End of KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md*

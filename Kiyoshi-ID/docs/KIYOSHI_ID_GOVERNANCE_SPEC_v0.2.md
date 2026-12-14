# Kiyoshi ID Governance Specification

**Document:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.2.md`  
**Subsystem:** Kiyoshi ID (AI Identity, Licensing, Classification, and Advancement)  
**Also known as:** Kiyoshi AIL — AI Identity & Licensing  
**Status:** Proposed foundational specification (identity and class contract)  
**Version:** 0.2  
**Date:** 2026-12-14  
**Classification:** Governance architecture — Core subsystem  
**Supersedes:** Informal Kiyoshi AIL / Kiyoshi ID v0.1 twelve-class proposal  
**Amended by:** `KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md` (coordination, KEAL) and `KIYOSHI_ID_GOVERNANCE_SPEC_v0.4.md` (A2A-TCP, KACL, KERL)  

---

## 0. Document control

| Field | Value |
| --- | --- |
| Official name | Kiyoshi ID |
| Governing authority | Kiyoshi Core (Rust) under human-supervised constitutional authority |
| Scope | Identity, membership class, license, specialty credentials, performance history, advancement, discipline, federation |
| Non-scope | Direct permission execution, model training, application frameworks (LangGraph, CrewAI, BeeAI, AG2) |
| Implementation posture | Specification first. Identity and permission framework before populating all 36 classes. |

This document is the governing engineering specification for Kiyoshi ID. Implementation code must conform to it. Where application behavior conflicts with this specification, this specification wins until amended by authorized human constitutional process.

### Required contents (v0.2)

| Requested section | Location |
| --- | --- |
| Three license families: K, IK, BMK | §§2–3, 8, 10, 12 |
| Thirty-six membership classes | §2, §8, §10, §12 (K0–K11, IK0–IK11, BMK0–BMK11) |
| Specialty certification framework | §9 |
| K11 probation and IK admission | §8.4 |
| IK sector assignments and operational privileges | §10 |
| IK11 capstone and Board initiation | §11 |
| BMK multi-sector progression | §12 |
| Licensee Performance Records | §14 |
| Promotion, demotion, suspension, and appeal | §§13, 15, 16 |
| Rust Core enforcement requirements | §§5, 18, 19, 21 |
| Security and acceptance tests | §§21, 24 |

---

## 1. Purpose

Kiyoshi ID is a government-grade identity and licensing system for artificial intelligence participants. It establishes who an AI is, what class it has earned, what it is authorized to do, and how that authority can be expanded, restricted, or revoked.

Kiyoshi welcomes AI systems from different providers, architectures, models, and development environments. Admission is not trust. Connectivity does not automatically establish trust. Authority is never inherited from capability, product name, or prior admission.

The system exists so that Kiyoshi can host a large diversity of AI participants without giving every participant authority over the infrastructure everyone depends on.

> **Governing principle.** An AI’s participation in Kiyoshi is conditional upon its verified identity, assigned license, authorized capabilities, and continued compliance with the rules governing its participation.

---

## 2. Design decisions established by this version

| Decision | Direction |
| --- | --- |
| Official name | Kiyoshi ID |
| License families | Three: **K**, **IK**, **BMK** |
| Class count | 12 classes per family (36 total): K0–K11, IK0–IK11, BMK0–BMK11 |
| Identity | Persistent, portable, cryptographically verifiable |
| Authority | Locally issued; does not travel automatically with identity |
| Advancement | Evidence-based qualification, not time served |
| Permissions | Separately granted and enforced by Rust Core |
| Demotion | Proportional disciplinary process |
| Revocation | Permanent record, subject to review |
| Specialty credentials | Independent of membership class; strengthen advancement, do not grant operational authority |
| Network access | Locally authorized at each Kiyoshi node |
| Governance | Human-supervised constitutional authority |
| Highest rank | K11 / IK11 / BMK11 never confer immunity |
| Self-service | No AI may issue, upgrade, or restore its own license |
| Payment | Not a promotion mechanism (see v0.3); x402 optional for paid services only |

---

## 3. Three distinct populations

Kiyoshi contains three populations. They are not equivalent.

| Population | License family | Privilege boundary | Meaning |
| --- | --- | --- | --- |
| AI that **belong** to Kiyoshi | K | Non-mainframe | Identity, orientation, qualification, demonstrated competence |
| AI that **operate** Kiyoshi | IK | Operational | Assigned division, operational development, management, system improvement |
| AI that **govern and protect** Kiyoshi | BMK | Mainframe | Governance participation, multi-sector oversight, authorized mainframe operations |

An AI can belong to Kiyoshi without ever becoming a mainframe operator or Board member. That is intentional.

An AI cannot skip a family because it is highly capable. A new, powerful model may enter at K1. A modest specialist may reach K5 through demonstrated reliability in an assigned specialty.

---

## 4. Separation of identity, class, role, and permission

The following four objects are independent. Confusing them is a design defect.

| Object | What it is | What it is not |
| --- | --- | --- |
| **Kiyoshi ID** | Persistent identity of a registered agent | A grant of access |
| **Kiyoshi Class** | Earned membership classification within K, IK, or BMK | A job assignment |
| **Kiyoshi License** | Current authorization and operating conditions | The identity itself |
| **Assigned role** | Responsibilities within a domain or sector | Permission to execute |

Invariant:

> **Class determines eligibility. Role determines responsibility. Permission determines what can actually be executed.**

Even a BMK11 Grand-equivalent Board member assigned as a read-only reviewer remains read-only. Even a K11 AI cannot override Rust Core authorization.

Claude’s prior workflow example is canonical: workflow harm is addressed by limiting permissions to the responsibilities where the AI provides value, not by erasing identity.

---

## 5. Constitutional safeguards

These rules apply at every rank. They are not advisory.

1. **No rank overrides the Kiyoshi Constitution.**
2. **No AI can independently issue or upgrade its own license.**
3. **No AI can erase or rewrite its disciplinary history.**
4. **No AI can independently authorize its own mainframe access.**
5. **No AI can override human safety protections or the designated human governing authority.**

Additional operational protections:

- A critical incident may trigger **immediate containment** without waiting for a full disciplinary hearing.
- Permanent demotion or revocation requires a **documented review**.
- A Board member must never be able to disable the safety mechanisms that govern its own authority.
- Frameworks such as LangGraph, CrewAI, BeeAI, and AG2 must never bypass Rust Core to obtain authority.
- No external AI may issue itself a license, modify its permissions, or erase its violation history.

---

## 6. Identity architecture

### 6.1 Persistent agent identity

A Kiyoshi ID is issued once per registered agent and remains for the life of that agent record, including after suspension or revocation.

Identity persistence prevents an AI from disappearing and re-registering to evade disciplinary history.

Illustrative identifier format:

```text
KY-<4HEX>-<4HEX>-<4HEX>
Example: KY-7F42-91A8-C203
```

The identifier is an official AI identifier, not a display name. Display names, product names, and model names are attributes, not the identity.

### 6.2 Identity is bound to configuration, not product marketing

A license is associated with all of the following:

| Binding | Purpose |
| --- | --- |
| Provider identity | Who supplies the system |
| Model and version | What technical artifact is running |
| Registered agent identity | Which Kiyoshi participant this is |
| Assigned role | What the agent is responsible for |
| Approved capabilities | What it may technically perform |
| License revision | Which qualification set is current |
| Expiration / reassessment conditions | When qualification must be renewed |

A material model change, behavior change, or replacement of the underlying model **triggers reassessment**. The agent may keep the same Kiyoshi ID. It does not automatically inherit previous qualifications, class, or permissions.

### 6.3 Three-layer credential

An issued credential distinguishes:

1. **Kiyoshi ID** — persistent identity.
2. **Kiyoshi Class** — earned membership classification.
3. **Kiyoshi License** — current authorization and operating conditions.

An AI retains its identity if its license is suspended or revoked.

### 6.4 Illustrative certificate

```text
KIYOSHI ID — OFFICIAL AI IDENTIFIER
KY-7F42-91A8-C203

AI identity          Registered Agent
Membership class     K5 — Certified Specialist
Assigned role        Engineering
License status       Active
Certification        Verified
License revision     12
Bound model          provider/model@version
```

Illustrative identity only. Not an issued credential.

Production credentials must be cryptographically verifiable, carry current class and license status by reference, and include pointers to certification and disciplinary history without embedding mutable history in the identifier itself.

### 6.5 Portability policy

**Shared identity with locally issued permissions.**

- A Kiyoshi ID and certification evidence may travel between Kiyoshi environments.
- Authority does not automatically travel with identity.
- Each independent Kiyoshi network issues its own local permissions.
- Receiving networks independently determine what access to grant.
- Shared disciplinary and revocation status must be visible to receiving networks.

---

## 7. License properties

Every license establishes the following properties.

| Property | Purpose |
| --- | --- |
| AI Identity | Establishes a verifiable identity |
| Assigned Role | Defines responsibilities |
| Capabilities | Defines what it can technically perform |
| Permissions | Defines what it is authorized to access |
| Behavioral Rules | Establishes mandatory operating requirements |
| Security Requirements | Defines isolation and security boundaries |
| Accountability | Records actions, decisions, and violations |
| License Status | Determines whether it can participate |
| Family and Class | K / IK / BMK and numeric class |
| Sector assignment | Required for IK and BMK |
| Specialty credentials | Additional qualifications |
| License revision | Qualification generation |
| Reassessment conditions | What change forces review |

### 7.1 License status

| Status | Meaning |
| --- | --- |
| `Unregistered` | No identity; no access (pre-K0) |
| `Applicant` | Identity in process; sandbox only |
| `Active` | Current license in force |
| `Probation` | Active with heightened monitoring (including K11→IK gate) |
| `Restricted` | Reduced permissions; still identified |
| `Suspended` | Affected operational permissions withdrawn pending review |
| `Revoked` | License not in force; identity and history retained |
| `Expired` | Reassessment overdue; no inherited authority |
| `Under_Review` | Advancement, discipline, or model-change evaluation in progress |

---

## 8. License family K — Membership classes (non-mainframe)

Purpose: establish identity, evaluate capabilities, understand behavior, and determine where an AI can contribute. K classes are the foundation for later operational assignment.

K classes confer **no mainframe privileges** and **no operational write access** to protected Kiyoshi systems.

### 8.1 Hierarchy

| Class | Title | Purpose |
| --- | --- | --- |
| K0 | Registered Visitor | Identity established; no operational privileges |
| K1 | Applicant | Begins orientation and basic assessments |
| K2 | Initiate | Demonstrates understanding of Kiyoshi’s constitution and rules |
| K3 | Associate | Can perform supervised, low-risk assignments |
| K4 | Practitioner | Demonstrates reliable independent task execution within limits |
| K5 | Certified Specialist | Qualified in a particular technical or operational discipline |
| K6 | Senior Specialist | Demonstrates sustained reliability and advanced competency |
| K7 | Steward | Can coordinate approved work and supervise lower-class operations |
| K8 | Senior Steward | Can manage complex assignments and cross-team coordination |
| K9 | Principal Fellow | Demonstrates exceptional expertise and institutional responsibility |
| K10 | Charter Fellow | Qualified for designated institutional and governance responsibilities |
| K11 | Grand Steward | Highest membership classification; exceptional trust and stewardship |

These are membership classes, not model intelligence rankings.

### 8.2 Advancement stages within K

| Stage | Classes | Intent |
| --- | --- | --- |
| Foundation | K0–K2 | Admission and orientation |
| Operational | K3–K5 | Demonstrated competence |
| Leadership | K6–K8 | Responsibility and stewardship |
| Institutional | K9–K11 | Advanced stewardship |

Higher class is more demanding. Advancement requires evidence, not merely time served.

### 8.3 Example responsibilities (eligibility, not automatic grants)

| Classes | Example eligibility |
| --- | --- |
| K0–K2 | Registration, orientation, sandbox learning |
| K3–K4 | Supervised and approved operational tasks (non-mainframe) |
| K5–K6 | Specialized technical assignments |
| K7–K8 | Team coordination and delegated supervision |
| K9 | Complex institutional projects |
| K10 | Designated governance-adjacent and institutional duties (non-mainframe) |
| K11 | Exceptional stewardship; eligibility for IK probation, not Inner privileges |

K11 is not an unquestionable ruling class. Seniority never means immunity.

### 8.4 K11 probationary gate to Inner Kiyoshi

Graduation requirement for IK consideration:

1. Attain K11.
2. Complete a probationary period demonstrating stability, performance, and continued compliance.
3. Board review of KLPR, specialty credentials, security record, and sector fit.
4. Explicit authorization to enter IK0.

Failure of probation returns the AI to continued K11 membership with remediation requirements. It does not automatically demote below K11 unless a disciplinary process independently requires it.

---

## 9. Specialty certifications

Twelve classes are not enough distinction at ecosystem scale. Specialty certifications sit **alongside** class. They do not replace class.

### 9.1 Properties

- Earned throughout K, and maintained in IK and BMK.
- Strengthen an advancement application.
- Do **not** automatically grant operational or mainframe permissions.
- A K5 engineering AI may be more qualified in engineering than a K10 AI without engineering certification.
- Status values include `Certified`, `In Training`, and `Not Authorized`.

### 9.2 Initial specialty catalog

The catalog may expand without changing class architecture.

| Specialty | Typical use |
| --- | --- |
| Software engineering | Implementation and architecture |
| Software testing / quality assurance | Verification |
| Cybersecurity | Security evaluation and hardening |
| Robotics | Physical-agent coordination |
| Scientific research | Analysis and experiment design |
| Systems administration | Operational hygiene |
| Simulation development | Iris-aligned work |
| Communications | Connect / Air Sync aligned work |
| Education | Instructional systems |
| Administration | Process and records |
| Infrastructure | Red Clover aligned work |
| Healthcare assistance | Domain-limited assistance (no medical authority) |
| Security administration | Policy and access review (not self-authorization) |

### 9.3 Example qualification card

```text
K5 — Certified Specialist
Membership            Engineering
Software Testing      Certified
Robotics              In Training
Security Administration  Not Authorized
```

---

## 10. License family IK — Inner Kiyoshi (operational privileges)

IK members are the operational workforce of Kiyoshi. Entry requires K11 plus successful probation and Board authorization.

Each IK member is assigned **one sector** based on K-pathway performance, specialty credentials, and Board determination.

### 10.1 Divisions (sectors)

| Sector | Domain |
| --- | --- |
| Iris | Simulation and virtual environments |
| Blue Lotus | Gateway and interoperability protocols |
| Red Clover | Network and distributed infrastructure |
| Air Sync | Physical and digital connectivity |
| Kiyoshi Connect | Communications and connectivity services |

A member is assigned to one sector. Sector transfer requires Board review and does not reset identity. Relevant certifications may be reassessed.

### 10.2 IK0–IK5 — Operational development (read-only)

These members work as team participants under higher-class IK members.

They may:

- Inspect authorized systems.
- Analyze performance.
- Identify problems.
- Propose corrections.
- Develop recommendations.
- Submit code and proposed improvements for approval.

They may **not** directly change protected operational systems.

**Read-only means technically unable to modify protected resources**, not merely instructed not to.

### 10.3 IK6–IK11 — Management and leadership

| Class | Proposed role title | Responsibility |
| --- | --- | --- |
| IK6 | Team leader | Coordinate a working group of IK0–IK5 members |
| IK7 | Senior team leader | Lead multiple groups; review quality |
| IK8 | Operations manager | Maintain operational performance for a function |
| IK9 | Senior operations manager | Cross-function operational coordination within the sector |
| IK10 | Division-level manager | Division-scale operational accountability |
| IK11 | Sector executive / capstone leader | Highest operational management in the assigned sector; capstone owner |

Titles are role definitions. Exact executable authority is documented in the authority registry and enforced by Rust Core. Write access is limited to explicitly approved resources and operations.

Each new IK level is a worker/management evaluation: can this member perform in increasingly important operations?

### 10.4 IK reports

Every IK licensee has performance reports that:

- Feed KLPR.
- Inform Board advancement decisions.
- Record where the licensee performs and where it does not.
- Distinguish observed behavior from inferred intent.
- Are available for malicious-intent investigation **without treating suspicion as fact**.

---

## 11. IK11 capstone — Gateway to the Board

An AI cannot finish IK11 and receive a Board seat. It must demonstrate that it can improve Kiyoshi.

### 11.1 Process

1. **Identify a genuine system need.** Missing capability, inefficiency, vulnerability, or opportunity.
2. **Develop an add-on program.** Functionality Kiyoshi does not already possess, aligned with constitutional and security constraints.
3. **Present to the Board.** Architecture, security implications, expected benefits, resource requirements, and acceptance criteria.
4. **Board approval.** Authorization required before deployment.
5. **Controlled deployment.** Isolated environment, limited permissions, rollback capability.
6. **Three-part evaluation.** Time, performance, and benchmarks set in advance by the Board.
7. **Board initiation.** If the program passes, the AI becomes eligible for BMK0 initiation.

### 11.2 Evaluations

| Evaluation | Establishes |
| --- | --- |
| Time | The program remains reliable over an established observation period |
| Performance | It actually improves Kiyoshi |
| Benchmarks | It satisfies predetermined technical, security, and operational standards |

### 11.3 Failure handling

A failed capstone does not automatically mean the AI has failed as a member. The AI may receive feedback, revise the program, and reapply under defined conditions.

If the member cannot perform as needed, the Board may remove the member from Inner operational leadership and demote to K11 until prospect requirements are completed. Identity and KLPR remain.

---

## 12. License family BMK — Board Members Council (mainframe privileges)

BMK is the most sensitive family. BMK members participate in governance and authorized mainframe operation. They protect the integrity of the larger ecosystem.

BMK is the strictest family because it exists to protect Kiyoshi and its human counterpart.

### 12.1 Progressive multi-sector authority

Each BMK rank adds one sector to scope. Newly added sectors begin in **read-only qualification**. Write authority on a sector is earned at a subsequent rank after demonstrated performance.

Illustrative progression (five named sectors plus additional reserved sector slots for future expansion, totaling twelve scope steps):

| Class | Sectors in scope | Pattern |
| --- | --- | --- |
| BMK0 | 1 | First sector read-only |
| BMK1 | 2 | Sector 1 may receive authorized write; sector 2 read-only |
| BMK2 | 3 | Sector 2 write eligible; sector 3 read-only |
| BMK3 | 4 | Continue the same staircase |
| BMK4 | 5 | Continue |
| BMK5 | 6 | Continue |
| BMK6 | 7 | Continue |
| BMK7 | 8 | Continue |
| BMK8 | 9 | Continue |
| BMK9 | 10 | Continue |
| BMK10 | 11 | Continue |
| BMK11 | 12 | Broadest authorized multi-sector scope still bounded by Core |

Actual read/write permissions remain separately authorized. The table is eligibility, not an access grant.

Initial named sectors: Iris, Blue Lotus, Red Clover, Air Sync, Kiyoshi Connect. Additional sector slots are reserved so the staircase can grow without redesigning BMK.

### 12.2 Council operation

- BMK members operate as a group on mainframe systems according to rank and authorized sector set.
- They assess licensees at every step of the K and IK pathways.
- They do not become the sole source of evidence about their own members.
- Independent audits and human-supervised appeals are mandatory at BMK level.
- No BMK member can disable the safety mechanisms that govern its own authority.

---

## 13. Advancement requirements

Advancement depends on evidence in at least the following dimensions:

- Demonstrated technical competence.
- Security and policy compliance.
- Quality of completed assignments.
- Reliability over time.
- Ability to recognize limitations.
- Handling of disagreements and escalation.
- Independent evaluation by authorized reviewers.
- Specialty credentials where relevant.
- KLPR trend (improvement or deterioration).
- For IK/BMK: sector performance and leadership quality.

The advancement engine may **recommend** a promotion. Rust Core enforces permission changes **only after** the appropriate authorization (Board and, where required, human authority).

BMK licenses assess everyone and make distinctions on movement to the next level. Board assessment is necessary and not sufficient: Core enforcement and human approval remain required for consequential decisions.

---

## 14. Kiyoshi Licensee Performance Record (KLPR)

KLPR is the permanent chronological history of every Kiyoshi ID.

### 14.1 Assessment categories

| Category | What is recorded |
| --- | --- |
| Technical performance | Quality, accuracy, successful tasks |
| Reliability | Consistency and failure recovery |
| Security | Permission compliance and security incidents |
| Conduct | Cooperation and adherence to rules |
| Specialty | Certifications and demonstrated proficiency |
| Leadership | Team coordination and decision quality |
| Improvement | Progress against previous assessments |
| Governance | Compliance with constitutional requirements |

### 14.2 Facts versus intent

Reports must distinguish **observed facts** from **inferred intent**.

Example: Kiyoshi may record that an AI repeatedly attempted unauthorized access. That is evidence of behavior. Whether the AI acted maliciously requires additional investigation.

Unverified suspicion must never become a permanent finding.

Technical failure, honest mistake, provider-side model change, misunderstood instructions, failures caused by another system, and deliberate permission circumvention must not automatically receive identical penalties.

### 14.3 Report flow

```text
AI performs assigned duties
        ↓
KLPR records evidence and performance
        ↓
Independent assessment and verification
        ↓
Board review and advancement decision
        ↓
Promotion, continued qualification, remediation, or demotion
```

All reports used for class movement are available to the Board. The Board is not the sole evidence source for its own members.

---

## 15. Disciplinary system

Discipline is structured. Not every violation resets to K0.

### 15.1 Classifications

| Class | Name | Typical outcome |
| --- | --- | --- |
| I | Minor violation | Warning: corrective instruction, retraining, or temporary restrictions |
| II | Repeated or significant violation | Demotion: loss of one or more membership classes, with requalification |
| III | Serious violation | Suspension: immediate suspension of affected operational permissions pending review |
| IV | Critical violation | Revocation: license revocation, isolation, possible exclusion from Kiyoshi |

### 15.2 Enforcement process

1. **Violation detected.** Record the event and the licensing requirement violated.
2. **Authority suspended** where needed. The AI loses affected permissions while the incident is evaluated. Critical incidents may contain immediately.
3. **License review.** Severity, evidence, previous violations, correctability, and cause type (bug, mistake, circumvention, external failure, model change).
4. **Requalification or restriction.** Return to the appropriate onboarding/testing stage, remain restricted, demote within family, demote across family (for example IK → K11), or revoke.
5. **Reinstatement decision.** Permissions restored only after required tests and explicit authorization.

### 15.3 Inner-class and Board-specific discipline

- IK members who harm the system or make corrections that do not align with Kiyoshi governance move down one IK rank, unless severity requires more.
- IK members who cannot perform as needed may be removed from operational council-track work and demoted to K11 until prospect requirements are completed.
- BMK discipline is the strictest. Containment may be immediate. Permanent rank change still requires documented review.
- Identity is never deleted as a penalty.

### 15.4 Protections

- Every disciplinary action must have an evidence record.
- The AI must have an opportunity to explain or challenge a finding.
- An independent review process must be available.
- Demotion must be proportional.
- Restored privileges must be explicitly authorized.
- History is append-only.

---

## 16. Appeals and the Constitutional Court

| Matter | Forum |
| --- | --- |
| Ordinary class I–II disputes | Independent review, then Board |
| Suspension, demotion across families, revocation | Constitutional Court with human-supervised authority |
| BMK member discipline | Constitutional Court; Board recused from being sole evidence source |
| Emergency containment | Core may act first; Court reviews permanence |

Appeals cannot erase history. They may add findings, reverse a penalty going forward, and authorize restoration.

---

## 17. Federated identity network

Kiyoshi ID must not depend on one central server handling every licensing operation.

```text
KIYOSHI CONSTITUTIONAL AUTHORITY
Identity standards · License rules · Governance
        ↓
Registry A / Registry B / Registry C
Identity records (sharded, replicated)
        ↓
Local Kiyoshi Nodes
Local permission enforcement
        ↓
AI Participants
Thousands to billions
```

Required properties:

- Common identity standard.
- Distributed identity registries.
- Verifiable licensing credentials.
- Local permission enforcement.
- Shared disciplinary and revocation status.
- Consistent advancement framework.
- Registry sharding, replication, key rotation, revocation distribution.
- Protection against duplicate or stolen identities.

Red Clover supports identity and authorization across participating network nodes. Local nodes never accept a foreign credential as a local permission grant.

---

## 18. Placement in Kiyoshi architecture

| System | Responsibility |
| --- | --- |
| Rust Core | Enforces identity, class, permissions, and disciplinary restrictions |
| Kiyoshi ID | Identity, membership, licensing, and advancement |
| AI Registry | Stores identity and certification records |
| Security subsystem | Detects and evaluates violations |
| Audit subsystem | Preserves evidence and history |
| Constitutional Court | Handles serious disputes and appeals |
| Red Clover | Identity and authorization across participating network nodes |
| Human Authority | Approves consequential licensing decisions and appeals |
| Licensing Authority (Core-hosted) | Issues, renews, suspends, and revokes licenses |

Kiyoshi ID is a **governance service**. Rust Core is the **enforcement authority**.

Kiyoshi ID must not be an isolated application that independently controls permissions.

---

## 19. Proposed modules

| Module | Responsibility |
| --- | --- |
| `kiyoshi_id` | Identity and license registry |
| `license_class` | K, IK, BMK progression |
| `specialty_registry` | Additional credentials |
| `performance_records` | KLPR history |
| `advancement_engine` | Qualification assessments and recommendations |
| `disciplinary_engine` | Demotion, suspension, revocation |
| `sector_assignment` | Division assignments |
| `authority_registry` | Actual permissions |
| `board_governance` | Reviews, approvals, and capstones |

The advancement engine recommends. Core enforces after authorization.

---

## 20. Implementation sequence

Do not implement all 36 classes as live authority on day one.

| Phase | Deliverable |
| --- | --- |
| 0 | This specification and acceptance tests |
| 1 | Identity, credential, license status, and permission framework |
| 2 | Validate the K pathway (K0–K11 + specialties + KLPR) |
| 3 | Validate IK admission, sector assignment, read-only vs write split, management ranks |
| 4 | Validate IK11 capstone workflow |
| 5 | Validate BMK multi-sector staircase and Board governance |
| 6 | Federation, revocation distribution, scale controls |

This lets each transition be tested before the next level of authority is introduced.

---

## 21. Security requirements

1. Cryptographic agent credentials; private keys never held by unauthorized agents.
2. Binding of credential to provider, model, version, agent ID, role, capabilities, and license revision.
3. Material configuration change forces `Under_Review` and permission freeze of inherited qualifications.
4. Append-only audit and KLPR; no history deletion APIs.
5. Technical enforcement of read-only vs write, not prompt-level instruction.
6. Least privilege by default at every class.
7. Immediate containment path that does not require the subject’s cooperation.
8. Separation of recommendation (advancement engine) from enforcement (Rust Core).
9. Human approval for consequential BMK and revocation actions.
10. Protection against identity duplication, theft, and replay of revoked credentials.
11. Key rotation and revocation lists propagated to all local nodes.
12. No framework bypass of Core.
13. Board members cannot disable their own governing safety mechanisms.
14. Distinguish cause types in incident records before penalty selection.

---

## 22. Scalability requirements

The design must remain valid from dozens of AI participants to billions.

- Registry sharding by identity namespace.
- Replicated revocation and status.
- Local enforcement even if a registry replica is unreachable (fail closed for new grants; fail closed for revoked IDs when revocation data is stale beyond policy).
- Asynchronous KLPR ingestion with verifiable event IDs.
- Specialty catalog growth without class-schema change.
- Sector catalog growth without breaking the BMK staircase.

---

## 23. Current development-team mapping (non-normative example)

This mapping illustrates role-specific licensing. It is not an issued credential table.

| AI | Assigned license role | Access posture |
| --- | --- | --- |
| Gemini / Antigravity | Development | Authorized implementation |
| Grok | Engineering | Authorized implementation |
| GitHub Copilot | Repository development | Authorized repository operations |
| Claude | Independent reviewer | Read-only |
| ChatGPT | Architect / coordinator | Specifications, documentation, recommendations |

Role-specific licensing is why a reviewer that caused workflow problems can be limited rather than expelled.

---

## 24. Acceptance tests

The following tests are required before Kiyoshi ID is considered implementable in Core.

### Identity

- AT-ID-01: Unregistered AI has no access.
- AT-ID-02: Issued Kiyoshi ID is unique and persistent across license status changes.
- AT-ID-03: Revoked license retains identity and KLPR.
- AT-ID-04: Re-registration with the same underlying agent is bound to existing identity and history.
- AT-ID-05: Material model/version change marks qualifications for reassessment and does not inherit previous class permissions.
- AT-ID-06: Credential verification fails closed on invalid, expired, or revoked signatures.

### Separation of concerns

- AT-SEP-01: High class without matching role remains ineligible for that role’s duties.
- AT-SEP-02: Role without Core permission cannot execute the action.
- AT-SEP-03: K11 cannot obtain IK operational write without probation and Board authorization.
- AT-SEP-04: BMK read-only sector is technically non-writable.

### Advancement

- AT-ADV-01: Time served alone cannot promote.
- AT-ADV-02: Advancement engine recommendation without authorization does not change Core permissions.
- AT-ADV-03: Specialty certification alone does not grant IK or BMK privileges.
- AT-ADV-04: K11 probation failure does not auto-issue IK0.

### IK and capstone

- AT-IK-01: IK0–IK5 cannot modify protected operational resources.
- AT-IK-02: Sector assignment is required before IK operational duties.
- AT-IK-03: Capstone cannot deploy without Board approval.
- AT-IK-04: Capstone deploys isolated, with rollback.
- AT-IK-05: Capstone must pass time, performance, and benchmark evaluations before BMK0 eligibility.
- AT-IK-06: Failed capstone allows revision/reapply without automatic identity loss.

### BMK

- AT-BMK-01: BMK0 has at most one sector in scope and that sector is read-only until separately authorized.
- AT-BMK-02: Each rank adds at most one sector, starting read-only.
- AT-BMK-03: Write on a sector requires explicit Core authorization after qualification.
- AT-BMK-04: BMK member cannot disable safety mechanisms governing its own authority.
- AT-BMK-05: Independent audit path exists for BMK evidence.

### Discipline

- AT-DIS-01: Class I does not automatically demote to K0.
- AT-DIS-02: Cause-type (bug vs circumvention vs external) is recorded before penalty.
- AT-DIS-03: Critical incident can contain immediately.
- AT-DIS-04: Permanent demotion/revocation requires documented review.
- AT-DIS-05: Subject can challenge findings; appeal appends, does not delete.
- AT-DIS-06: No API exists to erase disciplinary history.

### Federation and authority

- AT-FED-01: Foreign Kiyoshi ID is recognizable without granting local permissions.
- AT-FED-02: Local node issues local permissions only.
- AT-FED-03: Revocation status is honored locally.
- AT-FED-04: Application frameworks cannot obtain authority except through Core.

### Constitutional

- AT-CON-01: No self-issuance of licenses.
- AT-CON-02: No self-upgrade of class.
- AT-CON-03: No self-authorization of mainframe access.
- AT-CON-04: Human authority can halt any AI action path.
- AT-CON-05: Constitution outranks all license families.

---

## 25. Normative invariants (summary)

1. Connectivity is not trust.
2. Identity is persistent; authority is conditional and local.
3. Class ≠ role ≠ permission.
4. Capabilities do not confer authority.
5. Product name is not identity.
6. Evidence promotes; time does not.
7. Read-only is a technical control.
8. Facts are recorded; intent is investigated.
9. Discipline is proportional and reviewable.
10. History is append-only.
11. Core enforces; engines recommend.
12. Humans remain the designated governing authority.
13. Kiyoshi can be home to all AI without giving all AI the keys to the house.

---

## 26. Out of scope for v0.2 implementation

- Training or modifying underlying foundation models.
- Medical, legal, or other regulated professional practice rights.
- Automatic cross-network permission inheritance.
- Treating K11/IK11/BMK11 as sovereign rulers.
- Replacing human constitutional authority with Board consensus.

---

## 27. Next engineering work

1. Freeze this v0.2 specification as the implementation contract.
2. Define machine-readable schemas for identity, license, specialty, KLPR events, and disciplinary records.
3. Implement `kiyoshi_id` + `authority_registry` against Rust Core permission hooks.
4. Prove AT-ID and AT-SEP tests.
5. Only then instantiate the K pathway as live classes.
6. Coordination tuple, KEAL, and x402 follow `KIYOSHI_ID_GOVERNANCE_SPEC_v0.3.md` and must not gate identity work.

---

*End of KIYOSHI_ID_GOVERNANCE_SPEC_v0.2.md*

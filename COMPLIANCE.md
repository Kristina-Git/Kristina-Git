# Regulatory design notes — CIMA (Cayman Islands)

**This document explains which technical controls this system implements and which general
regulatory themes they're designed to support. It is not legal advice, and this codebase is
not, by itself, "compliant with CIMA regulation" — no software is, in isolation. Whether a
specific deployment of this system meets your firm's actual obligations depends on your
licence type, your policies and procedures, your outsourcing/vendor arrangements, and a
compliance/legal review by qualified counsel in the Cayman Islands. Treat everything below as
an engineering starting point, not a compliance sign-off.**

CIMA supervises securities investment business primarily under the **Securities Investment
Business Act (SIBA)** and imposes AML/CFT obligations under the **Anti-Money Laundering
Regulations (AMLRs)**, alongside sector-specific rules (e.g. the Mutual Funds Act for fund
administrators). A firm's actual retention periods, reporting duties, and control requirements
depend on which of these regimes apply to it and on CIMA's rules, statements of guidance, and
any conditions attached to its specific licence — none of which this system can determine for
you.

**Before this system touches real client orders: confirm your SIBA licensing position.**
Taking client trade instructions and passing them on for execution (including relaying them to
a custodian) is the kind of activity SIBA's "dealing" and "arranging" categories are built
around — CIMA's default position is that in-scope activity requires either a full Securities
Investment Business Licence or qualification as an exempt "Registered Person" under SIBA
Schedule 4. See [CIMA's own guidance](https://www.cima.ky/securities-licensing-authorisation-requirements)
and get this confirmed by a Cayman law firm with regulatory practice before going live — this is
a licensing question, not a software question, and this codebase has no way to answer it for
you.

## What this system implements, and why

### 1. Immutable, tamper-evident audit trail

Every state-changing action (order created, accepted, routed to compliance, approved,
rejected, executed, cancelled, flagged; login success/failure) writes one row to a hash-chained
`AuditLog` table, inside the same database transaction as the change itself. Rows are never
updated or deleted by the application. `GET /audit/verify` independently recomputes the chain
and reports whether any historical entry has been altered.

**Why:** regulated firms are generally expected to keep accurate, complete, and reliable
business records, and to be able to demonstrate that those records haven't been tampered with.
A conventional audit log that can be edited by anyone with database access doesn't support
that; a hash chain gives you a verifiable, evidence-grade trail instead.

### 2. Segregation of duties / four-eyes control

- A dealer cannot accept an order they personally entered on a client's behalf.
- A back office user cannot approve an order entered by themselves.
- Client-submitted orders always require a *different* person (a dealer) to accept them, and
  execution and compliance approval are separate actions with separate role requirements.

**Why:** maker-checker controls are a standard expectation for firms conducting investment
business, reducing the risk of a single individual originating, approving, and executing a
transaction unchecked — relevant to both operational risk and AML controls.

### 3. Mandatory compliance review above a threshold

Orders at or above `COMPLIANCE_APPROVAL_THRESHOLD` (configurable; default notional $100,000),
and all `MARKET` orders (whose notional is unknown until fill), are routed to
`PENDING_COMPLIANCE_APPROVAL` and cannot be executed until a back office user signs off.

**Why:** supports a firm's own risk-based transaction monitoring and best-execution oversight
obligations. The specific threshold and criteria are a policy decision for your firm/counsel,
not a regulatory number baked into this codebase — treat the default as a placeholder to
replace with your own risk appetite and AML procedures.

### 4. Role-based access control

Three roles (`CLIENT`, `DEALER`, `BACK_OFFICE`) gate every API endpoint. Clients can only see
and cancel their own orders. Only Back Office can view the system-wide audit trail, flag
orders for review, or export records. `BACK_OFFICE` currently combines what were previously
separate Compliance Officer and Admin roles into one function that checks and administers.

**Interim note:** `BACK_OFFICE` currently also performs the threshold-based order approval
step (§3), as a stand-in. The firm's intent, pending a final decision, is to introduce a
separate Manager-level role that holds final trade-approval authority, with Back Office moving
to a review/flag-only function once that role exists — see the open discussion on the
accept/approve workflow and dollar threshold in the working notes for this project.

**Why:** access to client records and transaction data should be restricted to those who need
it, and the compliance function should have independent visibility into all order activity
regardless of which dealer originated it.

### 5. Record retention, no hard deletes

Every order is stamped with `retentionUntil` = creation date + `RETENTION_YEARS` (default 7
years) at creation. No application code path hard-deletes an order, order event, or audit log
row; cancellation is a status transition, not a deletion.

**Why:** CIMA-regulated entities are generally required to retain business records for a
minimum period under SIBA and/or the AMLRs. **Confirm the correct retention period for your
specific licence and record type with your compliance officer/counsel** — this system uses 7
years as a conservative default, not a verified statutory figure for every scenario, and
different record types (e.g. transaction records vs. CDD/KYC records) can carry different
minimums.

### 6. Custodian reconciliation reference

When a dealer marks an order `EXECUTED`, they can record the executing custodian's name and
trade confirmation reference alongside the price/quantity actually filled.

**Why:** execution itself happens outside this system, on the custodian's own platform. Capturing
the custodian's reference at the point of execution creates a durable link between "what our
records say happened" and "what the custodian's own confirmation says happened" — useful for
reconciliation and for demonstrating accurate record-keeping if the two are ever compared.

### 7. Multi-factor authentication (TOTP)

Any user can enroll a standard TOTP authenticator app (Google Authenticator, Authy, 1Password,
etc.) via Security settings. Once enabled, login becomes two steps: password, then a 6-digit
code. Disabling MFA requires re-entering the account password (step-up re-authentication).
Enrollment, enable, disable, and every MFA login attempt (success or failure) are all written to
the audit trail.

**Why:** password-only authentication for dealer/back office accounts — the accounts that
can accept, approve, and execute real trade orders — is a single point of failure. This is
implemented as an available control, not yet a mandatory one: nothing currently blocks a
DEALER/BACK_OFFICE account from operating without it. **Firm policy should decide
whether to make it mandatory for those roles**, and enforcement would need to be added at the
login layer (reject login for a privileged role with MFA not yet enabled, rather than just
offering it) once that policy is set.

### 8. Client identification fields

`User.clientCode` and `User.jurisdiction` provide a place to reference a client's due-diligence
identity and jurisdiction of residence/incorporation against your firm's KYC/CDD system.

**Why:** this is a reference hook, **not** a KYC/CDD engine. A real deployment needs to
integrate with (or build) proper customer due diligence, sanctions screening, and ongoing
monitoring — none of which this system attempts to provide.

### 9. Client account provisioning without transmitting passwords

Dealer/compliance/admin users create client accounts (individually or in bulk) with no
password set. The client instead gets a single-use, time-limited (7-day) invite link to set
their own password; the account can't be logged into until they do. No password, temporary or
otherwise, is ever generated on a client's behalf and sent to them.

**Why:** emailing (or otherwise transmitting) a password — even a "temporary, change it on
first login" one — means the password existed in plaintext somewhere outside the user's control
(an email, a chat message) before the account owner ever set it themselves. An invite link that
lets them set their own password from the start avoids that exposure window entirely; this is
standard practice for account provisioning generally, not a Cayman-specific requirement, but it
supports the same underlying goal as the access-control point in §4 — that only the intended
person ever has usable credentials for their account.

Bulk import is restricted to compliance/admin (not dealers) since it's a less individually
reviewed action than creating one account at a time; every invite created (individually or via
bulk import), and every invite redemption, is audit-logged (`CLIENT_INVITED`,
`CLIENT_INVITE_ACCEPTED`).

### 10. External audit fee confirmation

An external auditor sampling transactions (e.g. as part of an annual audit) can be sent, in
substance, "please confirm the fee charged on this trade was correct." This system implements
that as a digital, client-authenticated confirmation rather than an email exchange: a
compliance officer records the agreed fee percentage on a specific executed order and marks it
pending; the order's own client (and only that client, authenticated) sees it on their
dashboard and confirms or disputes it (a dispute requires a note explaining why); their
response, exactly as given, is written into the hash-chained audit trail alongside everything
else.

**Why:** an emailed reply is comparatively weak audit evidence — it can be altered, forwarded,
or spoofed, and there's no independent way to prove when it was sent or that it came from the
actual client. A confirmation recorded here is tied to an authenticated login, timestamped, and
covered by the same tamper-evidence (`GET /audit/verify`) as every other record in the system —
stronger evidence to provide an auditor than an email thread, and it can be pulled in bulk via
`GET /orders/export.csv` (includes `agreedFeePercent`, `feeConfirmationStatus`, and the response
timestamp as columns) rather than compiled by hand from a mailbox.

This is a confirmation *mechanism*, not a substitute for actually agreeing fees correctly with
clients in the first place, and it doesn't validate that the percentage a compliance officer
enters is itself correct — that's still a human judgment call before requesting confirmation.

### 11. Hosting location and data residency

This system (as deployed per `DEPLOYMENT.md`) runs on Railway's infrastructure, which is
typically US-based, not physically located in the Cayman Islands.

**Why that's acceptable, per CIMA's own published guidance:** CIMA does not require regulated
entities' records to be physically stored within the Cayman Islands. Records (including
electronic/cloud-held ones, which CIMA's guidance treats the same as paper records) may be kept
elsewhere, provided:

- The regulated entity remains responsible for record-keeping and accessibility even when a
  third party (here, Railway/its underlying cloud infrastructure) stores the data.
- CIMA can obtain the records within **1–3 business days** of a request. This system supports
  that directly — the audit trail (`GET /audit`, with CSV export) and order/trade exports
  (`GET /orders/export.csv`) can produce a complete, verifiable record set on demand.
- Records aren't held somewhere whose own confidentiality/data-protection laws would restrict
  or delay CIMA's access to them.

**Separately — not a CIMA record-keeping matter, but still applicable:** the Cayman Islands
**Data Protection Act** governs personal data generally (in spirit similar to GDPR) and
requires notifying the Data Protection Ombudsman **within 5 days** of a data breach. This
system does not currently implement any automated breach-detection or notification tooling —
that's a firm process/policy matter (who gets alerted, who makes the notification, what counts
as a reportable breach), not something software can satisfy on its own.

**What to confirm directly with counsel, not from this document:** whether your specific
licence type carries different or additional location/access conditions than the general
guidance above, and whether your firm has (or needs) a documented breach-notification
procedure referencing this system.

## What this system does *not* do

- It does not perform KYC/CDD, sanctions/PEP screening, or ongoing AML transaction monitoring
  beyond the manual "flag for review" action.
- It does not implement CIMA regulatory reporting/filings (e.g. periodic returns).
- It does not implement best-execution price benchmarking — the compliance-approval threshold
  is a manual control, not an automated best-execution check.
- It stores JWTs client-side in `localStorage` for demo simplicity; a production deployment
  handling real client data should review session/token handling, transport security (TLS
  termination, HSTS), secrets management, and infrastructure hardening as part of a proper
  security review, separately from this document.
- Passwords use `bcryptjs`. MFA is implemented (see §7) but **opt-in, not enforced** — deciding
  to make it mandatory for privileged roles, and building that enforcement, is still open.
- It does not detect or notify anyone of data breaches automatically — the Cayman Data
  Protection Act's 5-day Ombudsman notification requirement (see §11) is a firm process this
  system doesn't attempt to automate.

## Before relying on this in production

1. Have Cayman Islands counsel confirm which CIMA regime(s) apply to your licence and what
   your actual record-keeping, reporting, and AML obligations are — including whether your
   licence has location/access conditions beyond the general guidance summarized in §11.
2. Replace the default retention period, compliance threshold, and role model with your firm's
   actual policies and procedures.
3. Integrate real KYC/CDD and sanctions screening.
4. Run this through your own security review (the repo includes a `security-review` workflow
   you can run against the codebase) before handling real client data or real orders.
5. Confirm backups are enabled on your hosting provider's database (e.g. Railway's managed
   Postgres), and have a documented data-breach notification procedure in place.

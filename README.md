# Identity Protection — Mental Model (SC-300 Exam-First)

## What Identity Protection Actually Is

Microsoft Entra Identity Protection is **not an access control system** and **not a policy engine**.

Identity Protection is a **risk detection and classification system**.

Its sole job is to:
- detect suspicious behavior,
- calculate risk,
- assign a risk state to identities and sign-ins,
- expose that risk so other systems can respond.

Identity Protection **never enforces access by itself**.

---

## SimplifyDeep: The Core Question Identity Protection Answers

Identity Protection answers exactly one question:

“Based on observed signals, how risky is this identity or sign-in right now?”

It does **not** answer:
- “Should access be allowed?”  
- “Should MFA be required?”  
- “Should the account be blocked?”

Those decisions are made **elsewhere**.

---

## The Separation of Responsibilities (Critical Exam Concept)

Identity Protection and Conditional Access are **separate systems**.

- Identity Protection:
  - detects risk,
  - assigns risk levels,
  - exposes risk state.

- Conditional Access:
  - consumes risk signals,
  - enforces actions (block, MFA, password reset).

This separation is the most important mental boundary on SC-300.

---

## The Four Core Objects in Identity Protection

Despite the crowded UI, Identity Protection only has **four real objects**:

1. **User risk**
2. **Sign-in risk**
3. **Workload identity risk**
4. **Risk detections**

Everything else in the UI is:
- a shortcut,
- a report,
- or a Conditional Access entry point.

---

## Risk vs Policy (Why the Dashboard Feels Confusing)

Items like:
- “User Risk Policy”
- “Sign-in Risk Policy”
- “MFA Registration Policy”

are **not standalone policy engines**.

They are:
- **Conditional Access policies**
- that reference **risk conditions** calculated by Identity Protection.

Identity Protection produces **signals**.  
Conditional Access applies **rules**.

The Dashboard mixes these together for convenience, not architecture.

---

## Risk States vs Risk Detections (Very Common Exam Trap)

### Risk Detection
- A single suspicious event
- Examples:
  - password spray attempt,
  - leaked credentials,
  - unfamiliar sign-in location.

### Risk State
- The **aggregated assessment**
- Can be:
  - low,
  - medium,
  - high.

Exam rule:
- Policies respond to **risk state**, not individual detections.

---

## Identity Protection Is Continuous, Not One-Time

Risk is:
- dynamic,
- recalculated as new signals arrive,
- cleared only by remediation (password reset, admin action).

This is why:
- risk can persist across sessions,
- risk can trigger later enforcement,
- Identity Protection integrates tightly with Continuous Access Evaluation.

---

## Where Identity Protection Stops

Identity Protection does **not**:
- assign roles,
- remove group membership,
- approve access requests,
- review access periodically.

Those functions belong to:
- Entitlement Management,
- Access Reviews,
- Privileged Identity Management.

Identity Protection only provides **context**, not governance.

---

## Exam Translation Rules (High Value)

When reading SC-300 questions:

- If the question mentions **risk detection**, think Identity Protection.
- If it mentions **blocking or enforcing**, think Conditional Access.
- If it mentions **reviewing access**, think Access Reviews.
- If it mentions **admin roles**, think PIM.

Never confuse:
- “detecting risk” with “responding to risk”.

---

## Exam Lock-In Statement

Microsoft Entra Identity Protection detects and classifies identity-related risk by analyzing sign-ins and behavior, assigns risk states to users, sign-ins, and workload identities, and exposes those risk signals to Conditional Access for enforcement, but does not enforce access by itself.

# Identity Protection — User Risk vs Sign-In Risk (SC-300 Exam-First)

## Why This Distinction Matters

User risk and sign-in risk are **separate first-class objects** in Identity Protection.

SC-300 frequently tests this distinction because:
- both involve suspicious activity,
- both integrate with Conditional Access,
- but they represent **different scopes and lifecycles**.

Confusing them leads to incorrect enforcement decisions.

---

## SimplifyDeep: The One-Line Difference

- **User risk** answers: “Is this user account compromised overall?”
- **Sign-in risk** answers: “Is this specific sign-in attempt suspicious?”

That is the core difference.

---

## User Risk (Persistent Identity State)

### What User Risk Represents

User risk is a **persistent assessment of the user account**, not tied to a single login.

It reflects the likelihood that:
- the user’s credentials are compromised,
- the account has been abused,
- the identity is unsafe even outside a specific sign-in event.

User risk persists **across sessions** until remediated.

---

### Signals That Contribute to User Risk

Examples include:
- leaked credentials,
- password spray success,
- confirmed malicious activity,
- administrator-confirmed compromise.

Multiple detections may contribute to a single user risk state.

---

### Remediation Expectations (Exam-Relevant)

User risk remediation typically involves:
- **secure password change**,
- administrator remediation,
- user remediation through Conditional Access.

User risk is **not cleared automatically** by successful sign-in.

---

## Sign-In Risk (Event-Specific State)

### What Sign-In Risk Represents

Sign-in risk evaluates **a single authentication attempt**.

It answers:
- “Does this login look suspicious right now?”

Sign-in risk does **not imply long-term compromise**.

---

### Signals That Contribute to Sign-In Risk

Examples include:
- unfamiliar location ,
- atypical travel,
- anonymous IP address,
- suspicious IP reputation.

A risky sign-in can occur even if the user is otherwise trusted.

---

### Remediation Expectations (Exam-Relevant)

Sign-in risk responses typically involve:
- requiring MFA,
- blocking the sign-in,
- step-up authentication.

Sign-in risk decisions are made **in real time**.

---

## Lifecycle Comparison (High-Value Exam Insight)

| Attribute | User Risk | Sign-In Risk |
|--------|-----------|--------------|
| Scope | User account | Single sign-in |
| Persistence | Persistent | Ephemeral |
| Remediation | Password reset | MFA / block |
| Object type | Identity state | Event state |
| Clears automatically | No | Yes |

---

## Conditional Access Integration (Critical)

Identity Protection does **not enforce anything**.

Conditional Access consumes:
- user risk levels,
- sign-in risk levels,

and applies controls such as:
- require MFA,
- require secure password change,
- block access.

Exam rule:
- **User risk policies** and **sign-in risk policies** are Conditional Access policies using different risk conditions.

---

## Exam Translation Rules (Very High Value)

When reading a question:

- If the question mentions:
  - leaked credentials,
  - password compromise,
  - persistent danger,
  → think **User Risk**.

- If the question mentions:
  - unusual location,
  - suspicious login,
  - one-time anomaly,
  → think **Sign-In Risk**.

---

## Common Exam Traps

- Treating sign-in risk as persistent → incorrect.
- Treating user risk as event-based → incorrect.
- Using password reset for sign-in risk → incorrect.
- Using MFA for user compromise remediation → usually incorrect.

---

## Exam Lock-In Statement

User risk represents a persistent assessment of whether an identity is compromised, while sign-in risk evaluates the risk of a specific authentication attempt; both are calculated by Identity Protection and enforced through Conditional Access, but they differ in scope, lifecycle, and remediation.

RISK-BASED CONDITIONAL ACCESS (IDENTITY PROTECTION → ENFORCEMENT LAYER)

Purpose (Plain Language)

Risk-based Conditional Access is the mechanism that turns Identity Protection signals into enforcement.
Identity Protection detects risk. Conditional Access decides what to do about it.

If Identity Protection answers:
“Is something suspicious happening?”

Risk-based Conditional Access answers:
“What action should we take when that happens?”

This separation is critical for SC-300.


Mental Model (SimplifyDeep)

Think in three layers.

Layer 1 — Detection  
Identity Protection evaluates sign-ins, users, and workload identities and assigns risk levels.

Layer 2 — Policy  
Conditional Access policies reference those risk levels.

Layer 3 — Enforcement  
Conditional Access applies controls such as MFA, blocking access, or step-up authentication.

Identity Protection never enforces anything by itself.  
Conditional Access never detects risk by itself.


What “Risk-Based” Means on the Exam

A Conditional Access policy is considered “risk-based” only when it uses one of these conditions:

- User risk  
- Sign-in risk  
- Workload identity risk

If a policy does not reference risk, it is not risk-based, even if it requires MFA.


Two Distinct Risk-Based Policy Types (Exam Critical)

SC-300 tests these separately and expects you to distinguish them.

User Risk Policy

User risk evaluates the overall risk state of a user account over time.
It is based on aggregated detections such as leaked credentials or confirmed compromise.

User risk policies are designed for account-level remediation, not single sign-in events.

Typical responses include requiring a password change, blocking access, or requiring MFA.

Key exam signal: user risk focuses on long-term identity trust.


Sign-In Risk Policy

Sign-in risk evaluates the risk of a specific authentication attempt.
It is based on real-time indicators such as impossible travel, anonymous IPs, or password spray.

Sign-in risk policies are designed for immediate access decisions.

Typical responses include requiring MFA, blocking the sign-in, or triggering step-up authentication.

Key exam signal: sign-in risk focuses on the current authentication event.


Where These Are Configured (UI Reality Check)

Despite confusing navigation, both user risk and sign-in risk policies are implemented as Conditional Access policies.

There is no separate “sign-in risk engine” and no separate “user risk engine.”
They are simply Conditional Access policies that include a risk condition.

This is why selecting “Risk-based Conditional Access” redirects to the Conditional Access blade.


Step-Up Authentication (Clarified for the Exam)

Step-up authentication is not a separate configuration setting.
It is the outcome when Conditional Access requires stronger authentication due to increased risk.

Examples include:
- A user normally signs in without MFA but is prompted for MFA due to risk
- A session is interrupted by Continuous Access Evaluation
- Reauthentication is required mid-session

On the exam:
“Require MFA” is a control.
“Step-up authentication” is the resulting experience.

Both may appear in correct answers.


Report-Only Mode (High-Value Exam Concept)

Risk-based Conditional Access policies are commonly evaluated using report-only mode.

Microsoft tests this to ensure you understand:
- Impact analysis
- Safe rollout practices
- Avoiding administrator lockout

Exam pattern:
“What should you do to evaluate the impact of a risk-based policy?”

Correct answer:
Set the policy to report-only.


Common SC-300 Traps in This Area

Trap 1  
Assuming Identity Protection enforces access decisions.  
Identity Protection only detects risk.

Trap 2  
Confusing user risk with sign-in risk.  
User risk is account state.  
Sign-in risk is an authentication event.

Trap 3  
Thinking step-up authentication is a feature you enable.  
It is an enforcement outcome.

Trap 4  
Forgetting licensing requirements.  
Risk conditions require Microsoft Entra ID P2.


One-Sentence Exam Anchor

Identity Protection detects risk, but Conditional Access policies that reference user risk or sign-in risk determine whether access is allowed, blocked, or requires step-up authentication.


SECTION 4 — REPORTS VS CONFIGURATION (IDENTITY PROTECTION)

Purpose (Plain Language)

This section explains one of the most important and most confusing ideas in Identity Protection:
seeing something in a report does not mean it is enforced.

SC-300 heavily tests your ability to distinguish:
- visibility
- detection
- reporting
- enforcement

Most exam mistakes happen when candidates assume that a report equals a security action.


Core Rule (Exam Anchor)

Reports show what happened.
Policies decide what happens next.

Identity Protection reports risk.
Conditional Access enforces controls.


Why This Matters for the Exam

The Microsoft Entra admin center shows many dashboards, charts, and lists.
The exam expects you to know which of those are:

- informational only
- evaluative only
- enforcement-capable

Seeing “Risk detected” does not mean access was blocked.
Seeing “User is risky” does not mean remediation occurred.


Identity Protection Reporting Objects (Read-Only)

The following are reporting and visibility surfaces only.
They do not enforce anything.

- Risk detections
- Risky users
- Risky sign-ins
- Risky workload identities
- Dashboards and charts
- Weekly digest emails
- Security reports

These surfaces answer:
“What does the system believe is happening?”

They do not answer:
“What will the system do about it?”


Configuration Objects (Enforcement-Capable)

Only the following objects can change access behavior:

- Conditional Access policies
- User risk policy (implemented as CA)
- Sign-in risk policy (implemented as CA)
- MFA registration policy (enrollment, not enforcement)

If a control is not implemented as Conditional Access, it does not block, allow, or challenge access.


Critical SC-300 Pattern

The exam often describes a scenario like this:

“A user is marked as risky.”
“Risk detections are visible.”
“Sign-in is flagged as high risk.”

Then it asks:
“What should you configure to prevent access?”

Correct reasoning:
Reports already exist.
You must configure a Conditional Access policy.

Correct answer:
Create or modify a risk-based Conditional Access policy.


Dashboards Are Not Configuration

The Identity Protection dashboard aggregates information.
It does not create policies.
It does not enforce controls.
It does not remediate risk.

Dashboards exist to guide administrators, not to secure users.


User Risk vs Sign-In Risk (Reinforced Here)

Reports show:
- User risk level
- Sign-in risk level

Policies act on:
- User risk condition
- Sign-in risk condition

This distinction is intentional and exam-relevant.


Report-Only Mode (Common Exam Trap)

Report-only mode generates reports that look like enforcement.

In report-only:
- Access is not blocked
- MFA is not required
- Sessions are not interrupted

But reports will say:
“Policy would have applied.”

SC-300 expects you to recognize that this is simulation, not enforcement.


Another Exam Trap: “It Shows MFA Was Required”

In report-only mode, sign-in logs may say:
“MFA would have been required.”

This does not mean MFA was enforced.
It means the policy evaluated to true.

Only enabled policies enforce controls.


Sign-In Logs vs Identity Protection Reports

Sign-in logs show:
- Authentication events
- Applied or evaluated Conditional Access policies
- Result (success, failure, report-only success)

Identity Protection reports show:
- Risk assessment
- Risk classification
- Detection type

You often need both to answer exam questions correctly.


One-Sentence Exam Anchor

Identity Protection reports risk, but only Conditional Access configuration determines whether access is allowed, challenged, or blocked.

If enforcement is required, the answer is always Conditional Access.


SECTION 4 — REPORTS VS CONFIGURATION (IDENTITY PROTECTION)

Purpose (Plain Language)

This section explains one of the most important and most confusing ideas in Identity Protection:
seeing something in a report does not mean it is enforced.

SC-300 heavily tests your ability to distinguish:
- visibility
- detection
- reporting
- enforcement

Most exam mistakes happen when candidates assume that a report equals a security action.


Core Rule (Exam Anchor)

Reports show what happened.
Policies decide what happens next.

Identity Protection reports risk.
Conditional Access enforces controls.


Why This Matters for the Exam

The Microsoft Entra admin center shows many dashboards, charts, and lists.
The exam expects you to know which of those are:

- informational only
- evaluative only
- enforcement-capable

Seeing “Risk detected” does not mean access was blocked.
Seeing “User is risky” does not mean remediation occurred.


Identity Protection Reporting Objects (Read-Only)

The following are reporting and visibility surfaces only.
They do not enforce anything.

- Risk detections
- Risky users
- Risky sign-ins
- Risky workload identities
- Dashboards and charts
- Weekly digest emails
- Security reports

These surfaces answer:
“What does the system believe is happening?”

They do not answer:
“What will the system do about it?”


Configuration Objects (Enforcement-Capable)

Only the following objects can change access behavior:

- Conditional Access policies
- User risk policy (implemented as CA)
- Sign-in risk policy (implemented as CA)
- MFA registration policy (enrollment, not enforcement)

If a control is not implemented as Conditional Access, it does not block, allow, or challenge access.


Critical SC-300 Pattern

The exam often describes a scenario like this:

“A user is marked as risky.”
“Risk detections are visible.”
“Sign-in is flagged as high risk.”

Then it asks:
“What should you configure to prevent access?”

Correct reasoning:
Reports already exist.
You must configure a Conditional Access policy.

Correct answer:
Create or modify a risk-based Conditional Access policy.


Dashboards Are Not Configuration

The Identity Protection dashboard aggregates information.
It does not create policies.
It does not enforce controls.
It does not remediate risk.

Dashboards exist to guide administrators, not to secure users.


User Risk vs Sign-In Risk (Reinforced Here)

Reports show:
- User risk level
- Sign-in risk level

Policies act on:
- User risk condition
- Sign-in risk condition

This distinction is intentional and exam-relevant.


Report-Only Mode (Common Exam Trap)

Report-only mode generates reports that look like enforcement.

In report-only:
- Access is not blocked
- MFA is not required
- Sessions are not interrupted

But reports will say:
“Policy would have applied.”

SC-300 expects you to recognize that this is simulation, not enforcement.


Another Exam Trap: “It Shows MFA Was Required”

In report-only mode, sign-in logs may say:
“MFA would have been required.”

This does not mean MFA was enforced.
It means the policy evaluated to true.

Only enabled policies enforce controls.


Sign-In Logs vs Identity Protection Reports

Sign-in logs show:
- Authentication events
- Applied or evaluated Conditional Access policies
- Result (success, failure, report-only success)

Identity Protection reports show:
- Risk assessment
- Risk classification
- Detection type

You often need both to answer exam questions correctly.


One-Sentence Exam Anchor

Identity Protection reports risk, but only Conditional Access configuration determines whether access is allowed, challenged, or blocked.

If enforcement is required, the answer is always Conditional Access.


SECTION 5 — EXAM TRAPS AND PATTERNS (IDENTITY PROTECTION)

Purpose (Plain Language)

This section consolidates the recurring mistakes, misleading phrasing, and decision patterns that SC-300 uses when testing Identity Protection.

The exam does not test feature memorization.
It tests whether you can correctly reason about detection, reporting, and enforcement boundaries.


Trap 1 — Assuming Detection Equals Enforcement

Common exam phrasing:
“A user is marked as risky.”
“Risk detections are visible.”
“A sign-in is flagged as high risk.”

Incorrect assumption:
Access is automatically blocked or challenged.

Correct reasoning:
Nothing happens unless Conditional Access is configured.

Correct response:
Create or modify a Conditional Access policy that uses risk as a condition.


Trap 2 — Confusing User Risk with Sign-In Risk

User risk and sign-in risk are deliberately separate objects.

User risk:
- Long-term account state
- Aggregated over time
- Used for remediation actions

Sign-in risk:
- Single authentication attempt
- Real-time decision making
- Used for immediate access control

Exam pattern:
If the question emphasizes “this sign-in,” choose sign-in risk.
If it emphasizes “this user account,” choose user risk.


Trap 3 — Thinking Risk Policies Are Separate Engines

The exam may mention:
“User risk policy”
“Sign-in risk policy”

These are not separate systems.
They are Conditional Access policies that include risk conditions.

If the question asks where to configure them:
The answer is Conditional Access.


Trap 4 — Misinterpreting Report-Only Results

Report-only mode produces logs that look like enforcement.

Common misleading output:
“MFA would have been required.”
“Policy evaluated as applied.”

Incorrect conclusion:
The user was actually challenged.

Correct conclusion:
The policy was simulated only.

Exam pattern:
If report-only is mentioned, no enforcement occurred.


Trap 5 — Forgetting Licensing Requirements

Risk-based features require Microsoft Entra ID P2.

If a question involves:
- User risk
- Sign-in risk
- Identity Protection
- Risk detections

Then P2 is required, even if licensing is not mentioned explicitly.

P1 supports Conditional Access.
P2 supports risk-based Conditional Access.


Trap 6 — Misplacing Continuous Access Evaluation (CAE)

CAE is never configured directly.
There is no CAE blade.
There is no CAE policy.

CAE operates automatically when:
- An app supports it
- A Conditional Access or risk event occurs mid-session

Exam clues for CAE:
- “Apply immediately”
- “Revoke access without waiting”
- “Session interrupted”
- “Token invalidated”

When you see these phrases, think CAE.


Trap 7 — Assuming Dashboards Control Behavior

Dashboards show:
- Risk trends
- Aggregated detections
- Status summaries

Dashboards do not:
- Enforce policies
- Block access
- Require MFA

If the question asks “what should you configure,” dashboards are never the answer.


Trap 8 — Overthinking MFA vs Step-Up Authentication

Step-up authentication is a concept.
MFA is a control.

If MFA is an option, it is usually the correct answer.
If the question speaks abstractly about “stronger authentication,” step-up authentication may be referenced.

Do not treat them as mutually exclusive.


Trap 9 — Mixing Identity Protection with Identity Governance

Identity Protection answers:
“Is this risky?”

Identity Governance answers:
“Should this user still have access?”

If the question involves:
- Risk
- Anomalous behavior
- Sign-in analysis

You are in Identity Protection territory.

If it involves:
- Reviews
- Approval
- Entitlement lifecycle

You are in Identity Governance territory.


Final Exam Anchor (Memorize This)

Identity Protection detects risk.
Conditional Access enforces decisions.
Reports show what happened.
Policies decide what happens next.

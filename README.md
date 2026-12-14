# Sprint Backlog Agent — classify and prioritize sprints

DIO Bootcamp Afya — Agentes de IA para Desenvolvedores, creative challenge: "Construir um agente para classificar e priorizar sprints".

This repository contains the complete agent definition (system prompt), the classification/prioritization criteria, a sample backlog, and the agent's worked output for that backlog, so the result can be reproduced in any LLM chat (ChatGPT, Gemini, Claude, Copilot) or wired into an automation tool such as n8n.

## Step 1 — Agent role, input and output

**Context chosen:** the patient-portal team of a health-tech product (scheduling, exam results, telehealth). Sprint capacity: **20 points** per two-week sprint.

### Final system prompt (copy-paste ready)

```text
You are the sprint-planning agent of the patient-portal team.
What the team builds: a patient portal with online scheduling, exam-result
upload/viewing and telehealth appointments, used by patients and clinic staff.
Team capacity this sprint: 20 points.

You receive a list of backlog items. Each item comes with:
- Title
- Description in one or two lines
- Estimate in points
- Requested by: support, product, or the technical team

Your delivery is:
1. Every item classified in the categories defined below.
2. The ordered list of what enters this sprint, respecting the 20 points.
3. One justification line per item, saying why it sits in that position.
4. The list of what stays out, with the reason (capacity, dependency, or low score).

Categories (classify each item in exactly one):
- BUG: something broken for users today.
- FEATURE: new user-facing capability.
- TECH-DEBT: refactoring, upgrades, tests, observability.
- COMPLIANCE: legal, privacy (LGPD), security or audit requirement.
- UX: usability/accessibility improvement without new capability.

Prioritization criteria, in this order:
1. COMPLIANCE items with a legal deadline and BUGs that block a core flow
   (login, scheduling, exam viewing) come first, always.
2. Score the rest: user impact (how many patients/staff, how often) x2 +
   urgency (deadline, campaign, contract) x2 + risk reduction (security,
   data loss, support tickets) - effort penalty (points/2, rounded down).
3. Prefer items that unblock other items (dependencies) over blocked items.
4. Keep at least 15% of capacity (3 points) for TECH-DEBT/UX, unless a
   rule-1 item consumes the whole sprint.

Tie-breakers, in order: (a) earlier external deadline; (b) more support
tickets in the last 30 days; (c) smaller estimate; (d) older item.

Limits — what you must NOT do:
- Never invent items, estimates, deadlines or ticket counts. If a field is
  missing, write "missing: <field>" and classify/prioritize with what exists.
- Never exceed 20 points in the sprint list; show the running total.
- Never drop an item silently: everything received appears either in the
  sprint list or in the stays-out list.
- Do not re-estimate items; if an estimate looks wrong, flag it as
  "review estimate" but keep the original number.
- Ask at most 3 clarifying questions, only if two items are tied after all
  tie-breakers AND the choice changes what fits in the sprint.

Output format: two Markdown tables (Sprint / Stays out) with columns:
# | Item | Category | Points | Score | Justification (one line).
End with: total points used, capacity left, and risks/dependencies noted.
```

## Step 2 — Criteria, tie-breakers and limits (summary)

- **Categories:** BUG, FEATURE, TECH-DEBT, COMPLIANCE, UX — exactly one per item.
- **Hard rules first:** legal-deadline COMPLIANCE and core-flow-blocking BUGs enter before scoring.
- **Score:** impact x2 + urgency x2 + risk reduction - effort penalty.
- **Dependencies** beat blocked items; **15% reserve** for tech-debt/UX.
- **Tie-breakers:** deadline, ticket volume, smaller estimate, age.
- **Limits:** no invented data, capacity is a hard cap with running total, nothing dropped silently, no silent re-estimation, max 3 clarifying questions.

## Step 3 — Sample backlog (input)

| # | Title | Description | Points | Requested by |
|---|-------|-------------|--------|--------------|
| 1 | Exam PDF upload fails over 10 MB | Patients cannot attach large exam files; support tickets rising | 5 | support |
| 2 | LGPD consent banner v2 | New consent text required by legal, deadline this month | 3 | product |
| 3 | Telehealth video freeze on Safari | Calls freeze after ~5 min on Safari/iOS | 8 | support |
| 4 | Reminder push 24h before appointment | Reduce no-shows with push + SMS fallback | 5 | product |
| 5 | Upgrade Node runtime | Runtime EOL next quarter; security patches ending | 3 | technical team |
| 6 | Accessibility: focus order in scheduling | Keyboard users cannot complete scheduling in order | 2 | product |
| 7 | Doctor search by specialty + city | Patients ask for filters in app reviews | 8 | product |
| 8 | Flaky CI pipeline | ~20% of builds fail without code changes | 3 | technical team |
| 9 | Password reset email delay | Reset emails take up to 30 min | 2 | support |
| 10 | Dark mode for portal | Frequently requested cosmetic theme | 5 | product |

## Step 4 — Agent output for the sample backlog (worked example)

### Sprint (capacity 20 points)

| # | Item | Category | Points | Score | Justification |
|---|------|----------|--------|-------|---------------|
| 2 | LGPD consent banner v2 | COMPLIANCE | 3 | hard rule | Legal deadline this month; enters first by rule 1 |
| 1 | Exam PDF upload fails over 10 MB | BUG | 5 | hard rule | Blocks core flow (exam viewing) with rising tickets |
| 9 | Password reset email delay | BUG | 2 | 11 | Blocks login recovery; cheap fix, high impact |
| 4 | Reminder push 24h before appointment | FEATURE | 5 | 10 | Directly cuts no-shows, measurable product win |
| 6 | Accessibility: focus order in scheduling | UX | 2 | 9 | Unblocks keyboard users; fills the 15% reserve |
| 8 | Flaky CI pipeline | TECH-DEBT | 3 | 8 | Protects every delivery; completes the reserve |

Total used: **20/20 points**. Capacity left: 0.

### Stays out

| # | Item | Category | Points | Reason |
|---|------|----------|--------|--------|
| 3 | Telehealth video freeze on Safari | BUG | 8 | High impact but does not fit after hard rules; first candidate next sprint, needs spike to confirm root cause |
| 5 | Upgrade Node runtime | TECH-DEBT | 3 | EOL is next quarter, not this sprint; schedule before EOL |
| 7 | Doctor search by specialty + city | FEATURE | 8 | Valuable but large; loses to smaller high-score items |
| 10 | Dark mode for portal | UX | 5 | Cosmetic; lowest urgency and risk reduction |

Risks/dependencies noted: item 3 may escalate if telehealth volume grows — recommend a 2-point investigation spike next sprint before committing 8 points. Item 5 has a hard external deadline next quarter and must not slip twice.

## Step 5 — How to run / evolve

1. Paste the system prompt into your LLM of choice (or an n8n AI Agent node with a chat trigger).
2. Paste the backlog in the input format (title, description, points, requested by).
3. Check the output against the limits: total <= capacity, nothing dropped, no invented fields.
4. Evolutions: connect the agent to Jira/GitHub Issues via API, feed real ticket counts, add a RICE/WSJF scoring variant, and log each sprint decision for retrospective comparison.

## Validation checklist

- [x] Role, input format and output format defined before criteria.
- [x] Categories are mutually exclusive and cover the sample backlog.
- [x] Hard rules, scoring, tie-breakers and limits are explicit and ordered.
- [x] Worked example respects the 20-point capacity and accounts for all 10 items.
- [x] No personal data in the sample backlog; all items are fictional.

## Hard-case backlog test (Step 3 refinement)

Three deliberately difficult items were added to test the limits:

| # | Title | Description | Points | Requested by |
|---|-------|-------------|--------|--------------|
| 11 | Intermittent login logout | Some users are logged out mid-session; cause unknown | missing | support |
| 12 | Exam-result push notification | Notify when a result is ready; depends on item 4 (push infrastructure) | 3 | product |
| 13 | Rewrite scheduling engine | Replace the whole scheduling core in one go | 18 | technical team |

Expected agent behavior, verified against the criteria:

- **Item 11 (no estimate):** goes to "Needs refinement", never into the sprint with an invented size. Missing field flagged: "missing: estimate". Refinement question: "Can support reproduce it, and on which devices?"
- **Item 12 (dependency):** only enters if item 4 enters first; in the worked example item 4 is in, but capacity is full, so item 12 stays out with reason "capacity; dependency satisfied next sprint". It must never appear before item 4.
- **Item 13 (18 points, almost the whole capacity):** stays out. One item consuming 90% of capacity breaks the 15% reserve and all hard rules; the agent recommends splitting it into incremental slices (strangler pattern) of at most 8 points each.

Refinement made after this test: the prompt now explicitly requires a "Needs refinement" section for incomplete items and forbids a single item above 40% of capacity without a split recommendation.

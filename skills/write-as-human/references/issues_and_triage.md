# Issue Tracker Tickets and Triage

Write bug reports, handoffs, alert or test-failure triage notes, and RCA
updates so any engineer can gauge real impact, understand the mechanism, and
act on the ticket in one pass.

## 1. Filing a Bug or Issue

*   **Title (<= 70 chars):** Name the broken component, symptom, and trigger
    condition ("Auth proxy returns 500 when JWT lacks kid header").
*   **Impact first:** State the environment (prod, staging, CI), affected users
    or traffic share, frequency, and severity in the first 2 sentences.
*   **Minimal repro:** Give exact inputs, commands, or request payloads needed
    to reproduce. Move long logs, stack traces, and raw JSON into a collapsible
    `<details>` block or attach them.
*   **Expected vs. actual:** One short sentence each.
*   **Observed failure stage:** Tag whether the failure happens at build time,
    config/control-plane apply, or runtime. Do not guess a root cause as fact.

## 2. Neutral Triage (Zero Dismissive Labels)

Never label a bug, alert, test failure, or finding as *noise*, *just test
noise*, *unimportant*, *trivial*, *irrelevant*, *harmless*, *benign*, or *safe
to ignore*. State neutral facts instead:

*   **Environment and blast radius:** Where it fails (CI only, staging canary,
    10% of prod traffic in us-east-1) and what user or system flow breaks.
*   **Failure mechanism:** One sentence linking trigger `A` to failure `B` (or
    "Cause unknown; checking retry logs.").
*   **Frequency and priority:** Occurrence count/rate and concrete priority
    (`P0` through `P3`, or your tracker's severity field) with the reason.
*   **Next owner and action:** Name the person or team (`@oncall-team`) and the
    single next step.

### Before and After: Triage Comment

**Bad (dismissive label, missing impact and owner):**

```text
This test failure is probably just harmless flake / test noise. Safe to ignore
for now while we keep rolling out.
```

**Good (neutral impact, calibrated uncertainty, clear next step):**

```text
Seen 3 times in CI on PR #412, not yet observed in staging or prod. The rate
limiter test expects a 429 within 50ms, and the runner occasionally stalls for
80ms under parallel load. Priority P3 (CI flake only). My guess is the tight
timeout; I will check runner CPU logs before increasing the deadline.
```

## 3. Handoffs and RCA Updates

*   **Open with status and ask:** Start sentence 1 with the current state and
    what you need from the next owner ("Mitigated by rolling back #398; need
    @payments-oncall to verify dead-letter queue drain.").
*   **Keep sources separate:** Cite distinct PRs, issues, alerts, and logs
    individually (`#398`, `PROJ-412`) rather than folding one into another.
*   **Separate verified facts from guesses:** Mark hypotheses plainly ("My guess
    is...") and never use stacked hedges (*may potentially*, *could possibly*).
*   **Close with the follow-up:** List the exact preventive fix or open ticket
    link, not a generic "We will continue monitoring."

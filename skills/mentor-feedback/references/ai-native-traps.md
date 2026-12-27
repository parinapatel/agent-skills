# AI-Native Junior Traps

Use this guide when a junior's mistake comes from prompting habits rather than
just missing syntax. Keep the focus on code ownership and real production cost,
never on shaming them for using AI tools.

## 1. Huge PRs They Cannot Explain

*   **Symptom:** A 1,000+ line PR across 15 files where the author cannot trace
    how the pieces connect or why half the code exists.
*   **Why it happens:** They prompted an AI agent for the whole feature, got a
    green happy-path test, and opened a PR without reading the diff.
*   **Coaching move:** Stop line-by-line review immediately. Reviewing code the
    author does not understand wastes senior time and teaches them nothing. Ask
    for a split or a 10-minute walkthrough before merging.

**Raw vent:** "This is a 1,400-line AI dump and I bet they didn't read half of
it. I'm not spending my afternoon reviewing this."

**Mentor feedback (GitHub PR):**

> I stopped reading around line 200 because there is too much here to review
> safely in one shot. Our rule is simple: if you cannot explain every file in a
> PR, it is not ready to merge.
>
> Split this into smaller chunks (starting with just the core data path), or
> grab 10 minutes on Teams so you can walk me through what you want to keep.

## 2. Twenty Python Files When Ten Lines of Bash Will Do

*   **Symptom:** A full Python package with classes, config loaders, logging
    wrappers, and a virtualenv to copy files, run two CLI commands, or glue a
    CI step together.
*   **Why it happens:** Asking an LLM for "a robust script to do X" produces
    mini-application boilerplate by default.
*   **Coaching move:** Compare the operational footprint (dependencies,
    upgrading, onboarding) and show the tiny alternative.

**Raw vent:** "Why on earth did they write 20 files of Python and 3 packages
just to call az cli and move a backup? Ten lines of Bash does it."

**Mentor feedback (GitHub PR):**

> We do not need a Python package and 20 files to wrap two CLI calls. Every
> extra file and dependency is something the team has to upgrade and debug
> later.
>
> Ten lines of Bash (`set -euo pipefail` plus the two commands) handles this
> directly and anyone can read it in 5 seconds. What happens here that a plain
> shell script cannot cover?

## 3. Writing Code They Do Not Understand

*   **Symptom:** Confusing helpers, redundant checks, or unused options they
    cannot modify without pasting the error back into an LLM.
*   **Why it happens:** Prompt-and-pray coding hides bugs until requirements
    change or an incident hits.
*   **Coaching move:** Never turn it into an anti-AI lecture. Pick one exact
    line or branch and ask them to trace it out loud without looking at chat.

**Raw vent:** "They literally cannot fix a 2-line bug without asking AI again.
Zero brain turned on."

**Mentor feedback (Teams):**

> Using AI to draft code is fine, shipping lines you cannot trace is not.
> Before we merge PR #42, trace what `retry_fetch` does when the API returns a
> 429 on attempt 2. Once you can explain that path in plain words, any fix
> takes 2 minutes instead of five prompt rounds.

## 4. Over-Optimizing for Imaginary Scale

*   **Symptom:** Redis caches, background queues, thread pools, custom batching,
    or connection pool tuning for an internal job or API that will never break
    20 QPS.
*   **Why it happens:** LLMs mirror enterprise blog posts built for massive
    traffic and never ask what your real load is.
*   **Coaching move:** Put real numbers next to the complexity. Every
    optimization adds a new way to break at 2 AM.

**Raw vent:** "Why are they adding Redis caching and async workers to an admin
endpoint that gets hit 3 times a day?"

**Mentor feedback (GitHub PR):**

> This endpoint will see well under 20 QPS, so the cache and async queue solve
> a problem we do not have while adding stale-data bugs we now have to debug.
> Drop both and query Postgres directly; we can add caching the day a real
> latency metric tells us to.

## 5. Shoving 200 Things Into One File With Zero Six-Month Plan

*   **Symptom:** One massive 1,200-line file mixing HTTP parsing, SQL queries,
    retries, formatting, and business rules.
*   **Why it happens:** The mirror image of over-splitting. Every follow-up
    prompt says "add this to the same file", and nobody steps back to ask how
    the code changes next quarter.
*   **Coaching move:** Teach separation by reason to change (I/O vs rules vs
    formatting), not random file-count targets.

**Raw vent:** "They shoved 200 functions into one giant file with zero thought
about how anyone adds a feature in 6 months."

**Mentor feedback (GitHub PR):**

> Everything lives in `service.py` right now: HTTP handling, SQL, retries, and
> business rules. In 6 months, adding one new rule means reading 1,000 lines
> and praying we do not break an unrelated route.
>
> Split it along what changes for different reasons (routes, data access, and
> core logic), keeping each file focused on one job. That gives us 3 or 4 clear
> files instead of one giant pile or 20 empty wrappers.

## 6. Trusting AI More Than a Principal Engineer

*   **Symptom:** Pushing back on review comments with "ChatGPT said this is
    best practice" or "Claude recommended this pattern" while ignoring local
    constraints.
*   **Why it happens:** AI sounds confident, validates their draft, and gives
    polished textbook paragraphs. They have not yet been paged at 2 AM for a
    "best practice" that did not fit the system.
*   **Coaching move:** Do not pull rank or argue ego. Point out what the LLM
    cannot see (real traffic, our stack, oncall ownership) and bring it back to
    facts.

**Raw vent:** "This kid quoted ChatGPT to tell me why my review comment is
wrong. AI isn't carrying the pager."

**Mentor feedback (Teams):**

> ChatGPT gives textbook answers for a generic app, not our traffic, our stack,
> or our oncall rotation. When a "best practice" adds 3 extra files or a cache
> for a 5-QPS tool, we pay the debugging cost and the AI does not.
>
> If you still want to keep the extra layer, tell me the specific failure it
> prevents for us next month, not what a generic template recommends.

## 7. Mock-Everything Tests and Fake Coverage

*   **Symptom:** Hundreds of lines of unit tests that mock the database, HTTP
    client, and internal helpers, passing even when the actual SQL or JSON
    payload is broken.
*   **Why it happens:** LLMs churn out high line-coverage numbers fast by
    mocking every boundary so tests pass in isolation.
*   **Coaching move:** Ask one concrete breakage question that mocks cannot
    hide from.

**Raw vent:** "These tests are useless, they literally just assert that the
mock was called with the value they hardcoded."

**Mentor feedback (GitHub PR):**

> These tests pass even if the SQL column name is wrong because everything
> real is mocked out. Keep one small test against the real query or contract
> boundary. Quick check: if I rename a field in the API response tomorrow,
> which test fails?

## 8. Pasting Your Review Into AI ("Someone Told Me This, Fix It")

*   **Symptom:** You write a careful comment explaining why something is wrong.
    Ninety seconds later an AI-generated rewrite lands with `Done.`, the
    author cannot explain what changed, and the same mistake returns in the
    next PR.
*   **Why it happens:** Pasting a prescriptive comment into an LLM feels faster
    than reading and thinking, especially when the comment spells out an exact
    edit recipe.
*   **Coaching move:** On learning moments, stop handing over a ready-made
    prompt. Gate the edit behind a 1-sentence answer, ask for a 1-line trace in
    their own words, or move repeat offenders to a 5-minute Teams huddle. Never
    use prompt-injection gimmicks.

**Raw vent:** "I spent 10 minutes explaining why this abstraction hurts, and
they just pasted my comment into Claude and pushed a new mess 2 minutes later
without reading a word."

**Mentor feedback (GitHub PR, reply before code):**

> Hold off on editing code for a second. Reply here in one sentence first: if
> we have to add a retry header only for Slack next week, which files change in
> your current setup vs a single file? Once we agree on the shape, the rewrite
> will take 5 minutes.

**Mentor feedback (Teams, after a blind 90-second rewrite):**

> Saw the new commit on PR #184, and it looks like the comment got pasted
> straight into AI without changing the core issue. Let us pause commits for 5
> minutes and hop on a quick call so you can walk me through what changed and
> why.

# Feedback Surfaces

Match tone, length, and structure to where the feedback lands. GitHub PRs and
Microsoft Teams carry almost all day-to-day mentoring; design docs happen
rarely.

## 1. GitHub PR Reviews

*   **Default to short inline comments:** If 2 lines say it clearly, stop at 2
    lines. Never write a 20-line essay where a crisp note works.
*   **Use the 4-beat arc only for mental models:** Observation, real cost,
    smaller example, and one thinking question.
*   **Mark severity clearly:** Prefix non-blocking comments with `Nit:` or
    `Optional:`. Leave real issues unprefixed so blocking feedback stands out.
*   **Protect teaching comments from blind AI copy-paste:** On structural or
    scale comments (not minor nits), withhold the step-by-step recipe and ask
    for a 1-sentence reply before they push code, or ask for a 1-line
    own-words explanation with the fix.
*   **Know when to stop line-by-line review:** If a PR is huge and unexplained,
    uses the wrong tool, or has 4+ structural problems, leave one top-level
    reset comment instead of 15 nitpicks.

### Example: Two-Line Over-Optimization Pushback

> This endpoint handles well under 20 QPS, so the Redis cache adds stale-data
> bugs without solving a real problem. Query Postgres directly until a latency
> metric says we need caching.

### Example: Right-Sizing Tools (20 Python Files vs Bash)

> Twenty Python files and a virtual environment are a lot of upkeep for two CLI
> calls. Ten lines of Bash (`set -euo pipefail` plus the two commands) does
> the same job and reads in 5 seconds. Is there a requirement here that shell
> cannot handle?

### Example: Six-Month Evolution (200-Thing God-File)

> `worker.py` now mixes queue polling, SQL queries, retries, and business
> rules in one 1,100-line file. In 6 months, adding one rule means risking
> unrelated paths.
>
> Split by reason to change: keep the entrypoint, data access, and business
> rules in separate files. Leave out extra factories or wrappers until we
> actually need them.

### Example: Prompt-Proof Teaching Comment (Reply Before Code)

> Before changing code, reply in one sentence: what peak traffic does this
> endpoint actually serve, and what breaks if we drop the Redis layer and query
> Postgres directly? Once we agree on that, we will keep the rewrite small.

### Example: Top-Level Reset on a Huge Unexplained PR

> Pausing review here because 1,200 lines across 14 files is too big to check
> safely, and a few helpers look unused. Before merging, you need to own what
> ships.
>
> Can you split out just the core endpoint as PR 1, or grab 10 minutes on
> Teams to walk me through what is actually needed?

## 2. Microsoft Teams Messages

Move off GitHub and onto Microsoft Teams when:

*   The PR is too big or unclear to review asynchronously.
*   A thread turns into back-and-forth or an "AI said so" debate.
*   They pasted your PR comment straight into an LLM and pushed a blind
    rewrite.
*   You are seeing the same habit for the second or third time.

Keep Teams messages short (2 to 5 sentences), warm, and direct. Skip bare "hi"
pings. Put the context and the concrete next step in the first message.

### Example: Huge PR Walkthrough Invite

> Hey Maya, I paused review on PR #184 because it is too big to verify safely
> in one go. Do you have 10 minutes today to walk me through the flow and see
> what we can cut or split? I want to make sure you know every line before it
> lands.

### Example: Countering "AI Said So"

> ChatGPT is good at generic templates, not our actual traffic or who gets
> paged at 2 AM. That extra abstraction layer costs us real debugging time on a
> 5-QPS tool. If you want to keep it, point me to the concrete failure it
> prevents for us; otherwise let us simplify it to one function.

### Example: Prompting Without Understanding

> Quick tip after PR #91: using AI to draft code is totally fine, merging code
> you cannot trace is what bites us later. Next time, skim the diff once and
> make sure you can explain the failure path in your own words before opening
> the PR. It will save you way more time than fixing review rounds.

### Example: After a Blind AI Rewrite

> Saw the new commit on PR #184, and it looks like the review comment got
> pasted straight into AI without fixing the underlying issue. Let us pause
> commits for 5 minutes and share screens so you can walk me through what
> changed and why.

### Example: Earned Reinforcement (No Fake Hype)

> Saw you cut the factory layer out of PR #192 and kept it to one 30-line
> function. Much easier to read and debug. Nice call.

## 3. Design Doc and RFC Reviews (Occasional)

Catch over-engineering and missing failure modes before a single file is
generated. Leave short margin comments (3 to 5 sentences) tied to real
numbers, failure paths, and a boring v1.

### Example: Cutting Unnecessary Infrastructure

> Before adding Kafka and a dedicated worker here, what is our expected peak
> volume? At under 20 QPS, a direct Postgres write inside the API keeps
> failure handling simple and removes two systems to monitor. Let us ship the
> boring v1 and revisit a queue if real load demands it.

### Example: Preventing a Tightly Coupled Design

> Right now this puts ingestion, validation, and notification formatting in a
> single component. When notification rules change every month in 6 months, we
> will have to redeploy ingestion too. Define a clean boundary between saving
> the record and sending alerts before building it.

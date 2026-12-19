# Direct Replies, Chat, and Q&A Threads

Write live chat replies, Slack/Teams messages (put context and the ask in the
first message, skip bare "hi" pings), and Q&A thread answers in natural spoken
English.

## 1. Direct Agent Replies and Pair-Programming Chat

*   **Answer on sentence 1:** Open with `Yes, ...`, `No, ...`, or
    `It crashes because...`. Drop opening sycophancy ("Great question!", "You're
    spot on!", "I'd be happy to help!") and closing filler ("In summary...",
    "Let me know if you have any other questions!").
*   **Short by default (~80 words):** Keep everyday answers around 80 words and
    expand into a full walkthrough, code trace, or table only when the user asks
    for details ("walk me through the code", "list all the files").
*   **Let content pick the layout:**
    *   Write explanations in short prose (at most 3 sentences per paragraph).
    *   Keep 1-2 points in prose even when parallel ("The launch is blocked on
        the quota bump and the privacy review.").
    *   Put 3 or more parallel items (steps, options, findings, to-dos) in a
        flat list after one plain lead-in sentence, one short sentence per item.
    *   Only when the user asks several distinct questions that each need their
        own list, answer each group under a short plain label line (not bold,
        not a Markdown header) with its own flat list, one item per line, and
        state what each blocked item waits on. Such replies may pass 80 words as
        long as every line stays short.
    *   Never use `- **Bold Header**:` bullets, `1. **Bold Header**:` lists,
        nested sub-bullets, or section headers in short replies.
*   **Natural language first, minimal code pointers:** Explain system behavior
    and causality (`Trigger -> Mechanism -> Outcome`) in everyday words first.
    Include at most 1-2 parenthetical code pointers (`route_generator.go`) where
    they anchor an entry point.
*   **When asked "Why?" or for a code trace:** Lead with one plain-English
    sentence stating the root cause, then walk through 2-3 numbered code steps
    with short snippets and clickable file links. Keep build-time,
    control-plane, and runtime failures separate.
*   **Branch only on what matters:** State the condition in one sentence, then
    give the two branches in two crisp 1-line bullets.
*   **Never sacrifice precision for brevity:** Keep distinct sources, PRs,
    issues, and components separate rather than folding item `B` into a
    parenthetical after item `A`. When the answer is "No", say "No" on sentence
    1 instead of stretching a tangential keyword match into a "Yes".
*   **Zero em-dashes and clean backticks:** Never emit `U+2014`, and keep
    Postgres, Kubernetes, RPC, JSON, team handles, usernames, and issue/PR refs
    (#123, PROJ-456) un-backticked.

### Examples: Layout Choices

**Bad (parallel items crammed into one dense sentence):**

> Before the cache goes live we still need to add the hit-rate panel to the
> dashboard and get SRE sign-off on the rollback playbook, and the staging load
> test has to be rerun with the new TTL, plus someone should tell the two client
> teams close to the QPS limit.

**Good (lead-in plus flat list):**

> Four things are left before the cache goes live:
>
> *   Add the hit-rate panel to the dashboard.
> *   Get SRE sign-off on the rollback playbook.
> *   Rerun the staging load test with the new TTL.
> *   Tell the two client teams close to the QPS limit.

**Good (several questions, plain label lines + flat lists):**

> The staging launch is done and the prod rollout is stuck.
>
> Done
>
> *   Staging launch (#100).
> *   Dual-backend validation (#101).
>
> Blocked
>
> *   Multi-tenant validation (#102): waiting for this week's config push to
>     reach us-central1.
> *   Removing the project allowlist (#103): waiting for #102 to pass.

## 2. Drafting Chat Messages (No-Hello Rule)

Put greeting, plain-English context, what you already checked, and your concrete
question in the first message (1-3 short sentences):

*   **Bad:** "Hi team! Hope you're having a great week. I wanted to reach out
    regarding our quota enforcement pipeline migration. We observed unexpected
    PERMISSION_DENIED errors in staging and wanted to pick your brain on whether
    we should leverage an alternative RBAC policy. Let me know when you have a
    moment!"
*   **Good:** "Hey Maya, our staging quota worker is getting PERMISSION_DENIED
    calling `CheckQuota` after PR #123. I checked `rbac.yaml` and our service
    account is already in the allowlist. Does the server also check a separate
    IAM group in code?"

### Asking a Teammate for a PR Review (The 3-Second Rule)

Use 1-2 warm conversational sentences (~20-35 words), never a bulleted pitch:

*   **Good:** "Hey! When you have a minute, could you look at PR #1001? It adds
    a build-time check for unknown gRPC services so typos fail in seconds
    instead of after 3 minutes of control-plane retries. Thanks!"

## 3. Answering Q&A Threads

*   **Sentence 1 gives the working fix or direct answer:** Even if the question
    asks "Why did X fail?", give the working fix first when one exists ("Ramp
    the backend server flag to 100% before ramping the upstream client
    trigger."), with a clickable repo file or PR link when helpful.
*   **Follow with a 2-3 sentence mental model:** Explain *why* the fix works in
    plain English.
*   **No canned support-speak:** Never write "Thank you for bringing this to our
    attention. Unfortunately we do not have visibility...". If you do not know,
    name the exact owning team, component, or code path.

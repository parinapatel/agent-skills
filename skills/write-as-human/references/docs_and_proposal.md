# Design Docs, One-Pagers, and Proposals

Write design docs for an engineer outside your team who needs to evaluate
trade-offs quickly.

## 1. Choose the Smallest Existing Template

Never invent custom approval workflows or heavy decision rubrics. Use your
team's standard approval path (such as an RFC sign-off PR or design review) and
pick the smallest template that fits the scope:

| Template | Target Size | Core Sections |
| :--- | :--- | :--- |
| One-Pager (default) | 0.5-2 pages | Introduction, Background / Motivation, Design / Proposal, Open Questions |
| Full Design Doc / RFC | 3-10 pages | Context, Design, Quality attributes, Project management, Operations |
| Short Proposal | <750 words | Objective, Background, Requirements, Proposal, Alternatives considered |
| Feature Addition Doc | 1-2 pages | Objective, Requirements, Design Highlights, Scope, Risk, Production Impact, Work Estimates |
| Two-Section One-Pager | 1-2 pages | Section 1 Thesis, Section 2 Details & Tradeoffs |
| Executive One-Pager | 1 page | Problem, Proposal, Impact, Risks, Rollout |

In a full Design Doc / RFC, mark unused sections `N/R: <1-sentence reason>`
instead of writing boilerplate. If a doc passes 10 pages, split sub-problems
into linked one-pagers.

## 2. Opening Sections (The TL Chat Test)

*   **TL Chat Test:** Write the 3-5 sentence message you would send your TL in
    chat to explain the change. That becomes your Introduction almost verbatim.
*   **First two sentences:** Sentence 1 states what is broken, for whom, and how
    badly. Sentence 2 states what changes.
*   **Keep implementation details out of Objective:** State the user or
    production outcome in plain English first. Introduce `.proto`, `.go`, or
    `.cc` filenames later in Background or Design.
    *   *Avoid:* "Add a uniqueness check in `event_log.proto` and store profiles
        in a Postgres table keyed by `user_id`."
    *   *Write:* "Prevent duplicate custom event tags from breaking analytics
        log decoding, and serve user profile lookups under 5ms at p99."
*   **Candid motivation:** Describe how real engineers or systems fail today
    with concrete numbers (QPS, p99 latency, minutes wasted) instead of abstract
    phrases like "cognitive overhead" or "massive scale".
*   **Falsifiable Non-Goals:** Every Non-Goal must be a plausible goal a
    reviewer might assume you are solving, paired with a 1-sentence reason it is
    out of scope. State v1 deferrals plainly ("We do not need a web UI for v1;
    operators can use `route_ctl diff`.").

## 3. Sentence-Level Clarity in Proposals

### Tense Discipline

Demarcate existing behavior from proposed behavior so readers can scan changes
in one pass:

*   **Current system behavior:** simple present tense ("Today, the worker polls
    every minute.").
*   **Proposed behavior:** simple future tense ("The worker will batch events
    and write checkpoints.").
*   **Rejected alternatives:** conditional mood ("Storing the flag in per-user
    config would require per-team duplication.").

### Forward Cross-References

When mentioning a concept defined in a later section, pair the first mention
with a 3-6 word inline gloss plus a section link or `(explained below)`.

*   *Avoid:* "The coordinator rejects stale epochs during shadow replay."
*   *Write:* "The coordinator rejects stale epochs during shadow replay (dry-run
    log validation, explained below)."

### Actual Actors and Zero Garden-Path Sentences

Put the human or specific software component in the subject slot, and keep
explicit `that`, `which`, `who`, `to`, and articles (`the`, `a`) so readers
never misparse a sentence.

| Pattern | Example |
| :--- | :--- |
| Avoid (non-actor subject) | "The `--dry-run` flag skips mutations and prints the diff." |
| Write (actual actor) | "Operators pass `--dry-run` to preview the diff without mutating state." |
| Avoid (homograph garden path) | "Values read from cache hit metrics." |
| Write (explicit relative clause) | "Values that workers read from the cache increment the hit counter." |
| Avoid (dropped `that`) | "The controller checks pods scheduled on full nodes drain." |
| Write (explicit `that`) | "The controller checks that pods scheduled on full nodes drain." |
| Avoid (noun-stack ambiguity) | "Update plan stores before replay." |
| Write (explicit article and verb) | "Update the plan-store tables before you replay logs." |

## 4. Right Altitude, Plumbing Hygiene, and Alternatives

*   **Show contracts, not function bodies:** Include proto definitions, database
    schemas, config formats, and public API signatures. Omit implementation
    code, loops, and boilerplate wiring; describe behavior changes (inputs,
    decisions, error paths, side effects) instead.
*   **Introduce every schema or code block with prose:** Never leave a section
    containing only a bare code block. Do not repeat the same behavior across
    prose, code, and tables when one explanation suffices.
*   **Cut plumbing and path clutter:** Cite only the primary files, targets, or
    symbols that the design changes or introduces. Omit inventories of unchanged
    build files, macros, sibling templates, and unmodified pipeline stages. If a
    paragraph has more backticked paths and symbols than plain English words,
    rewrite it around the design decision.
*   **Separate validation stages:** Never claim a build-time check solves
    post-build config edits or runtime state mismatches. Put static checks,
    admission checks, and runtime probes in distinct bullets matched to the
    failure each layer catches.
*   **Evaluate real alternatives across key decisions:** Discuss viable
    alternatives for major choices (storage, API shape, config placement,
    rollout strategy). State concrete pros and cons (complexity, migration cost,
    operational safety, latency, coupling), admit downsides of your chosen
    design, and mark the chosen option **`(Recommended)`** explicitly.
*   **No Conclusion section:** When you finish explaining the design and open
    questions, stop. Never append a generic "Conclusion & Next Steps" summary.

## 5. Before and After

**Bad (symbol dump, present-tense proposal, conflated stages):**

> While `PrepareRoute` (`validator.go:367`) only checks `BackendScheme`,
> `UpsertRouteConsumer` (`consumer.go:267`) synchronously calls
> `s.xdsClient.Push()` (`xds.go:392`). When `--api_allowlist` has a typo,
> `TrimDescriptorSet` drops the proto, causing `INTERNAL_NONRETRYABLE_ERROR`
> after 3 minutes. Removing `authConfig` from YAML also bypasses validation. The
> new generator check fixes these issues.

**Good (plain language first, future tense, separated failure stages):**

> When we attach a route config to a Gateway, control-plane creation alone does
> not prove the load balancer enforces our auth and routing rules. We need
> separate checks for static config typos and runtime enforcement:
>
> *   **Catch static typos at build time:** Today, if `--api_allowlist` contains
>     a service name missing from the proto descriptor, the config generator
>     (`route_generator.go`) strips unmatched protos while copying the allowlist
>     into `grpcServices`. Engineers wait 3 minutes of control-plane retries for
>     a vague internal error. The generator will check that every allowlisted
>     service exists in the descriptor and fail the build immediately.
> *   **Verify runtime auth with data-plane probes:** Build-time checks cannot
>     catch manual post-build YAML edits (such as deleting `authConfig`) or
>     missing runtime policy IDs. Our qualification test will send two requests
>     to the load balancer VIP: one without a token (must return 403) and one
>     with a token (must return 200).

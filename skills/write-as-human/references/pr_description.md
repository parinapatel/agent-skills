# PR Descriptions and Code Reviews

Write PR descriptions and code review comments (GitHub, GitLab, or similar) for
two readers: the teammate reviewing your PR today and the oncall engineer
running `git log` or `git blame` at 3:00 AM two years from now.

For mechanical PR metadata (`Fixes #123`, `Co-authored-by:`, test plan
checkboxes, or Jira keys like `PROJ-456`), follow your repository's PR template
and commit conventions. Use this guide for prose, structure, and tone.

## 1. PR Descriptions

*   **First line (<= 65 chars):** Imperative mood ("Fix", "Add", "Stop", never
    "Fixes" or "Fixed"). End with a period. Describe the behavior change in
    plain English.
    *   *Avoid:* "Enhance FooManager configuration handling and refactor helper
        methods."
    *   *Write:* "Stop retrying RPCs after 3 RESOURCE_EXHAUSTED errors."
*   **Body (1-2 short natural paragraphs: Problem -> Fix):**
    *   Paragraph 1: What happens in production today and why it breaks, without
        `file.cc:123` line-number dumps.
    *   Paragraph 2: What this PR changes to fix it, plus any non-obvious
        trade-off or follow-up.
*   **No diff inventories:** Never add a "Changes made:" bullet list reciting
    edited files or renamed functions. The review tool already shows the diff.
*   **No abstract throat-clearing:** Drop openers like "Analyzing how X
    interacts with Y across A, B, and C is necessary to determine...".
*   **Keep prose clean:** Apply the Backtick Debloat (no backticks on Postgres,
    Kubernetes, RPC, #123, PROJ-456) and zero em-dashes.

### Before and After: PR Description

**Bad (throat-clearing and buzzwords):**

```text
Enhance RouteConfig validation and load balancer verification.

Analyzing how invalid RouteConfig resources are handled across the Gateway
control plane, xDS translator, and regional Envoy proxies is necessary to
determine where static validations should be leveraged.

Changes made:
- Updated route_generator.go to add ValidateAllowlist.
- Updated route_generator_test.go to add unit tests.
```

**Good (plain-English Problem -> Fix):**

```text
Fail the build when --api_allowlist names an unknown gRPC service.

Today, a typo in --api_allowlist succeeds at build and apply time because the
config generator silently drops unmatched protos while still emitting the typo
in grpcServices. Engineers wait 3 minutes of control-plane retries before
seeing a generic internal error.

Check every service in --api_allowlist against the compiled proto descriptor
before writing the YAML, and fail the build with the unknown service name.
```

## 2. Code Review Comments (The 3-Second Rule)

Write like a direct, respectful colleague sitting next to the author, never like
an automated linter lecturer.

*   **One issue per comment, <= 30 words:** Keep each comment to 1-2 short
    conversational sentences that can be read in 3 seconds.
*   **Lead with what breaks:** Name the failing input or edge case in the first
    clause ("Crashes when `ids` is empty."). Drop preambles ("I noticed that",
    "It looks like").
*   **Explicit severity:** Prefix non-blocking comments with `Nit:`,
    `Optional:`, or `FYI:`. Unprefixed comments are blocking. Never put `Nit:`
    on a real bug.
*   **Talk about code, not the author:** Write "This drops the error", not "You
    dropped the error".
*   **Concrete over textbook:**
    *   *Avoid:* "Consider leveraging `std::string_view` here to optimize
        memory allocation patterns and adhere to modern C++ best practices."
    *   *Write:* "Can `name` outlive `request` here? If not, `std::string_view`
        avoids copying the string on every lookup."
*   **Zero em-dashes and zero dismissive labels:** Never use Unicode em-dashes
    (`U+2014`), and never brush off a finding or edge case as "noise" or
    "unimportant".

## 3. Replying to Reviewers

Protect reviewer attention. Replies should be shorter than the comments they
answer.

*   **Exact fix -> just `Done.`:** When the code does exactly what the reviewer
    asked, reply `Done.` Never repeat the comment or narrate the diff.
*   **Nuanced or partial fix -> `Done.` plus only the delta:** Start with plain
    `Done.` (never "Done for X.") and add one short sentence covering only the
    non-obvious delta.
*   **Answering a question or pushing back:** Use 1-2 conversational sentences
    (~20-35 words total). Zero multi-bullet essays, zero sycophancy ("Great
    catch!", "Thanks for the suggestion!"), and zero em-dashes.
*   **Confirm before publishing:** Always show draft review replies to the user
    in chat and get confirmation before publishing to a human reviewer.

### Before and After: PR Review Replies

**Bad (sycophancy, diff narration, and multi-bullet essay):**

```text
Great catch! As requested, I renamed tmp_v to route_version on line 88. For the
allowlist check, I prefer keeping it in route_generator.go for three reasons:
1. Shift-left velocity: Catches typos in 2 seconds during CI build.
2. Reduced toil: Avoids 3-minute xDS retries in consumer.go.
3. Testing: Added unit tests in the latest commit.
```

**Good (exact fix, nuanced delta, or 3-second pushback):**

```text
# Exact fix:
Done.

# Nuanced fix:
Done. Kept the legacy `tmp_v` alias on the deprecated proto field until #445 / PROJ-445 lands.

# Pushback or question answer:
Kept the allowlist check in `route_generator.go` so typos fail in 2 seconds at
build time instead of waiting 3 minutes for control-plane retries. Added a test
in the latest commit.
```

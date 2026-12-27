# Craft Field Guide

Use this guide when you know something feels wrong in a PR or design but need
crisp, plain-English words to teach the underlying principle and its real cost.

## Gut-Feeling to Principle Lookup

| Gut Feeling / Smell | Underlying Principle | Real Cost Later | Question to Ask |
| :--- | :--- | :--- | :--- |
| "I have to open 6 tabs to trace one line." | Shallow abstraction / over-indirection | Debugging takes 10 minutes instead of 10 seconds. | If this fails at 2 AM, how many files do we open to find the real call? |
| "They wrapped a 1-line call in 3 classes." | Premature abstraction / YAGNI | Every option change touches 4 files for zero reuse. | Where is the second real caller today? |
| "They built a spaceship for a grocery run." | Over-engineering / KISS | More moving parts, more failure modes, slower edits. | What is the smallest version that solves today's actual task? |
| "20 Python files for 2 CLI calls." | Right-sized tool selection | Extra dependencies, packaging, and upgrade toil. | Why can't 10 lines of Bash handle this? |
| "Caching and queues for under 20 QPS." | Premature optimization | Stale-data bugs and extra infra nobody asked for. | What measured latency or load number requires this today? |
| "200 things jammed into one file." | Separation of concerns / cohesion | Every edit risks breaking unrelated behavior. | In 6 months, which part of this file changes independently? |
| "Factory + Strategy with 1 implementation." | Pattern cargo-culting | Ceremony hides the 10 lines that actually run. | What real variation makes an interface earn its keep right now? |
| "One tiny edit breaks 5 unrelated areas." | Tight coupling / blast radius | Releases slow down and engineers stop refactoring. | How can we keep this change contained to one boundary? |
| "Only works if the network never fails." | Failure-mode design | Silent hangs, lost writes, or partial state in prod. | What happens when this dependency times out or returns 500? |
| "Smart one-liner nobody can read." | Readability / boring code | Future teammates misread it and introduce bugs. | Will a tired engineer understand this on the first pass? |
| "Errors swallowed with pass or empty catch." | Fail loudly / observability | Real bugs turn into mystery data corruption. | How will anyone know this broke tomorrow morning? |
| "Huge PR with 10 unrelated changes." | Small diffs / blast radius | Review stops catching real bugs; rollbacks hurt. | Which 200 lines can merge first on their own? |

## Core Craft Playbooks

### Simplicity, KISS, and YAGNI

Code is a liability, not an asset. Every line we merge has to be read, tested,
upgraded, and debugged for years.

*   **Real cost:** Extra flexibility built for "maybe someday" rarely matches
    what we actually need later, and gets in the way today.
*   **Tiny example:** Instead of building a plugin registry for one report
    format, write `generate_csv(rows)`. Add a branch the day a second format
    actually lands.

### Abstraction: Too Early vs Too Late

Duplication is cheaper than the wrong abstraction. A good abstraction hides
messy detail behind a small surface. A bad wrapper just adds another hop.

*   **Real cost:** Premature wrappers lock in the wrong shape. Once 3 callers
    depend on it, every new feature hacks around it with extra flags.
*   **Rule of Three:** Copy-paste once, feel mild pain the second time, and
    only extract a shared helper on the third real use case when the shared
    shape is obvious.

### Software Patterns Without Cargo-Culting

Patterns are names for fixes to recurring pain, not merit badges. Using a
Factory, Strategy, or Repository with one implementation adds ceremony without
solving a problem.

*   **Real cost:** Readers spend energy decoding the pattern instead of reading
    the 15 lines that do the work.
*   **Tiny example:** Skip `PaymentProcessorFactory` and `StripeStrategy` when
    you only have Stripe. Call a plain `charge_card()` function.

### Readability and Boring Code

Code gets read 10 times more than it gets written, often by someone who did
not write it and is fighting an incident. Boring, flat code wins.

*   **Real cost:** Clever nested comprehensions, hidden mutation, and vague
    names (`data`, `handle`, `process`) turn simple bugs into hour-long
    hunts.
*   **Tiny example:** Prefer 3 guard clauses (`if not user: return None`) over
    4 levels of nested `if/else`.

### Designing for Six-Month Evolution

Both extremes fail in 6 months: 20 pointless files scatter one simple flow,
while one 200-function file tangles unrelated jobs together.

*   **Real cost:** When HTTP parsing, SQL, retries, and business rules share
    one file, changing a rule breaks a route and makes isolated tests
    impossible.
*   **Rule of thumb:** Split by reason to change, not line count or habit. Keep
    transport/I/O, data access, and business rules separate. Usually 3 to 5
    clear files beat both 1 giant dump and 20 thin wrappers.

### Building a Decent System

Real engineering starts where the AI happy-path demo stops. Before shipping a
service or job, verify four basics:

1.  **Real numbers:** Know the expected QPS, payload size, and data volume.
    Design for 3x today's load, not imaginary web scale.
2.  **Failure modes:** Set timeouts, bound retries, and make writes idempotent
    where retries can happen. Decide whether a failed step should stop loudly
    or continue cleanly.
3.  **2 AM debuggability:** Log the key ID and error context at the failure
    boundary. Never swallow an exception silently.
4.  **Blast radius:** Keep changes small and reversible so a bad deploy affects
    one endpoint or job, not the whole system.

### Tool Selection Judgment

Pick the lightest tool that owns the job cleanly:

| Need | Right-Sized Tool | Avoid |
| :--- | :--- | :--- |
| Copy files, wrap 2 CLI calls, simple CI glue | 10-30 lines of Bash | A 20-file Python package with custom abstractions |
| Parsing JSON, branching logic, light HTTP calls | Single 50-150 line Python or Go script | A microservice or framework boilerplate |
| Long-running API serving real traffic | Existing service template with health checks and metrics | Hand-rolled queues, caches, or custom servers under 20 QPS |
| Scheduling, retries, secrets, auth | Existing platform feature (cron, CI, gateway) | Reimplementing infrastructure inside app code |

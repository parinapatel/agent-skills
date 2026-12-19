# Exec Comms and Decision Memos

When writing leadership one-pagers, status rollups, escalations, or decision
memos in Google Docs or email, optimize for zero-friction scanning. A TL,
manager, or director reading on a phone between meetings should grasp the Ask,
Status, Key Metrics, and Trade-Offs in under 60 seconds.

## 1. Structure of an Executive or TL Decision Memo

1.  **Top metadata block (3-4 lines max):** Author, Status (Draft / In Review /
    Approved), Last Updated, Reviewers / Approvers.
2.  **The Ask / Decision Needed at the top:** State the exact decision,
    sign-off, or resource needed and the deadline in 1-2 bold sentences directly
    below the title.
3.  **Summary or Current State (3-5 flat bullets or KPI table):** Replace
    narrative history with a compact table (`Metric / Milestone`, `Target`,
    `Current`, `Status` using `ON TRACK`, `AT RISK`, or `BLOCKED`).
4.  **Options Compared (2D table):** Present viable options side by side
    (`Option`, `How It Works`, `Pros`, `Cons / Risk`, `Engineering Cost`). Mark
    the chosen option explicitly with **`(Recommended)`** (not `(Proposed)` or
    `(Chosen)`).
5.  **Compact cells (<12-15 words per cell):** Keep every row 1-2 lines tall
    with zero `<br>` lists and zero narrative walls.
6.  **Stop when the ask and options are clear:** Never append a generic
    "Conclusion & Next Steps" or promotional closing paragraph.

## 2. Example: Decision Memo

````markdown
**Decision Needed by Oct 30:** Approve **Option A** (add a 2-week shadow stage
in us-central1 before global rollout), shifting GA from Nov 1 to Nov 15.

### Why We Need This

Last week's canary in staging caught a 12ms p99 latency regression on payloads
over 1MB (#123 / PROJ-456). We fixed the buffer copy in PR #987, but staging
traffic does not exercise multi-cluster failover. Running 2 weeks of dark
traffic in us-central1 verifies failover at production QPS before customer
traffic hits it.

### Options Compared

| Option | Schedule Impact | Risk | Recommendation |
| :--- | :--- | :--- | :--- |
| Option A: 2-week shadow in us-central1 | +2 weeks (GA Nov 15) | Low: catches failover bugs with zero user impact. | **(Recommended)** |
| Option B: Roll out directly to 1% prod | None (GA Nov 1) | High: failover bug pages oncall and drops customer RPCs. | Not recommended |
````

## 3. Clean Document Styling

When creating or styling executive docs (Google Docs, Notion, Confluence, or
Word):

*   Keep the source Markdown clean first (zero raw HTML tags, zero backticks in
    headings, zero decorative emojis in headings).
*   Use restrained, high-contrast visual hierarchy:
    *   **Top callout:** 1-cell table or callout block for Decision Needed /
        Executive Summary (`#F8F9FA` or `#E8F0FE` fill, `#1A73E8` border).
    *   **Table headers:** `#1A73E8` fill with white bold text and a pinned
        header row when the tool supports it.
    *   **Status pills:** `#E6F4EA` green for `ON TRACK` / `DONE`, `#FEF7E0`
        yellow for `AT RISK`, `#FCE8E6` red for `BLOCKED`.

# Inbox Zero Engine

**A deterministic, rules-first framework for taking a Gmail account from tens of thousands of inbox threads to inbox zero — and keeping it there with zero recurring cost.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made with Claude Code](https://img.shields.io/badge/built%20with-Claude%20Code-cc785c)](https://claude.com/claude-code)

Built and battle-tested on a real mailbox: **62,275 inbox threads → ~2,000** in a single autonomous session, with native Gmail filters handling every known sender permanently afterwards. Nothing deleted, everything reversible.

---

## The Problem

A personal Gmail account accumulates years of newsletters, bank alerts, property portals, shopping promos, and job-alert spam. The volume makes manual cleanup hopeless, and naive automation fails in predictable ways:

- **Per-message API processing doesn't scale.** Labeling and archiving 60,000 threads one API call at a time is tens of thousands of operations.
- **LLM-per-email classification is expensive and non-reproducible.** An agent deciding thread-by-thread burns tokens on decisions a one-line rule expresses better.
- **One-off cleanups decay.** Without a delivery-time enforcement layer, the inbox is noisy again in a month.

## The Insight

> **Classify senders, not threads.**

~90% of inbox noise comes from repeat senders. A small census sample (a few hundred threads across time windows) surfaces the sender population. One decision per sender then covers hundreds of threads — expressed as a rule, executed as a bulk action, and enforced forever by a native Gmail filter.

## Results (reference run)

| Metric | Before | After |
|---|---|---|
| Inbox threads | 62,275 | ~2,000 |
| Unread badge | 62k | ~1.2k (recent, kept-by-design) |
| Labels | 0 | 10 topical |
| Native filters | 0 | 12 (permanent auto-sort) |
| Recurring cost | — | **Zero** (filters run at delivery) |

## Architecture

One artifact — `rules.yaml` — drives three consumers:

```mermaid
flowchart LR
    M[Mailbox] -->|census sample| L[sender ledger]
    L --> R[rules.yaml<br/>single source of truth]
    R --> S[Bulk sweep<br/>backlog: label + read + archive]
    R --> F[mailFilters.xml<br/>import once, runs forever]
    R --> K[/sweep skill<br/>manual judgment pass/]
```

1. **Census** — sample the mailbox by time windows via API; aggregate by sender; detect replied-to senders (reply = human signal → never touch).
2. **Rules** — one YAML entry per sender/domain: target label, action (`archive` / `label-only` / `keep-inbox`), unsubscribe disposition, and evidence for why the rule exists.
3. **Bulk sweep** — per rule group, one Gmail *"Select all conversations that match this search"* action handles the entire backlog: thousands of threads per click instead of thousands of API calls.
4. **Filter generation** — the same rules compile to Gmail's filter-import XML. Import once; every future email from a known sender sorts itself at delivery time.
5. **Sweep skill** — a manual-trigger agent pass for whatever filters can't express: new senders, judgment calls, rule extension.

Full detail: [docs/architecture.md](docs/architecture.md)

## Safety Principles (non-negotiable)

- **Archive-only.** Nothing is ever deleted. Every swept thread is findable per sender (`from:example.com -in:inbox`) and restorable by re-adding INBOX.
- **Starred / important mail is never auto-archived.**
- **Humans are sacred.** Any sender the owner has replied to, and any individually-named correspondent, stays in the inbox untouched.
- **Recency guards.** Transactional senders (banks, cards, identity/government) archive only past an age threshold — recent alerts stay visible.
- **No scheduling.** The steady state is free (native filters); the agent pass runs only when invoked.

## Quickstart

1. Copy [`templates/rules.example.yaml`](templates/rules.example.yaml) → `rules.yaml` and adapt to your senders (run a census first — see architecture doc).
2. Create your labels (API or UI).
3. Sweep the backlog per rule group using Gmail search + *Select all conversations that match this search* → Mark as read → Archive. **Sort must be "Most recent"** — the select-all-matching banner does not appear under relevance sort.
4. Generate your filter XML from the rules (shape in [`templates/mailFilters.example.xml`](templates/mailFilters.example.xml)) and import via **Settings → Filters and Blocked Addresses → Import filters**.
5. Optional: wire the sweep skill for an agent-assisted judgment pass (works with any agent framework that can drive a browser and call the Gmail API/MCP).

## Automating the UI Leg

The bulk-sweep step can be driven by a browser-automation agent (the reference run used [Claude Code](https://claude.com/claude-code) with the Claude in Chrome extension). Gmail's web UI fights automation in specific, repeatable ways — dialog timing, viewport rescaling, stale accessibility refs. The complete field guide: [docs/browser-automation-lessons.md](docs/browser-automation-lessons.md).

## Repository Layout

```
├── README.md
├── docs/
│   ├── architecture.md               # components, data flow, capability constraints
│   ├── design-decisions.md           # decision log with alternatives + rationale
│   └── browser-automation-lessons.md # Gmail UI automation field guide
├── templates/
│   ├── rules.example.yaml            # rule schema with generic examples
│   └── mailFilters.example.xml       # Gmail filter-import XML shape
└── LICENSE
```

## Why "deterministic-first"?

If a rule can express the task, write the rule — not an agent prompt. The LLM's job here is bounded: propose rules from census evidence and judge the residual tail. Everything repeatable (sweeping, filtering, sorting) is done by Gmail's own machinery, which is free, instant, and doesn't hallucinate.

## License

[MIT](LICENSE)

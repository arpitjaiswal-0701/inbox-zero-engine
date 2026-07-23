# Architecture

## Design goal

Take a multi-year, ~60k-thread Gmail inbox to near-zero and keep it there, under hard constraints:

- **Archive-only** — no deletions, full reversibility.
- **Bounded LLM involvement** — agent judgment only where rules can't reach.
- **Zero recurring cost** — steady state must run without any agent or schedule.
- **Single source of truth** — one editable artifact drives every mechanism.

## Capability map (know your surfaces)

Three surfaces, each with different strengths. The architecture routes each job to the cheapest surface that can do it.

| Surface | Good at | Cannot do |
|---|---|---|
| Gmail API / MCP connector | Search, metadata sampling, label CRUD, per-thread label ops | Bulk ops, deletes (connector-dependent), filter creation |
| Gmail web UI (browser automation) | **Bulk everything** — select-all-matching → archive/read/label thousands per action; filter import | Reliable fine-grained menu interaction (see lessons doc) |
| Native Gmail filters | Free, instant, delivery-time enforcement forever | Age conditions (`older_than:` never matches future mail), judgment |

Routing consequence:

- **Census & verification → API** (compact, precise, no rendering).
- **Backlog mutation → UI bulk actions** (one action per sender group).
- **Future mail → filters** (zero-cost steady state).
- **Judgment → agent** (rule proposal, tail triage) — the only place tokens are spent.

## Components

### 1. Census

Sample `search_threads` across 3–4 time windows spanning the backlog period (e.g. now, −2mo, −5mo, −9mo), 50 threads per window, metadata only. Aggregate by sender domain. Separately sample `in:sent` — any recipient the owner has written to becomes a whitelist entry.

A 200-thread sample reliably surfaces every sender responsible for meaningful volume; the tail is handled later by iteration (sweep → resample → extend rules), which converges because each sweep removes matched mail from the inbox.

### 2. rules.yaml

```yaml
- match: "from:news.example-bank.com"   # Gmail query fragment
  label: Finance
  action: archive          # archive | label-only | keep-inbox
  only_older_than: 30d     # optional recency guard (sweep-time only)
  unsubscribe: candidate   # candidate | done | failed | never
  evidence: "34 threads in census, 0 replies"
```

Three consumers read this file. They never drift because none of them carry independent sender lists.

### 3. Bulk sweep engine (UI)

Per rule group (senders with identical action can be OR-merged into one query):

1. Open `https://mail.google.com/mail/u/0/#search/<urlencoded query>+in:inbox`
2. Ensure sort = **Most recent** — the *Select all conversations that match this search* affordance does not exist under "Most relevant" sort.
3. Select page → click *Select all conversations that match this search*.
4. Mark as read → confirm the **"Confirm bulk action"** dialog.
5. Re-select all matching (bulk actions clear selection) → Archive → confirm.

Gmail executes bulk actions **asynchronously server-side** ("We archived some conversations…"). Tens of thousands of threads take minutes; verify counts later, not immediately.

The coarse backstop — `in:inbox older_than:12m -is:starred` — clears everything old that no rule matched, in one action.

### 4. Filter compiler

Rules → Gmail filter-import XML (Atom feed, `apps:property` entries — see template). Mapping policy:

- Noise senders: `shouldArchive` + `shouldMarkAsRead` + label.
- Transactional/identity senders: **label only** — recent mail must stay visible; the sweep skill applies the age-guarded archive later.
- Age guards (`only_older_than`) are deliberately *not* compiled into filters — a filter matches mail at delivery, when it is 0 days old. Age-guarded rules live exclusively in the sweep engine.

Import via **Settings → Filters and Blocked Addresses → Import filters**. When automating: locate the `type="file"` input in the accessibility tree and inject the file directly — never click "Choose File" (native picker is invisible to the driver).

### 5. Sweep skill (agent pass, manual trigger)

Whatever filters can't express: re-run age-guarded rules, triage the residual tail (`search_threads in:inbox`, aggregate, propose new rules for any 3+-thread no-reply sender), regenerate/re-import filters when rules changed, work the unsubscribe queue. Contract mirrors the safety principles; no scheduling by design.

## Sequence (reference run)

```mermaid
sequenceDiagram
    participant A as Agent
    participant API as Gmail API
    participant UI as Gmail Web UI
    participant G as Gmail backend
    A->>API: census: sample windows + sent mail
    A->>A: draft rules.yaml (30 rules, 10 labels)
    A->>API: create labels
    loop per rule group (9 groups)
        A->>UI: search → select all matching → read + archive
        UI->>G: async bulk op (minutes)
    end
    A->>UI: coarse sweep older_than:12m -is:starred
    A->>A: compile rules → mailFilters.xml
    A->>UI: import filters (file input injection)
    A->>API: verify: residual inbox sample
    A->>A: round-2 rules from tail, repeat sweep
```

## Failure containment

- Every mutation is idempotent — re-running a sweep on already-swept mail is a no-op.
- Every action is reversible — archived mail is one label-add from restored; per-sender searches reconstruct any swept set.
- Misclicks in the UI leg are bounded by Gmail's own confirm dialogs on destructive-ish bulk paths, and by the archive-only contract (the worst realistic misclick archives something recoverable).

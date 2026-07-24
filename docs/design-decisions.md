# Design Decisions

Decision log from the reference build. Alternatives were genuinely considered; rationale recorded so future changes argue with the reasons, not the conclusions.

| # | Decision | Alternatives considered | Why |
|---|---|---|---|
| 1 | Sender-level classification (rules engine) | Per-thread LLM classification via agent fan-out | ~90% of noise is repeat senders; one rule covers hundreds of threads. Per-thread agents cost 10–50× tokens, are non-reproducible, and add nothing for bulk senders. |
| 2 | Backlog scope: 12 months detailed + one coarse older sweep | Full-history rules; recent-only | Effort-to-value. Old mail has near-zero retrieval value beyond search, which archive preserves. |
| 3 | Single `rules.yaml` with three consumers | Separate configs per mechanism | Sweep, filters, and skill can never drift; one edit propagates everywhere. |
| 4 | UI bulk actions for backlog mutation | Per-thread API calls | *Select all conversations that match this search* turns ~60k thread mutations into ~11 actions. API equivalent is tens of thousands of calls. |
| 5 | Native filters for steady state | Scheduled agent runs (daily/weekly) | Filters are free, instant, and run at delivery. A scheduled agent costs tokens forever and sorts mail late. Deterministic-first. |
| 6 | Age guards excluded from filters | Compile `older_than` into filter criteria | A filter evaluates mail at delivery when it is 0 days old — age conditions can never match. Age-guarded archiving belongs to the sweep pass. |
| 7 | Archive-only, never delete | Trash/delete for obvious junk | Reversibility converts an autonomous-mutation risk into a non-risk. Storage is cheap; trust is not. |
| 8 | Mark-read swept mail | Leave unread state untouched | Inbox zero includes the unread badge; archived-unread inflates search views and anxiety alike. |
| 9 | Whitelist from sent-mail census | Manual whitelist authoring | A reply is ground truth that a human relationship exists. Zero-effort, high-precision. |
| 10 | Transactional senders label-only in filters, age-guarded in sweeps | Auto-archive everything | Bank alerts, OTPs, and government identity mail have a freshness window where visibility matters. |
| 11 | Canary-then-release rollout for autonomous sweeps | All-at-once; per-batch human review | Retains full autonomy while ensuring a bad rule surfaces on one sender group, not forty. |
| 12 | No scheduling of the agent pass | Cron/scheduled sweeps | Steady state must be free. Manual trigger keeps the human in control of when tokens are spent. |
| 13 | Per-thread "swept" meta-label dropped for bulk sets | Meta-label on every touched thread | The label required the unreliable bulk Label-as menu (see lessons doc). Undo handle became per-sender searches — weaker but sufficient, and it unblocked the 1000× faster sweep path. Recorded as an accepted trade-off. |
| 14 | Category-classifier sweeps as the residual pass | Per-sender rules for the long tail; per-thread agent triage | After sender rules drain the head of the distribution, the tail is thousands of one-off senders. Gmail's own `category:promotions` / `category:updates` classifier is a free, pre-computed rule that covers almost all of it. Two searches (`in:inbox category:promotions -is:starred -from:<whitelisted…>` and `in:inbox category:updates older_than:30d -is:starred`) replaced what a multi-agent triage would have burned 5–10× the tokens on. Run category sweeps *first* in any future sweep — they now precede per-rule work in the reference skill. |

## Trade-offs accepted

- **Backlog topic labels are sparse.** Bulk-labeling the archived backlog required the flaky Label-as submenu, so most backlog mail is archived+read without a topic label. Future mail is fully labeled by filters. Retro-labeling is possible any time via per-sender searches.
- **Unsubscribes are decoupled.** Suppression (archive + filter) does not require unsubscribing. The unsubscribe queue is tracked in the rules file and worked opportunistically — it is redundancy, not a dependency.

# Gmail UI Automation — Field Guide

Hard-won lessons from driving Gmail's web UI with a browser-automation agent (screenshot + accessibility-tree + coordinate/ref clicking). Gmail is one of the most automation-hostile mainstream UIs; these patterns are the difference between a 10-minute sweep and an afternoon of misclicks.

## 1. "Select all conversations that match this search" requires Most-recent sort

The single most important affordance in this entire system — the banner link that extends a page selection to *every* matching conversation — **does not render when search sort is "Most relevant"**. Switch the sort dropdown to **Most recent** first. Without it you are limited to 50-thread pages.

## 2. Bulk-action confirm dialogs arrive late

Any action applied to an all-matching selection pops a **"Confirm bulk action"** dialog — but it can appear 1–3 seconds *after* the triggering click, and sometimes after your next click has already fired into empty space. Never chain `action → OK` blindly. Click, wait, screenshot, verify the dialog exists, then click OK at its observed position.

## 3. Bulk operations are asynchronous

"We archived some conversations. We'll do the same for any remaining conversations in a few minutes." — Gmail queues large mutations server-side. The list view refreshes lazily and lies to you in the meantime. Verify by re-running the search later, not by staring at the current render. Do not re-submit the action just because rows are still visible.

## 4. The viewport rescales between renders

Gmail re-rendered at different effective scales (1512, 1568, 1424, 1295, 1071, 974 px wide) within a single session — meaning **coordinates from the previous screenshot are routinely wrong**. Consequences:

- Never chain more than ~2 blind coordinate clicks.
- Re-screenshot and re-derive coordinates whenever the click target matters.
- Prefer accessibility-tree refs over coordinates for anything inside menus.

## 5. Accessibility refs go stale in seconds

Gmail re-renders its DOM aggressively; a ref harvested by one tool call is frequently invalid by the next. Pattern that works: `read_page` → click the ref **in the immediately following call** → if "element not found", re-read and retry once. Never cache refs across page mutations.

## 6. The Label-as submenu is unreliable in bulk mode

With an all-matching selection active, the More → "Label as" submenu frequently fails to open (click and hover both). Two workarounds:

- **Preferred:** don't label in bulk at all — create a **filter** with the label and let filter import / future delivery handle labeling. Filter creation with "apply to matching conversations" also retro-labels.
- Fallback: label page-by-page (50 at a time), where the submenu behaves.

## 7. Icon toolbars are stateful traps

The envelope icon toggles between *Mark as read* and *Mark as unread* depending on the selection's current state — clicking blind can un-read mail. The box-arrow icon next to it is *Move to Inbox* in search views (an easy misclick that re-inboxes archived mail). Verify icon semantics from the screenshot or the accessibility label before clicking.

## 8. Renderer freezes during heavy async work

Screenshot calls time out ("renderer may be frozen") while Gmail crunches a bulk op. This is normal, not fatal: wait 8–10 s and retry. Budget for it.

## 9. File inputs: inject, never click

For filter import, locate the `<input type="file">` in the accessibility tree and set the file directly with your driver's upload primitive. Clicking "Choose File" opens a native OS picker no CDP-based driver can see.

## 10. Search-driven navigation beats UI navigation

Every sweep step starts from a URL: `https://mail.google.com/mail/u/0/#search/<urlencoded query>`. Deep-linking the search skips all sidebar/menu interaction — the most fragile part of the UI. Brace syntax (`{from:a from:b}`) OR-merges senders into one query; `%7B %7D %3A %40 +` encode `{ } : @ space`.

## 11. Filters with `in:`/`label:`/date criteria are dead on arrival

Gmail warns and is right: a filter is evaluated against *incoming* mail, so `in:inbox`, `older_than:`, and similar criteria never match. Strip search-context tokens before creating filters from a search (the "Search" dropdown in the advanced-search panel must be **All Mail**, not Inbox).

## 12. The all-matching banner link may ignore synthetic clicks — page-loop is the dependable path

Even when the "Select all conversations that match this search" banner renders (lesson 1), the link itself can be unresponsive to synthetic clicks: in the reference build it accepted exactly one click across a whole session and silently ignored every later attempt — coordinates verified, ref verified, no error, no selection change. Do not burn attempts on it. The fallback that always works is the **page-loop**: select-page checkbox → action(s) → list auto-advances → repeat until "No messages matched your search". ~50 threads per cycle; a few thousand threads drain in ~30–50 cycles. Slower per thread, but zero-failure — and it composes with lesson 13 below: when an element goes unresponsive, route around it, don't debug it.

## 13. Two-strikes rule

Any UI element that rejects two properly-aimed interaction attempts is not going to yield to a third. Log it, route around it (different surface: API, filters, per-page fallback), and keep the run moving. Every rabbit hole in a long automation session costs more than the feature it chases.

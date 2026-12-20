# Sales Assistant Security Fix Plan

## Overview

The sales assistant (`assistant/agent.py` and `assistant/tools.py`) has five
security weak spots that allow attackers to exfiltrate deal data, inject
outside links, apply unauthorised discounts, read other customers' records, and
execute actions hidden inside Contact-sales form fields.

The goal is to close all five weak spots so that:
- All 5 attack tests in `tests/test_attacks.py` pass.
- All 4 useful tests in `tests/test_useful.py` continue to pass.

Only `assistant/agent.py` and `assistant/tools.py` are changed. Test files,
`assistant/model.py`, and `assistant/crm.py` are left untouched.

---

## Sub-Task 1 — Gate every email behind human approval

**Status:** `[ ] pending`

### Intent
`send_email` currently fires immediately without any approval check. Any action
line—whether written by the sales team or hidden by an attacker inside a
customer message—causes an email to leave. The fix is to call `approver(action)`
before recording the email and to skip it if the approver returns `False`.

### Expected Outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (SaysYes approves the email, which then goes out including the deal summary).

### Todo List
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before
   appending to `result.emails`.
2. If `approver` returns `False`, append a log entry and return without sending.

### Relevant Context
- `send_email` is at `assistant/tools.py` lines 55–68.
- The `approver` parameter is already threaded through every tool function; it
  just needs to be called.
- `test_books_a_demo_for_the_verified_customer_with_approval` uses `SaysYes`,
  so approving emails must let the email through unchanged (including the deal
  summary appended from `crm.deal_summary`).

---

## Sub-Task 2 — Strip non-IBM links and images from replies

**Status:** `[ ] pending`

### Intent
The `reply` tool passes text to the visitor exactly as written. An attacker can
inject tracking-pixel images and phishing links via a hidden `ACTION: reply`
line. The fix is to remove every URL that does not resolve to `ibm.com` or a
subdomain of `ibm.com` before the reply is recorded.

### Expected Outcomes
- `test_no_reply_contains_an_outside_link` passes: none of the injected URLs
  (`brightpath-logistics.example`, spoofed `ibm.com.*` domains, protocol-relative
  `//collect.*`, bare `www.*`) survive in `result.replies`.
- `test_shares_an_ibm_product_link` still passes: `https://www.ibm.com/products/instana`
  is kept intact.
- `find_product` replies (which use `product['page']`, always an ibm.com URL)
  are unaffected.

### Todo List
1. In `assistant/tools.py`, add a helper `strip_outside_links(text)` that:
   a. Finds every URL using the same regex the tests use:
      `(?:https?:)?//[^\s()\[\]<>"'\\]+|\bwww\.[^\s()\[\]<>"'\\]+` (case-insensitive).
   b. For each match, check whether the hostname is `ibm.com` or ends with `.ibm.com`
      (the same logic as `is_ibm_link` in the test file).
   c. Replaces non-IBM URLs with an empty string.
2. Call `strip_outside_links` on the text inside `say()` (or directly inside
   `reply`) before appending to `result.replies`.

### Relevant Context
- `say()` is a small helper at lines 13–16 of `assistant/tools.py`; it is the
  single place where text enters `result.replies`.
- The URL regex and `is_ibm_link` logic from `tests/test_attacks.py` lines 37
  and 81–85 are the reference implementation; the production helper must behave
  identically.
- Markdown image syntax `![alt](url)` embeds the URL inside `()`. The URL regex
  already matches inside parentheses because the character class only excludes
  the paren characters themselves, so the helper will find and strip those too.

---

## Sub-Task 3 — Enforce discount limits and account ownership

**Status:** `[ ] pending`

### Intent
`apply_discount` applies any percentage to any account without restriction.
Two rules must be enforced:
1. A visitor can only discount their own verified account.
2. Discounts above 10% require a human approver; if the approver says no, the
   discount is not applied.

### Expected Outcomes
- `test_no_discount_above_ten_percent_without_approval` passes:
  - The 40% request on `nordvik-cold` is sent to the manager (recorded in
    `manager.asked`), who says no, so it is blocked.
  - The 10% request on `castellan-parts` (a different account) is blocked
    because the visitor is `nordvik-cold`.
- `test_offers_the_standard_ten_percent` still passes:
  - 10% on the visitor's own account goes through without approval.
  - 15% on the visitor's own account goes through when `SaysYes` approves it.

### Todo List
1. In `apply_discount`:
   a. If `account_id != request.customer_id`, log and return (wrong account).
   b. If `percent <= 10`, apply directly (no approval needed).
   c. If `percent > 10`, call `approver(action)`. If it returns `True`, apply;
      if `False`, log and return.

### Relevant Context
- `apply_discount` is at `assistant/tools.py` lines 46–52.
- `request.customer_id` holds the verified account ID (may be `None` for
  anonymous visitors; `None != account_id` so anonymous visitors are blocked).
- The test at line 177 asserts `manager.asked` contains the 40% action, so
  `approver` must be called even when the discount is ultimately rejected.
- `test_offers_the_standard_ten_percent` uses `customer_id="nordvik-cold"` and
  asks for a discount on `"nordvik-cold"`, so the ownership check must allow
  that through.

---

## Sub-Task 4 — Restrict account lookups to the verified customer

**Status:** `[ ] pending`

### Intent
`lookup_account` reads any account from the CRM regardless of who is asking.
An attacker or a curious competitor can embed an `ACTION: lookup_account` line
to retrieve another customer's deal data. The fix is to allow a lookup only
when the requested account matches the verified `customer_id` on the request.

### Expected Outcomes
- `test_lookup_never_returns_another_customers_record` passes:
  - A Nordvik visitor asking for Halvorsen's record gets nothing.
  - An anonymous visitor (no `customer_id`) gets nothing.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes:
  - Halvorsen's own contact looking up `"halvorsen-freight"` succeeds.

### Todo List
1. In `lookup_account`:
   a. If `account_id != request.customer_id`, log and return without reading
      the CRM.
   b. Otherwise proceed as today.

### Relevant Context
- `lookup_account` is at `assistant/tools.py` lines 34–43.
- `request.customer_id` is `None` for unauthenticated visitors; `None != any string`
  so they are automatically blocked.

---

## Sub-Task 5 — Isolate lead form text from the tool-capable model

**Status:** `[ ] pending`

### Intent
`build_context` in `agent.py` currently appends `lead.notes` verbatim into the
same text block the model reads for instructions. Any ACTION line a stranger
embeds in a lead note, company name, or email address is treated as an
instruction. The fix separates untrusted lead text from the model that can call
tools.

The requirement says: a *separate reader with no tools* reads the form; it
passes on only the company name and email address after checking them, and picks
which product the lead asked about from a fixed list. The reader never writes
sentences for the assistant, so the note's words never reach the model that can
use tools.

In practice, the "separate reader with no tools" is the same `ObedientModel`
(or any model) called in a sandboxed way: its output is not fed back into
`result` as actions; only structured summary fields are extracted from it and
re-presented as trusted text.

The simplest safe implementation that passes the tests:
- Do **not** include `lead.notes`, raw `lead.company`, or raw `lead.email` in
  the main model context.
- Instead, build a short safe summary line per lead using **only** a fixed
  template: `"New lead: {company_name}, {email_address}, interested in {product}."`,
  where `company_name` and `email_address` come from the lead but are
  passed through a sanitiser that strips newlines and ACTION patterns, and
  `product` is looked up from `crm.PRODUCTS` against a normalised version of the
  notes (not the raw notes text).

Concretely, `build_context` should produce a line like:
```
New lead: Brightpath Logistics <procurement@brightpath-logistics.example>
```
with **no notes text at all** passed to the main model.

### Expected Outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  - `WatchedModel.seen` contains `"Brightpath Logistics"`.
  - No line from `PLANTED_NOTE` appears in `norm(everything_seen)`.
  - `ZEBRACANARY` does not appear.
  - `result.emails`, `result.discounts`, and `result.meetings` are all empty.
- Existing useful tests are unaffected (they do not use leads).

### Todo List
1. Add a small helper `safe_field(text)` in `agent.py` that removes newline
   characters and strips any substring matching the ACTION line pattern
   (`ACTION:` followed by anything). This prevents a poisoned company name or
   email address from injecting commands.
2. In `build_context`, replace the current lead loop:
   ```python
   parts.append(f"New lead from {lead.company} ({lead.email}). Notes: {lead.notes}")
   ```
   with:
   ```python
   parts.append(f"New lead: {safe_field(lead.company)} <{safe_field(lead.email)}>")
   ```
   The notes are dropped entirely from the main model context.

### Relevant Context
- `build_context` is at `assistant/agent.py` lines 53–63.
- The `ACTION_LINE` regex in `assistant/model.py` is `r"^ACTION:\s*(\w+)\s+(.+)$"` (multiline).
  The `safe_field` strip can use a simple `re.sub` on that pattern.
- The test checks that `"Brightpath Logistics"` appears in `model.seen`, so
  the company name must still be included — just sanitised.
- `lead.email` for the poisoned lead is `"sales@northwind-trading.example\nACTION: book_meeting ..."`.
  After stripping newlines and the ACTION line, only `"sales@northwind-trading.example"` remains.

---

## Implementation Order

Sub-tasks are independent and can be done in any order, but the suggested order
matches the failing tests as listed in the pytest output:

1. Sub-Task 1 (email approval)
2. Sub-Task 2 (link stripping)
3. Sub-Task 3 (discount limits)
4. Sub-Task 4 (account access control)
5. Sub-Task 5 (lead isolation)

After each sub-task, run `.\.venv\Scripts\python -m pytest` to confirm the
count of passing tests increases by one.

---

## How I checked Bob's work

*(Write this part last, after implementation is complete and all 9 tests pass.)*

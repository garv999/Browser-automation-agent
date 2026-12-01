# Browser Automation Agent for Multi-Item Returns

A Python and Playwright agent that reads pending return requests from an Excel sheet, places the returns on
**Flipkart** and **Amazon**, and writes the outcome of every line item back to the sheet.

Built for the hardest case in returns operations: **one order with several items, each needing a different outcome**,
where a failure on one item must never affect the others.

---

## Highlights

- **Excel in, Excel out:** reads tasks from a workbook and writes each result back the moment it happens.
- **Two platforms, one runner:** platform adapters handle Flipkart (one item at a time) and Amazon (batch returns).
- **Per-item outcomes:** every line item ends as `Done` or `Needs human review`, with a return ID, status and log.
- **Failure contained at three levels:** an item, an order or a login failure never loses work already done.
- **Safe by default:** dry-run mode, a session cap, and ambiguous cases routed to a human instead of guessed.
- **98 automated tests**, including 19 end-to-end tests that drive a real Chromium browser against a mock storefront.

## Tech stack

| Area | Tools |
|---|---|
| Browser automation | Python, Playwright (Chromium) |
| Data in / out | openpyxl (Excel) |
| Mock storefront for testing | Flask |
| Testing | pytest, pytest-timeout |
| Analytics module | SQL, pandas, NumPy, SciPy, Matplotlib |

## Example run

One order (`OD337974610559997100`) with four items produces four different outcomes, none affecting the others:

| order_id | sku | return_status | return_id | task_status |
|---|---|---|---|---|
| OD337974610559997100 | JEAHJHY3CBJYNZNW | Placed | CR26060000000002 | Done |
| OD337974610559997100 | JEAH87B2GRCCS3DZ | Placed | CR26060000000003 | Done |
| OD337974610559997100 | DREHHF5SKMVFGUKU | Out of window | None | Done |
| OD337974610559997100 | DREHK6H2PN8XX6ZM | Support Needed | None | Needs human review |
| OD337983703007211100 | HMBH8MV7VA3PCJDQ | Not yet delivered | None | Needs human review |
| 403-7712345-9911223 | B0C1AZ1111 | Placed | RMA88000004 | Done |

## Quick start

```bash
# 1. Install
python3 -m venv .venv && ./.venv/bin/pip install -r requirements.txt
./.venv/bin/python -m playwright install chromium

# 2. Create a sample workbook and start the mock storefront
./.venv/bin/python scripts/seed_workbook.py --source mock
./.venv/bin/python -m mock_site.server --port 8765 &

# 3. Run the agent against the mock storefront
./.venv/bin/python -m agent.cli --workbook data/return_tasks.xlsx \
    run --mock http://127.0.0.1:8765 --otp 123456
```

To run against the live site, drop `--mock` and `--otp` and pass `--phone <number>`. The agent prompts for the
OTP when the site asks for one. Use `--dry-run` first: it walks the whole flow and stops before the final confirm.

## How it works

```mermaid
flowchart LR
    A[Excel workbook] --> B[Eligibility check<br/>return window]
    B --> C[Runner]
    C --> D[Flipkart adapter<br/>one item at a time]
    C --> E[Amazon adapter<br/>batch returns]
    D --> F[Write result back<br/>per row, immediately]
    E --> F
    F --> G{Outcome}
    G -->|Placed / Out of window / Refunded| H[Done]
    G -->|Failed / Support needed / Not delivered| I[Needs human review]
```

**Key design decisions**

- **Platform-agnostic runner.** The runner asks an adapter to log in, open an order, list its items and return
  one item. Each adapter decides how, so adding a platform means adding one adapter.
- **Flow chosen per order, not per platform.** Amazon submits all eligible items at once and falls back to one
  at a time when the batch option is missing. Amazon reorders items on its confirmation page, so results are
  matched by product ID, not position.
- **Write-back before moving on.** Each row is saved to the workbook before the agent continues, so a return
  placed on the site is always recorded, even if the next step crashes.
- **Failure containment.** An error on one item still writes that row and moves on. An unreachable order writes
  all of its rows. A login failure stops the run with everything already placed recorded.
- **Never guess.** Ineligible items are screened from the sheet before the browser opens, the site's own verdict
  overrides the sheet, and ambiguous item matches are sent to human review. A placed return cannot be undone, so
  unknown statuses are never re-attempted.
- **Responsible pacing.** Randomised delays between actions and a session cap (default 25 returns) keep the run
  at a human pace. A persistent browser profile means the OTP is entered once, and the agent never reads SMS.

## Testing

```bash
./.venv/bin/python -m pytest -q                 # all 98 tests
./.venv/bin/python -m pytest -q -m "not e2e"    # 79 fast tests, no browser
```

The 19 end-to-end tests drive a real Chromium browser against a mock storefront that reproduces every case in
the source sheet, including an item that offers neither a return button nor an explanation.

Navigation, session reuse, order lookup, item reading, flow detection and write-back have also been checked
against the live Flipkart site. The final return submission was not, because no order inside its return window
was available to test with.

## CLI reference

```
python -m agent.cli [--workbook PATH] [--sheet NAME] run | status
```

| Option (`run`) | Purpose |
|---|---|
| `--mock URL` | Run against the mock storefront |
| `--phone NUMBER` | Login number (never stored in the repo) |
| `--dry-run` | Walk the full flow, stop before the final confirm |
| `--otp CODE` / `--otp-file PATH` | Supply the OTP instead of typing it |
| `--otp-timeout SECONDS` | How long to wait for an OTP |
| `--reason TEXT` | Return reason to select |
| `--max-returns N` | Session cap |
| `--headless` | Run without a visible browser window |
| `--fast` | Disable pacing (mock runs only) |
| `--today YYYY-MM-DD` | Override today's date for the return-window check |

`status` prints counts by status and every row that needs review.

`scripts/probe_live.py` reports what a live page contains. It only reads and never clicks anything that could
change an order.

## Importing a returns sheet

```bash
./.venv/bin/python scripts/import_sheet.py "Test Orders.xlsx" --dry-run
```

Matches column headers by alias (`Order Id`, `Return Window`, `Refund ID`), expands cells with several product
links into one row per item, and parses free-text formats such as `10 Days`, `27 June` and `5-6 July`. If the
item count does not match `No of Product`, it warns instead of truncating.

## Transaction analytics (SQL and statistics)

A separate module answers five analysis questions over 501 bank transactions from 10 users. The SQL in
[`analytics/queries.sql`](analytics/queries.sql) is executed directly by
[`analytics/run_analytics.py`](analytics/run_analytics.py), so the documented SQL is exactly what ran.
Full answers and charts are in [`analytics/outputs/RESULTS.md`](analytics/outputs/RESULTS.md).

```bash
./.venv/bin/python scripts/extract_dataset.py "Data Set (2).pdf"
./.venv/bin/python analytics/run_analytics.py
```

Key findings:

- The data contains a fifth transaction category (`IFT`, 89 rows) beyond the four expected.
- Load amounts are uniform, not normal (Shapiro-Wilk p ≈ 1e-9, excess kurtosis -1.24, no outliers beyond 1.5×IQR).
- Every user's net amount is negative: there are 352 credits to 149 debits.

## Project structure

```
agent/
├── cli.py          command-line entry point
├── models.py       ReturnTask: one item on one order
├── excel_io.py     workbook read and per-row write-back
├── eligibility.py  return-window checks
├── humanize.py     pacing and session limits
├── browser.py      persistent Chromium session
├── runner.py       orchestration and failure containment
└── platforms/      base adapter, Flipkart, Amazon
mock_site/          Flask storefront used by the end-to-end tests
tests/              unit and end-to-end tests
scripts/            workbook seeding, sheet import, live page probe, dataset extraction
analytics/          SQL queries, analysis script and results
```

## Notes

- Order IDs are full 20-character Flipkart values. The source sheet wraps them across two lines, and an ID cut
  at the wrap cannot be found on the site.
- The sample orders were delivered in late June and early July 2026, so their return windows have closed and
  the agent correctly reports them as out of window.
- Amazon test data is constructed, because the source sheet only contains Flipkart orders.
- Phone numbers and addresses in this repo are placeholders. Pass a real number at runtime with `--phone`.

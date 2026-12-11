# Data sources: choosing and connecting (from 0.11.18)

Strategy Lab ships with no market data and subscribes you to nothing. You obtain data under your own rights and connect it in **Settings → Data → Add data**. You connect once; updates run on their own. Every source goes through the same steps: one format, de-duplication, price adjustment, quality checks, quarantine of anomalies and versioning.

One source is enough; several are fine. You never need to buy anything for this software.

## Which one first?

| Your situation | Suggestion |
|---|---|
| Starting out, free A-share daily research | **TDX public data** (built-in download): A-share daily bars, dividends and splits, share capital and 4 indexes, updated daily |
| You already have a Tushare account | The **Tushare quick template** with your own token. What you can get depends on your account's points and permissions. It adds financials, share capital, delisting dates and more that TDX lacks |
| You prefer open-source AKShare | Run **AKTools** on this computer, then use the AKShare template. Best as a supplementary source; reliability varies with the endpoint and the network |
| Another vendor's API, or an in-house database | **Custom API**, **database file (SQLite)** or **folder (CSV / Parquet)**, see section 4 |

**A free tool does not mean free data.** AKShare, AKTools and the TDX client are free tools; the data they fetch belong to the original sites or vendors. Use them under those terms, for your own research only. **Never pass your token, your account rights or downloaded data to anyone else.**

## 1. TDX public data

1. Settings → Data → Add data → quick template "TDX public data" (access switches to built-in download).
2. Choose where history starts (default: the last 150 days; or the earliest available).
3. Tick the usage note and press Connect. The first download is about 550 MB, then about 3 MB per trading day.

**Limits:**
- Industry is empty; the Beijing exchange and B shares are not imported.
- Corporate-action availability is inferred, not the announcement time.
- Renames are recorded from when they became known.
- Disappearing from the list or carrying a delisting mark is not enough to record a delisting: traceable evidence is required (the exchange's delisting mark together with the removal record).

## 2. Tushare (your own token)

1. Choose the **Tushare** template. Address, method and datasets are filled in, and you can edit them.
2. Paste the token from your tushare.pro profile into "Your own key or token". It is stored only in this computer's Keychain, never in files or backups.
3. Press **Test connection and permissions**. Each dataset is asked once, and you see one of four results:

   | Result | Meaning |
   |---|---|
   | Available | Data came back (row count shown) |
   | Reachable, no data yet | The service answered, but there is no data for that date or report period yet |
   | Your account lacks this permission | Tushare's own message is shown (e.g. not enough points) |
   | Failed | The request went wrong; the reason is shown |

4. Tick the data to connect. Default datasets:

   | Dataset | Written as |
   |---|---|
   | Trading calendar | Trading calendar |
   | Stock lists (listed / delisted / suspended) | Securities: names, industries, listing and delisting dates |
   | Daily bars | Unadjusted bars; volume converted to shares, amount to yuan |
   | Adjustment factors | Adjustment factors, aligned to the basis already published |
   | Total and float shares | Share capital; market value and turnover are computed from it |
   | Income statement | Net profit and revenue: consolidated statement only (cumulative, report_type=1), first publication date, trailing four quarters |
   | Balance sheet | Equity: consolidated statement only, first publication date |

5. Choose the history start, describe your rights (e.g. "my own Tushare account, personal research only"), choose primary or supplementary, and press Connect.

The test shows a result for each dataset. When you select Connect, Tushare may reject the token or deny access to every selected dataset. Correct the token or change the selection in the same form and try again. You can save a source with partial access. “Awaiting provider verification” means access is still unconfirmed. After reopening the app, check the latest download, completed import and coverage date on the source card. Earlier imports remain available after a later download fails.

**Tushare data this version cannot use yet** (listed under "not supported yet" on the test page): index members and weights, margin trading, money flow, northbound flows, Shenwan industry members, minute bars and analyst reports. The lab has no table or research use for them yet, so they are not downloaded.

**Notes:**
- The income and balance-sheet datasets use Tushare's `*_vip` endpoints (whole market per report period), which need the corresponding points; without them, the test says so.
- Only first-published financial figures are used, so later restatements never leak into earlier decisions.
- Without the prior year, no trailing value is computed and nothing is filled with zero.
- Two different figures for the same period announced the same day: only Tushare's own correction mark (update_flag) decides; otherwise that item is left empty and listed in the source record, never picked by arrival order.
- When an answer is incomplete (the service says there are more records), the template fetches page after page; a dataset without paging that meets this reports an error instead of treating one page as everything.

## 3. AKShare (through AKTools)

1. Install and run AKTools (AKShare's own HTTP service; follow its official instructions). The default address is `http://127.0.0.1:8080/api/public/`.
2. Choose the **AKShare (through a local AKTools service)** template and press "Test connection and permissions".
3. There are only two default datasets:
   - the trading calendar;
   - today's A-share quotes: a snapshot taken after the close, which cannot fill history.
4. Its default role is supplementary: it fills only what the primary lacks and records any differences. It needs securities from a primary source.

**When AKShare is unavailable:**
- Only the data that depend on it stop at their last good date; other sources and strategies continue.
- Typical causes are: AKTools not running, the local network, the source site rate-limiting or changing, or the day's data not published yet. They are shown separately in the test results and the source details.

## 4. Other APIs, databases and files

- **Custom API:**
  - Works for any service that returns CSV, JSON tables (fields + items) or JSON record lists per trading day, per report period or as a whole table.
  - Enter the address and authentication (header, URL parameter or body field).
  - Under "Advanced: edit the datasets directly", write each dataset's request, field mapping, unit conversion and schedule.
  - After a test you can press "AI: suggest a field mapping": the model reads the sample answer and proposes a mapping, the program applies it to the sample and checks it, and nothing is used until you confirm.
- **Database file (SQLite):** choose the file and map its tables to the standard data as prompted.
- **Folder:** put CSV or Parquet files whose names start with the table name, e.g. `bars_20261130.csv`. See DATA_CONTRACT.md.
- **Not supported:** vendors that need their own client or SDK and offer no HTTP API (some terminals, for example) have no built-in adapter, and the screen never claims otherwise. Export files with their tools first, then connect the folder.

## 5. Several sources at once

- **Primary:** its data are the published facts. Its own later changes follow the revision rules: you can keep the old values until you confirm.
- **Supplementary:** fills only securities, days or fields the primary lacks. Where both have the same row and disagree, nothing is merged; the source record lists the differences for you to judge.
- **Arrival order does not matter:** a value a supplement filled first is replaced by the primary's value when that arrives (with the primary's own time, as if it had come first); both orders end with the same effective data. Older versions keep what they showed.
- **Empty, withdrawn and zero are kept apart:** a value a source did not give (empty) never erases a known one; a value found untrustworthy (e.g. two different financial figures announced the same day) is explicitly withdrawn, so later research cannot read it while decisions made earlier still see what they saw; zero is a real value.
- **Adjustment bases are never mixed:** each stock keeps one factor basis. Another source's factors are checked against the published ones on the days both cover:
  - a constant ratio is converted onto the published basis;
  - a ratio that changes between shared days, or contradicts the ratio established before, splices nothing from that source for that stock: the evidence is listed and the rows are held; only once you accept them as that source's corrections do the revision rules apply;
  - factors that cannot be checked are not spliced on, and you get a notice;
  - a factor step no corporate action explains quarantines only that stock.
- **Security attributes field by field:** a supplementary source never replaces a name, industry or delisting date the primary already has; it only fills empty fields, and disagreements are listed in the source record.
- **Supplement first, primary later** works the same way: the later primary continues the published basis; a conflicting row keeps the old value until you confirm.
- **You choose the primary:** switch "primary / supplementary" in the source details at any time. Several sources may be primary - one for prices, another for financials - without affecting each other.
- **No pick between equals:** when two primary sources give different values for the same row, that row is unusable (prices and factors are quarantined, financial and share figures withdrawn) until they agree or you change a source's role; never decided by arrival order or a default choice. Two supplements that disagree on a row the primary lacks are treated the same way; where the primary has the row, the primary decides.
- **A withdrawal covers only its own data:** a source withdrawing a value withdraws only its own offer; a valid value from another source of the same priority stays in use. Only when every top-priority source has withdrawn is the row unusable, and a supplement does not stand in for a withdrawn value.
- **Held, not dropped:** factors whose conversion cannot be established yet are held per source; when that source later delivers a shared day, the held dates are converted and added automatically.
- **Released after correction:** a quarantined stock is re-checked when its factors are corrected and released once nothing jumps; the price-jump flags it caused are re-checked too.
- **Disputed or withdrawn data reach no feature:** prices, factors, dividends and bonus issues, share capital and financials are decided usable or not when they are published, by one rule; a disputed dividend is not booked, the benchmark shows a gap that day, research and factors cannot read it.
- **Corporate actions learnt late or corrected:** dividends and bonus shares are due on the holdings at the ex-date; the difference between what is due and what was booked is booked once, on the first session that can know it; a rerun books nothing twice, and earlier simulated sessions are not rewritten.
- **One source failing:** affects only the data that depend on it; other sources, stocks and strategies continue.

## 6. Automatic updates and failures

- Each dataset and each trading day or report period keeps its own record; only failures since its last success count.
- After a failure it waits 30 minutes, 1 hour, 2 hours ... at most a day, and never stops for good; a missing permission or key is checked once a day straight away and resumes by itself once granted.
- Waiting items do not use the per-round download slots, and datasets take turns: one failing dataset or source never holds back the others.
- A missing permission or key belongs to the whole dataset: the dataset waits as a whole and asks again once a day for a single day or period, not once for each.
- Paging follows the number of rows the service actually returns, and a record repeated across pages counts once; if the service says there is more but returns nothing, the download is incomplete and retried later, and the previous complete data stay.
- A day the source later corrects is passed on as that source's revision (applied or held for you according to your revision setting), never treated as "no change".
- One notice per dataset that keeps failing, saying whether it is a permission, a missing key or a temporary failure.
- These records are kept in the workspace and survive a restart.

## 7. Where your key goes

- Your key is sent only to the service address you confirmed (same scheme, host and port). A dataset cannot point elsewhere, and a request carrying the key does not follow a redirect to another address.
- After you change the address or the authentication, "Test connection" no longer uses the saved key; enter it again.
- Error messages and test samples have your key, and anything shaped like a key, e-mail address or phone number, removed before display.
- "AI: suggest a field mapping" first tells you how many sample records go to which model service, and sends only after you confirm; never the key or the address.

## 8. When data became available

- A vendor's own time is used when it gives one; financials use the first announcement date; otherwise a rule (factors before the open, everything else after the close).
- For history, a rule-based time assumes the vendor published it then; each download record says which kind was used and when this lab first actually received the rows.

Expected delivery time controls lateness alerts. TDX checks hourly. During the initial sync, you can follow the current file or import stage and configure your model.

## What is new in 0.11.21

- **Custom Market-Data Directory & External Disk Safety**: Choose any local or external disk folder in Settings → Data and Storage with per-file SHA-256 verified migration. If an external disk is disconnected, Strategy Lab pauses data reads/writes with a clear notice and never silently creates a second copy on the system disk.
- **Built-in Signed Update Channel**: Click Check for Updates in Settings → Updates and Feedback without entering a manual channel URL. Pre-update backup, RSA signature + SHA-256 verification, and automatic rollback protect your strategies, ledger, and research records.
- **Multi-Source Status & Simpler Setup**: The manual data-rights text box is removed (read-only compliance notice retained). Connected sources display queued, downloading, importing, and latest session status clearly, with role switching between primary and supplement.
- **Ranking Coverage & Background Shutdown**: Market-wide strategies defer rebalancing when a data gap could alter ranking unless you explicitly confirm the available-quote scope on the confirmation card. Use Settings → Runtime and backups → Shut down to stop background tasks cleanly.

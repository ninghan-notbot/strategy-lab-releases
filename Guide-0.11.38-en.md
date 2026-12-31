> **0.11.38 Release Notes (R40b2 Statistical Rigor, Multi-Cycle Research Memory & Director Speed)**:
> - **Qlib HAC Significance & Unbiased Multi-Batch Pooling**: Adds Bartlett-kernel **Newey-West HAC `t`-statistics** (`lag = h - 1`) and effective sample days `n_eff` to account for overlapping forward-return autocorrelation, using HAC `t` as the primary `assess_study` gate while keeping unadjusted `t` clearly labeled. Multi-batch mode evaluates all 45 static DSL-mapped candidates across all batches (eliminating top-15 winner truncation bias), distributes 0-row pre-window delisted stocks evenly, and discloses per-batch vs unified model scope on the Evolution Qlib card.
> - **Multi-Cycle Autonomous Research Closure**: Persists reasoned pauses (`decision_note` / `next_plan` when `tasks: []`) into `lab_research_memory` for the next cycle, and attaches `retest_eligible` / `sessions_since` to `insufficient` conclusions while keeping duplicate/falsified guards strict.
> - **Director Speed & UX Fixes**: Drops the 16 KB `task_format()` block on pure analytical Q&A (slimming the system prompt from ~`18.8K` to ~`8.0K` chars); returns complete cross-batch `status_counts` with compact previews in a single `legacy_archives` call; tightens conclusion-first wording; refreshes the model/budget status pill immediately after each reply; fixes mixed `Peak start` labels in Chinese UI (`峰 期初`).
> - **Platform Scope**: Apple silicon macOS invite prerelease only. Windows x64 remains gated pending original failure-machine acceptance and is not publicly released.

> **0.11.37 Release Notes (R40b Director Full Connectivity, Qlib Zero-Leakage 3-Way Split & Autonomous Research Loop)**: Under *"One product, equal core capabilities, distinct licensing, independent research assets, personalized autonomous evolution,"* both Personal and General Invite editions upgrade together:
> - **Investment Director Upgrade**: Supports simultaneous multi-strategy comparisons and follow-ups; adds full-history fill querying (`query_fills`) with exit/stop-loss rules resolved strictly against the frozen strategy version active at trade time (no more last-10 truncation or false "no stop-loss" claims); reads live `QLIB-STUDY`, `D-EARLY-RISK`, autonomous schedule, and lab-native research memory with explicit separation from read-only legacy archives; adds secret-free `system_status` inspection; fixes consultation-mode short-circuits and enforces `_NO_CREATE` centrally across all mutating proposals.
> - **Director & Home UX**: Adds a compact model & budget status pill and a live elapsed-time thinking indicator (with clean timer teardown), plus narrow-window comparison chart x-axis tick thinning.
> - **Qlib Zero-Leakage & Adaptive Multi-Batch Planning**: Upgrades to chronological `train / valid / test` splitting with full `h`-session embargo gaps, train-only `RobustZScoreNorm` fitting, and raw training-only feature screening (test set used strictly for post-selection OOS diagnostics); `plan()` auto-switches to balanced sequential batches covering the full A-share universe within 16 GB RAM while disclosing stocks dropped for having no bars in the window; monthly cadence defaults to `qlib_every=20` sessions.
> - **Autonomous Research Bridge**: `weak_oos` queues zero follow-up tasks; `feature_lead_oos` queues at most one bounded `VP-IC-1` independent verification task with duplicate/falsified guards intact and zero auto-promotion or mutation of frozen strategies. Evolution adds a 6-question Qlib result card.
> - **Platform Scope**: Apple silicon macOS invite prerelease only. Windows x64 remains gated pending original failure-machine acceptance and is not publicly released.

> **0.11.36 Release Notes (R40 Autonomous Research, Qlib ML & Strategy Evolution)**: Establishes our permanent product principle — *"One product, equal core capabilities, distinct licensing, independent research assets, personalized autonomous evolution."* Personal and General Invite editions share the same core engine:
> - **Optional Qlib ML Extension Pack (GUI One-Click Install)**: Official signed slim pack (`qlib 0.9.7` + `Alpha158` + `LightGBM`, ~`84.5 MiB` compressed for Apple silicon macOS). Install, pause, uninstall, or run a one-off study from **Settings → Running & backups** with zero Python/CLI required. Runs on your external `data_dir` with `DATA_DIR_OFFLINE` fail-closed protection and 16 GB RAM admission guard.
> - **Three-Tier Data Quality & Independent Validation**: Distinguishes trusted complete, exploratory data-limited, and blocked tiers so high-coverage (≥90%) real A-share forward validation reaches `independently_checked` while keeping strict ranking gates and zero future-bar leakage.
> - **Research Phase Separation & Safe Delayed Recovery**: Template and AI-model research phases are consumed independently. Budget limits or transient outages retry safely on the original window without duplicate template tasks; `timeout_unbounded` and uncertain charges fail closed with no automatic retry.
> - **Legacy Budget Receipt Compatibility & Auto Mode**: Updating monthly spend limits or switching to Auto mode (preserving 40/hr and 300/day runaway caps) keeps historical spend and immutable receipt identity intact.
> - **Early Risk Diagnosis & Cross-Strategy Research Memory**: Adds deterministic, zero-model `D-EARLY-RISK` (never consumes the formal 20-day Learning window or masks formal diagnostics) and lab-native research memory so users without legacy archives still accumulate and reuse experience across strategies.
> - **UX & Security Hardening**: Surfaces `session_total` volume-cap lookahead warnings, hardens `/strategies/start`, clarifies ambiguous Chinese `"过滤"` direction, fixes read-only Invite `#strategies` browsing and EN labels, and hardens extension archive extraction against symlink chains and Windows drive-letter paths.
> - **Platform Scope**: Apple silicon macOS invite prerelease only. Windows x64 remains gated pending original failure-machine acceptance and is not publicly released.

> **0.11.35 Release Notes (R39b Evidence Closure)**: Fixed factor IC daily monitoring skipping high-coverage (≥90%) real A-share sessions (while keeping strict strategy ranking protection); enabled two-turn filter-then-rank NL clarification with aligned independent blind verification (end-to-end verified from clarification to freeze, backtest, replay, and independent recomputation); fixed screener `亿元/万元` units, trailing output-phrase stripping, safe negation, and `window_basis` disclosure; fixed quote/retract/no-create/concept/market-date/no-internet/YTD-drawdown/pronoun/beginner-guide intent routing; added optional pre-open `prior_session` volume cap basis, liquidity-model trust disclosure, and `verify.py` causal anchor; added empty-workspace `Data: Not imported` status, disabled Confirm on blocking issues, anonymous-turn & raw `{dsl,text}` backtest gates, and persisted cancellation reasons; polished EN chat message protection (`translate="no"`), narrow-window backtest layout, and `researchStatus` failure attribution. Windows remains local-only pending original failure-machine acceptance.

> **0.11.27 Highlights**: Fixed supervisor false restarts during long bounded backtest/research subprocesses; switched Settings tab navigation to abort-safe progressive rendering (eliminating stuck loading/blank tabs); removed owner-specific factor priors from universal prompts and enabled theme-free autonomous discovery; improved NL strategy semantic-check compatibility (clause-quoted opening capital, `timing_reviewed` confirmation without duplicate requirement rows, explicit `account.name: null` default); completed English translations on the Updates & feedback card.

Strategy Lab User Guide

For 0.11.27 · Guide revision 1. Delivers 5.3x faster cold-start data and Investment Director queries, bounded VP-REPLAY-1/VP-IC-1 research validation windows enforcing CN_A verified market rules, OpenAI gpt-5+/o1/o3/o4 parameter compatibility, and normalized legacy archive status filtering. Apple silicon Mac invitation prerelease. This release simplifies the interface for KPI- and chart-first clarity, upgrades automated data quality governance (separating pre-publish waiting from real failures), strengthens long-running daemon recovery and portable device migration with duplicate-machine protection, and expands read-only archive and research usability. Not Apple-notarized; fresh-user Keychain storage, mainland China connectivity, and original Windows device validation await field verification.

Invited trial · Paper trading and personal strategy research

# Strategy Lab User Guide

Download and open the appActivate, renew or move devicesImport the sample and your own dataConnect a model and control costsCreate a strategy and read its resultsBackground operation and backupsUpdate or uninstallFeedback and privacy

## Download and open the app

- Open the official Strategy Lab GitHub release link from your inviter. Under Assets, download the ZIP for your platform. Downloading and extracting it require no password or account. Your inviter will send your individual activation code separately. Extract the whole archive to a local folder. Choose Apple silicon for Mac or x64 for Windows.

- Mac: move Strategy Lab Invite.app to your user Applications folder and double-click it in Finder. If macOS cannot verify the developer, first check the sender, file and version. Choose Done, then System Settings → Privacy & Security → Open Anyway for Strategy Lab Invite. Authenticate only in the macOS dialog. This locally signed build has no Apple notarization. If macOS identifies damage or malware, stop and contact the inviter.

- For Windows installation and security prompts, follow the diagram below.

## Activate, renew or move devices

- A fresh workspace opens read-only. Enter your personal code in Invited trial and choose Activate or renew. The UTC date of the first successful online activation is day one. The trial ends at the start of the 61st UTC date. A signed offline lease lasts at most seven days, bounded by trial expiry.

- Reinstall using the same code to retain the expiry date. If the device ID changes, send the new ID privately to the inviter and renew after transfer. Expired users can view, back up and export. An extension or formal licence keeps the original workspace. Keep your invitation code private.

## Connect TDX end-of-day data

- In Settings → Data, choose TDX public market data in Add data. Select a start date, check your usage rights, acknowledge the personal-research terms, and select Connect.

- The initial download from TDX is about 550 MB. Keep the computer online with the background service running. Check the source status and the latest published trading date. Check coverage for prices, share capital and corporate actions before using them in research.

- The scheduler checks for new sessions. This source covers Shanghai and Shenzhen A shares and four indices from July 6, 2026 at the earliest. Industry, financial statements, Beijing and B shares require another source. ROE requires earnings and equity available at the historical decision time.

Files are downloaded by your own computer. Corporate-action availability is estimated. Cash dividends are recorded to CNY 0.001 per share. Portfolio accounting for rights subscriptions requires separate support. After an interruption, check exchange coverage and corporate actions for the affected sessions before relying on that history.

## Import the sample and your own data

- In Settings → Data, add a local folder source pointing to CSV Starter/Example from this ZIP. Preview and import it. Inspect sessions, identifiers, coverage and quarantine reasons. This fictional sample contains one stock and three sessions; a 20-session momentum rule needs more history.

- Copy CSV Starter/Template to a personal folder. Keep the headers of all three CSVs, fill in instruments, the exchange calendar and daily bars. Record the actual source, permitted use and coverage in SOURCE.json. Use YYYY-MM-DD dates, preserve leading zeros in codes, supply the exchange time zone and put the actual time of availability with offset in available_at. For China A-shares use yuan for prices and traded value, and shares for volume. Leave unknown industries blank. Import as a separate source and inspect missing data, duplicates, revisions and quarantined rows.

- A low-cost starting point is a local export you already have the right to use. For Tongdaxin, check your terminal agreement before exporting; for Tushare, check each endpoint's entitlement. AKShare access depends on the original provider's terms. Map permitted exports to the template. Each provider sets its own price and coverage. See the official resources below.

## Connect a model and control costs

If the model returns an incomplete verification response, the strategy stays pending. Check usage and cost in the call log before submitting again, which starts a new call. If the cost is unknown, check the provider’s bill.

- In Settings → AI models select DeepSeek or a compatible provider. Verify the official HTTPS API address and a model identifier your account can use. Save your own API key in the secure field. The operating system stores the credential. Set daily call and monthly spending limits, send a short test question and check the usage record and estimated charge.

- For authentication errors check the key, account and model permission. For rate or balance limits consult the provider. Approved deterministic simulations can continue while the model is offline. Keep API keys out of feedback, screenshots and CSV files.

## Automatic model allocation and your first research question

Before setting a budget, check the provider, model, pricing unit and currency. A manually entered price produces an estimate based on your entry. If no price is available, consult the provider’s bill.

Open Settings → AI model, select your provider and save your own API key in the secure input. Before saving automatic mode, check the existing monthly spending limit, billing currency and prices. Custom mode also provides a daily call cap. One tool-assisted conversation may use several calls. Background research requires verifiable pricing.

Ask the director what data is available, then give it a falsifiable idea. Review the account, comparison, criteria and data version on the proposal before confirming. Historical trials and custom market indicators support exploration. Check whether the result supports the hypothesis, contradicts it, or lacks sufficient evidence.

## Create a strategy and read its results

When creating a simulated account from the strategy page or the investment director, check the name, market currency and starting capital on the confirmation card before starting it. For a historical price query, specify the security and dates. Check the returned data version, available dates and any suspension or data-quality reason.

- In Strategies describe the market, universe, entry and exit rules, position sizes, costs and starting capital. For example, each week rank stocks by their last 20 sessions of returns and hold the top five. Read the confirmation card and resolve unsupported or missing conditions before freezing. Choose historical replay or forward simulation for its independent account.

- Weekly rules by default decide at the close of the first trading session of the week. Simulated orders execute at the next eligible open, subject to suspensions, price limits, lot sizes, liquidity and available cash. Inspect NAV, holdings and drawdown on the dashboard. Check individual orders, costs, benchmarks and fills in strategy or performance details. Compare equivalent market data, costs and periods.

- Use the Director to ask questions and supply research material. In Evolution follow the strategy version from observations and cited trades through falsifiable hypotheses, validation and candidates. Prior contrary evidence retains its recorded direction. Incomplete industry data can yield insufficient evidence. A candidate needs separate approval to start an independent simulation. Simulations can lose money; no live broker orders are placed.

## Background operation and backups

- In Settings → Operation and backups check the current workspace, latest tasks and backups. Enable login startup if desired. On Mac keep the signed app in Applications. Approved work can continue after the window closes. A sleeping or powered-off PC cannot process work; after reconnection inspect health, data coverage and catch-up records.

- Create and verify a manual backup before the first import and before each update. Restore into a new empty folder, verify accounts, strategies and research, then select the restored workspace. Re-enter credentials on a new device if needed.

## Update or uninstall

- Verify the version and make a backup. On Mac quit the invite window and stop its core, keep the previous app, then replace just Strategy Lab Invite.app in Applications. On Windows run Strategy Lab.exe from the new ZIP to install the new desktop shell. Reopen Settings → Updates and feedback, check and apply the signed update. If you previously configured a custom channel, confirm its location with the inviter. Replacing the shell alone can leave the old core running; verify the core version and original workspace contents after updating. Put the new app in the same place as the old one (usually Applications) and open it from there. If you open the new app straight from Downloads, it attaches to the old core that is already running and Check for updates shows nothing new. No data is lost: move the new app to the original location, quit, and reopen.

- Check strategies, accounts, research and backups after the update. If it fails, preserve the original workspace and pre-update backup and contact the inviter for recovery. Restoring an old snapshot can discard later simulated trades.

- To uninstall on Mac, disable login startup, stop the background core, then remove Strategy Lab Invite.app from Applications. On Windows disable login startup, stop the core, remove the invite Start shortcut and the appropriate version under %LOCALAPPDATA%\StrategyLabInvite\Desktop. Keep the workspace (by default StrategyLab Invite/workspace under your home folder), backups and StrategyLabInvite configuration for reinstallation.

## Feedback and privacy

- Open Submit private feedback. Preview the category, message and any contact detail or screenshot before sending. Feedback goes over HTTPS to the inviter. The message, optional contact details and screenshots you choose to submit are retained for 180 days. To request earlier deletion, contact the person who sent your invitation using the same channel. Activity reporting requires separate consent and includes a pseudonymous device identifier, version and active date. No report does not imply inactivity.

- For support include the app version, platform, time, page and reproduction steps. Qlib is an optional research extension. Ask the inviter about a tested package for your platform; the base application runs independently.

Apple · DeepSeek · Tushare · AKShare · 通达信 · Tongdaxin

## First launch and market data

Connect Tushare in Settings → Data. Review permissions for the datasets you select. After saving, check the actual import time and coverage date on the source card. If saving fails, correct the details and retry in the same form.

Opening on Windows · illustrated steps (not a device screenshot)① Download the ZIP from the official release ② Check its name and SHA-256 ③ Extract all files and open Strategy Lab.exe ④ For an unknown publisher only: More info → check the name → Run anyway

Open PowerShell in the download folder, type Get-FileHash, then provide the ZIP path when prompted. Compare the SHA-256 to the release. For a mismatch, malware alert, or organization policy block, stop and contact your inviter.

On Windows extract the entire ZIP and verify its SHA-256 against the release page. If SmartScreen warns about an unrecognized publisher, select More info, check the app name, and select Run anyway only for the verified release. Contact your administrator if organizational policy blocks launch. Initial setup creates a private workspace. If startup fails, note the displayed stage and error. The startup log is at %LOCALAPPDATA%\StrategyLabInvite\startup.log.

In Settings → Data choose TDX public prices. Read the personal research notice and connect. No API key is required. The first download can be large. Check the current file size or processing stage while continuing with model setup. Expected delivery time controls lateness alerts. TDX checks hourly. Tushare needs your authorized token. The AKShare template needs a reachable AKTools service with permission to use its data. Import files once or connect a folder for updates.

Use the director’s message box for research and strategy creation. Public web search can be turned off. Review the confirmation card and choose historical replay or forward simulation. Historical replay advances over available sessions. Forward simulation waits for actual market days. Before activation you can submit a startup problem with your original invitation code.

## Missing market data and first activation

The daily universe includes expected securities without a quote. Missing records or a change of name do not confirm a delisting. An incomplete ranking is paused for the affected strategy. Frozen positions remain assets and count towards risk limits.

If the invitation server accepts your code but your device cannot save it, keep the same code and retry from a normal login session. The original expiry date is retained. No keychain reset is required.

## What is new in 0.11.22

- **Custom Market-Data Directory & External Disk Safety**: Choose any local or external disk folder in Settings → Data and Storage with per-file SHA-256 verified migration. If an external disk is disconnected, Strategy Lab pauses data reads/writes with a clear notice and never silently creates a second copy on the system disk.
- **Built-in Signed Update Channel**: Click Check for Updates in Settings → Updates and Feedback without entering a manual channel URL. Pre-update backup, RSA signature + SHA-256 verification, and automatic rollback protect your strategies, ledger, and research records.
- **Multi-Source Status & Simpler Setup**: The manual data-rights text box is removed (read-only compliance notice retained). Connected sources display queued, downloading, importing, and latest session status clearly, with role switching between primary and supplement.
- **Ranking Coverage & Background Shutdown**: Market-wide strategies defer rebalancing when a data gap could alter ranking unless you explicitly confirm the available-quote scope on the confirmation card. Use Settings → Runtime and backups → Shut down to stop background tasks cleanly.


## What is new in 0.11.27

- **Concise UI & Progressive Disclosure**: Home Market Pulse, Strategy cards, Evolution, and Settings prioritize key metrics and charts with collapsible technical details and read-only archives.
- **Automated Data Quality Governance**: Pre-publish source polls show neutral waiting status instead of red failure alerts; verified metadata-only revisions and out-of-scope symbols are reconciled automatically while price blocks and economic conflicts remain protected for review.
- **Long-Running Reliability & Portable Migration**: Use Settings → Operation and backups to export a SHA-256 verified migration package (zero secrets/API keys exported) and restore it into an empty folder on a new computer. Active forward accounts pause automatically on restore with a 3-step takeover checklist to prevent duplicate simulation runs.
- **Clear Simulation Mode Labels**: Strategies → Backtest & Compare clearly distinguishes historical backtest, controlled historical replay, and natural forward simulation.


> 0.11.34 highlights: subprocess isolation for factor effectiveness & learning digests, scheduler worker watchdog hardening, Light/EN/first-run multi-persona UX fixes, and the permanent commercial release gate.

## 0.11.34 Updates & Quick Workflows

### 1. Rename a Strategy
- Open **Strategies**, select any strategy (active, paused, closed, or frozen/unstarted).
- Click **Rename** beside the strategy title, enter a new name (2–80 characters), and confirm.
- Strategy ID, rules, frozen version, simulated account, positions, and history remain unchanged. Former names are recorded under **Rules & versions** and stay linked across Learning, Evolution, and the Investment Director.

### 2. Create and Run a Strategy from Natural Language
1. Click **+ Create strategy** in the top-right of **Strategies** (or use the **Create a simulated strategy** chip in **Director**).
2. Describe your strategy in plain language (e.g., market, capital, ranking signal, top N, rebalance cadence, decision/fill timing).
3. Refine conditions in the same conversation, review the confirmation card, resolve any pending items, and click **Confirm** to save and freeze.
4. From the confirmed card, click **Run backtest** to test history or **Start simulation** to choose forward simulation / replay, set starting capital, and launch.

## 0.11.34 Visual-First Evolution Center
- **4-card KPI strip**: Live counts of running strategies, active studies, discovery status breakdown bar, and pending approvals.
- **Default-open 6-stage Evolution Workflow**: Real live counts across Simulation → Learning → Discovery → Validation → Candidates → Confirmation.
- **Default-open Interactive Strategy Evolution Tree**: Clickable nodes with live metrics, rule summaries, parent/child links, and quick jumps to Strategies or Approvals.
- **Reorganized Historical Research Archive**: Collapsed by default and labeled **Migrated · Read-only**; readable titles and localized statuses come first, while raw IDs, original statuses, paths, and raw evidence stay losslessly inside expandable technical details.

## What's New in 0.11.34 (Core Accuracy & Product Experience)

- **Faithful NL Strategy Drafting**: Keeps multi-period and opposite-direction conditions (e.g. 20-day strong + 5-day weak) and asks how to combine instead of silently dropping either; blocks out-of-range windows (e.g. 300-day momentum) instead of falling back to 20 days; respects negated factors.
- **Market Screener & One-Sentence Mode**: Fixes multi-day return windows (today / 5d / 10d / 20d / 60d), supports Boolean OR and exclusions/negations, blocks ambiguous or unsupported exclusions instead of running partial filters, and ships 3 clickable built-in example chips.
- **Multi-turn Revisions & Disambiguation**: Revisions like "hold 3, keep stop loss" update the active draft without switching to another account; asks for clarification when multiple accounts exist.
- **Backtest Gate & Causal Next-Open Fills**: Unresolved drafts cannot generate misleading backtest/robustness reports; next-open simulated fills depend strictly on the open price, slippage, and pre-open legal price limits (zero intraday high/low leakage).
- **Revoked Action Cards**: Dismissed, superseded, or verbally cancelled confirmation cards are permanently invalidated; account state is re-checked inside the transaction.
- **Transparent Status & UX**: 6 accurate research states in Evolution Center (no more "awaiting first cycle" once studies exist), clear "target cash ratio" wording, explicit expired-credential (401) notice instead of "no data source", 3-step beginner guide, and preserved AI toggle in Director.

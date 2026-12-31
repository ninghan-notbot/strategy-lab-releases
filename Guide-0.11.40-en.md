> **0.11.40 Release Notes (Director Formatting & Verification Wording Polish)**
> - **Clean AI Director replies**: Chat bubbles now safely render Markdown bold, inline code, headings, and lists instead of showing literal `**` asterisks; all input remains strictly HTML-escaped, and Copy still preserves the raw text.
> - **Clearer install & verification guidance**: Step 1 explicitly notes unzipping the `.zip` archive before moving the app to Applications, and clearly separates Apple Developer ID code signing / notarization (not yet done on the Mac app) from NotBot Labs independent RSA public-key verification (used for in-app updates and the Qlib extension).
> - **Bounded legacy diagnostics parsing**: `feedback_summary` limits JSON fallback scans to the last 8 matches so malformed long messages cannot stall the admin list. Windows x64 remains gated pending original failure-machine acceptance.

**Strategy Lab Invite · Invite trial guide**

# Invite trial guide

## Open the app on your Mac

Requires Apple Silicon (M1–M4) and macOS 12 or later. Windows x64 verification is in progress. A Windows build has not yet been publicly released.

The Mac desktop app is not signed with an Apple Developer ID certificate and has not been notarized by Apple. Confirm that you trust the download before opening it.
- Unzip the downloaded `.zip` archive, then move **Strategy Lab Invite.app** to Applications and double-click it.
- If macOS cannot verify the developer, click **Done**.
- Go to System Settings → Privacy & Security. Find Strategy Lab Invite, click **Open Anyway** and confirm. On macOS 12, use System Preferences → Security & Privacy → General.

The app verifies in-app updates and the Qlib extension package using the NotBot Labs RSA public key to check their signatures and reject tampered packages. This check is independent of Apple code signing and notarization.

**Do not disable Gatekeeper or other system security protections.**

## Activate or change computers

Connect to the internet, enter your invitation code and choose Activate or refresh. The 60 UTC calendar days include the day of first online activation. Click the trial badge in the sidebar to see the expiry date in Settings.

Each online refresh grants a signed offline lease for up to 7 days, limited by the trial expiry. After expiry, the app is read-only. Your local data stays available for viewing, backup and export.

Your code is bound to one device. Before switching computers, back up your data and privately send the new device ID to your inviter for a transfer.

## Try your first strategy

- In Settings → Data & storage, connect TDX for free public end-of-day prices from 2026-07-06. For CSV, choose Folder and try the Example folder in CSV Starter or use Template for your files.
- Once the import finishes, describe your selection and trading rules in plain language to the Director. Review the draft and rename the strategy.
- In Strategies, backtest the rules on historical data. Confirm them and start a forward simulation to track new trading days.
- Open the Evolution Center to compare versions and review the evidence before approving changes.

## Free tools and optional costs

TDX public prices, CSV Starter, offline rule-based drafting, backtesting and simulation are free. For machine learning, install Qlib with one click in Settings → Running & backups.

External AI models require your own API key. The optional Tushare data source requires your own token. Providers bill you directly under your plan.

## Feedback and troubleshooting

After activation, open Settings → Updates & feedback → Feedback. Diagnostics are off by default. Preview your report before sending it. Before activation, choose Report an installation or activation problem and enter your original invitation code.

If sending fails or the app won’t open, press ⇧⌘G in Finder and paste the path below. Review the log and share the file privately with your inviter.

`~/Library/Application Support/StrategyLabInvite/startup.log`

Feedback is kept for up to 180 days. Ask your inviter for early deletion. Leave passwords and keys out of reports. **Simulation and research only. No live broker orders, no stock tips and no guaranteed returns.**

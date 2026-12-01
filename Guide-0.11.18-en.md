# Strategy Lab User Guide

Applies to **0.11.18** · Guide revision 1. [Downloads and platform status](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.18) · [Data setup guide](Data-0.11.18-en.md)

The Apple silicon build is locally signed and has no Apple notarization. First-time credential storage and renewal on a fresh Mac await device testing. Windows x64 installation, activation and update still await validation on Windows hardware.

## Download and open the app

1. Open the official Strategy Lab GitHub release link from your inviter. Under Assets, download the ZIP for your platform. Downloading and extracting it require no password or account. Your inviter will send your individual activation code separately. Extract the whole archive to a local folder. Choose Apple silicon for Mac or x64 for Windows.

1. Mac: move Strategy Lab Invite.app to your user Applications folder and double-click it in Finder. If macOS cannot verify the developer, first check the sender, file and version. Choose Done, then System Settings → Privacy & Security → Open Anyway for Strategy Lab Invite. Authenticate only in the macOS dialog. This locally signed build has no Apple notarization. If macOS identifies damage or malware, stop and contact the inviter.

1. Windows: extract the entire ZIP, double-click Strategy Lab.exe and confirm the per-user installation. Open Strategy Lab Invite from Start. The app uses .NET Framework 4.8 and Microsoft Edge WebView2 Runtime. For an unknown-reputation warning, verify the version and checksum with your inviter. If policy permits and you trust the verified file, use More info to see the available Run option. For malware detection, a managed-device restriction or missing runtime, contact the inviter with the exact message.

## Activate, renew or move devices

1. A fresh workspace opens read-only. Enter your personal code in Invited trial and choose Activate or renew. The UTC date of the first successful online activation is day one. The trial ends at the start of the 61st UTC date. A signed offline lease lasts at most seven days, bounded by trial expiry.

1. Reinstall using the same code to retain the expiry date. If the device ID changes, send the new ID privately to the inviter and renew after transfer. Expired users can view, back up and export. An extension or formal licence keeps the original workspace. Keep your invitation code private.

## Connect TDX end-of-day data

1. In Settings → Data, choose TDX public market data in Add data. Select a start date, check your usage rights, acknowledge the personal-research terms, and select Connect.

1. The initial download from TDX is about 550 MB. Keep the computer online with the background service running. Check the source status and the latest published trading date. Check coverage for prices, share capital and corporate actions before using them in research.

1. The scheduler checks for new sessions. This source covers Shanghai and Shenzhen A shares and four indices with a default import window of 150 days. You can request the earliest available history. Review backtest limitations for dates with unverified market rules. Industry, financial statements, Beijing and B shares require another source. ROE requires earnings and equity available at the historical decision time.

Files are downloaded by your own computer. Corporate-action availability is estimated. Cash dividends are recorded to CNY 0.001 per share. Portfolio accounting for rights subscriptions requires separate support. After an interruption, check exchange coverage and corporate actions for the affected sessions before relying on that history.

## Import the sample and your own data

1. In Settings → Data, add a local folder source pointing to CSV Starter/Example from this ZIP. Preview and import it. Inspect sessions, identifiers, coverage and quarantine reasons. This fictional sample contains one stock and three sessions; a 20-session momentum rule needs more history.

1. Copy CSV Starter/Template to a personal folder. Keep the headers of all three CSVs, fill in instruments, the exchange calendar and daily bars. Record the actual source, permitted use and coverage in SOURCE.json. Use YYYY-MM-DD dates, preserve leading zeros in codes, supply the exchange time zone and put the actual time of availability with offset in available_at. For China A-shares use yuan for prices and traded value, and shares for volume. Leave unknown industries blank. Import as a separate source and inspect missing data, duplicates, revisions and quarantined rows.

1. A low-cost starting point is a local export you already have the right to use. For Tongdaxin, check your terminal agreement before exporting; for Tushare, check each endpoint's entitlement. AKShare access depends on the original provider's terms. Map permitted exports to the template. Each provider sets its own price and coverage. See the official resources below.

## Connect a model and control costs

1. In Settings → AI models select DeepSeek or a compatible provider. Verify the official HTTPS API address and a model identifier your account can use. Save your own API key in the secure field. The operating system stores the credential. Set daily call and monthly spending limits, send a short test question and check the usage record and estimated charge.

1. For authentication errors check the key, account and model permission. For rate or balance limits consult the provider. Approved deterministic simulations can continue while the model is offline. Keep API keys out of feedback, screenshots and CSV files.

## Automatic model allocation and your first research question

Open Settings → AI model, select your provider and save your own API key in the secure input. Before saving automatic mode, check the existing monthly spending limit, billing currency and prices. Custom mode also provides a daily call cap. One tool-assisted conversation may use several calls. Background research requires verifiable pricing.

Ask the director what data is available, then give it a falsifiable idea. Review the account, comparison, criteria and data version on the proposal before confirming. Historical trials and custom market indicators support exploration. Check whether the result supports the hypothesis, contradicts it, or lacks sufficient evidence.

## Create a strategy and read its results

1. In Strategies describe the market, universe, entry and exit rules, position sizes, costs and starting capital. For example, each week rank stocks by their last 20 sessions of returns and hold the top five. Read the confirmation card and resolve unsupported or missing conditions before freezing. Choose historical replay or forward simulation for its independent account.

1. Weekly rules by default decide at the close of the first trading session of the week. Simulated orders execute at the next eligible open, subject to suspensions, price limits, lot sizes, liquidity and available cash. Inspect NAV, holdings and drawdown on the dashboard. Check individual orders, costs, benchmarks and fills in strategy or performance details. Compare equivalent market data, costs and periods.

1. Use the Director to ask questions and supply research material. In Evolution follow the strategy version from observations and cited trades through falsifiable hypotheses, validation and candidates. Prior contrary evidence retains its recorded direction. Incomplete industry data can yield insufficient evidence. A candidate needs separate approval to start an independent simulation. Simulations can lose money; no live broker orders are placed.

## Background operation and backups

1. In Settings → Operation and backups check the current workspace, latest tasks and backups. Enable login startup if desired. On Mac keep the signed app in Applications. Approved work can continue after the window closes. A sleeping or powered-off PC cannot process work; after reconnection inspect health, data coverage and catch-up records.

1. Create and verify a manual backup before the first import and before each update. Restore into a new empty folder, verify accounts, strategies and research, then select the restored workspace. Re-enter credentials on a new device if needed.

## Update or uninstall

1. Verify the version and make a backup. On Mac quit the invite window and stop its core, keep the previous app, then replace just Strategy Lab Invite.app in Applications. On Windows run Strategy Lab.exe from the new ZIP to install the new desktop shell. Reopen Settings → Updates and feedback, check and apply the signed update. If you previously configured a custom channel, confirm its location with the inviter. Replacing the shell alone can leave the old core running; verify the core version and original workspace contents after updating. **Put the new app in the same place as the old one (usually Applications) and open it from there.** If you open the new app straight from Downloads, it attaches to the old core that is already running and Check for updates shows nothing new. No data is lost: move the new app to the original location, quit, and reopen.

1. Check strategies, accounts, research and backups after the update. If it fails, preserve the original workspace and pre-update backup and contact the inviter for recovery. Restoring an old snapshot can discard later simulated trades.

1. To uninstall on Mac, disable login startup, stop the background core, then remove Strategy Lab Invite.app from Applications. On Windows disable login startup, stop the core, remove the invite Start shortcut and the appropriate version under %LOCALAPPDATA%\StrategyLabInvite\Desktop. Keep the workspace (by default StrategyLab Invite/workspace under your home folder), backups and StrategyLabInvite configuration for reinstallation.

## Feedback and privacy

1. Open Submit private feedback. Preview the category, message and any contact detail or screenshot before sending. Feedback goes over HTTPS to the inviter. The message, optional contact details and screenshots you choose to submit are retained for 180 days. To request earlier deletion, contact the person who sent your invitation using the same channel. Activity reporting requires separate consent and includes a pseudonymous device identifier, version and active date. No report does not imply inactivity.

1. For support include the app version, platform, time, page and reproduction steps. Qlib is an optional research extension. Ask the inviter about a tested package for your platform; the base application runs independently.

## Missing market data and first activation

The daily universe includes expected securities without a quote. Missing records or a change of name do not confirm a delisting. An incomplete ranking is paused for the affected strategy. Frozen positions remain assets and count towards risk limits.

If the invitation server accepts your code but your device cannot save it, keep the same code and retry from a normal login session. The original expiry date is retained. No keychain reset is required.

## Official resources

[macOS](https://support.apple.com/en-us/102445) · [DeepSeek](https://api-docs.deepseek.com/) · [Tushare](https://tushare.pro/document/2) · [AKShare](https://akshare.akfamily.xyz/) · [通达信 / TDX](https://www.tdx.com.cn/)

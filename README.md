# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.27 · Mac 邀请预发布

[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.27/StrategyLab-0.11.27-mac-arm64.zip) · [版本与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.27) · [SHA-256](SHA256SUMS-0.11.27.txt)

[中文使用说明](Guide-0.11.27-zh.md) · [English user guide](Guide-0.11.27-en.md) · [数据接入](Data-0.11.27-zh.md) · [Data setup](Data-0.11.27-en.md)

### 本版重点更新（0.11.27）
- **后台稳定性修复**：为有界回测与研究子进程补齐线程安全的 `supervisor.bounded_worker` 保护及子进程异常回收，修复长任务触发后台误重启问题；
- **设置页流畅切换**：为导航与 5 个设置标签引入 `AbortController` 与渐进渲染，消除快速切换时的「加载中…」卡死与空白面板；
- **无偏自主发现与通用版边界**：移除通用提示词中的所有者特有因子先验，新增无主题自主发现模式（含工作区覆盖摘要与已有因子去重），通用版与本人私人档案严格隔离；
- **自然语言建策确认兼容性提升**：修复整句资金引文、范围引文重叠、`timing_reviewed` 时点确认及弱模型 `account.name` 误填，完整通过 `0.11.27` 真实大模型「起草 → 冻结 → 前瞻模拟开户」全流程验收；
- **英文界面补齐**：补齐设置页「更新与反馈」卡片英文文案。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验、隐私泄露扫描与隔离启动验证。应用采用本地签名，未经 Apple 公证（首次打开需按系统隐私与安全性提示手动放行，无须关闭系统保护）。首次激活的新用户钥匙串保存和中国大陆网络实测仍待现场确认。Windows x64 版本仅保留本地供原故障机实机验收，暂未对公开发行或共享更新渠道放行。

The Mac invitation prerelease runs on Apple silicon (`0.11.27`). It is locally signed and not notarized by Apple, featuring bounded-worker supervisor protection against false restarts during long research runs, abort-safe progressive Settings navigation, unbiased theme-free autonomous factor discovery, improved NL strategy semantic-check compatibility (verified end-to-end through freeze and forward-simulation launch), and completed English Updates & feedback strings. Fresh-user Keychain activation, mainland China connectivity, and Windows hardware validation await field checks; Windows x64 remains local-only and is not published on the shared channel.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

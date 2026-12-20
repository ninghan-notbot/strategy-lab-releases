# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.25 · Mac 邀请预发布

[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.25/StrategyLab-0.11.25-mac-arm64.zip) · [版本与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.25) · [SHA-256](SHA256SUMS-0.11.25.txt)

[中文使用说明](Guide-0.11.25-zh.md) · [English user guide](Guide-0.11.25-en.md) · [数据接入](Data-0.11.25-zh.md) · [Data setup](Data-0.11.25-en.md)

### 本版重点更新（0.11.25）
- **核心与投资总监冷启动大幅提速**：行情与属性按需惰性索引叠加公式序列缓存，在保持 15 位浮点精度与因果零未来函数完全一致的前提下，本地核心概览与个股历史读取冷启动总耗时由 51.13s 降至 9.63s（提速 5.3 倍）；
- **研究闭环窗口收敛与交易制度门禁**：`VP-REPLAY-1` 与 `VP-IC-1` 改为按预热及分段窗口受控加载，消除全量重放超时与 OOM，并严格限制在 A 股已核实交易规则区间（`2026-07-06` 起）；
- **新一代模型与档案检索兼容性提升**：支持 OpenAI `gpt-5+` / `o1` / `o3` / `o4` 参数格式，对齐历史档案 9 项规范状态过滤并补齐空结果纠偏提示；
- **独立双版本升级验证**：通过独立代码只读审计，本人永久版已升级至 `0.11.25` 并完成模拟运行环境就绪检查。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验与隔离启动验证。应用采用本地签名，未经 Apple 公证（首次打开需按系统隐私与安全性提示手动放行，无须关闭系统保护）。首次激活的新用户钥匙串保存和中国大陆网络实测仍待现场确认。Windows x64 版本仅保留本地供原故障机实机验收，暂未对公开发行或共享更新渠道放行。

The Mac invitation prerelease runs on Apple silicon (`0.11.25`). It is locally signed and not notarized by Apple, featuring 5.3x faster cold-start data and Investment Director queries, bounded VP-REPLAY-1/VP-IC-1 validation windows with verified CN_A market-rule boundaries, OpenAI gpt-5+/o1/o3/o4 parameter compatibility, and normalized legacy archive status filtering. Fresh-user Keychain activation, mainland China connectivity, and Windows hardware validation await field checks; Windows x64 remains local-only and is not published on the shared channel.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

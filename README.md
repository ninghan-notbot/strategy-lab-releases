# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.22 · Mac 邀请预发布

[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.22/StrategyLab-0.11.22-mac-arm64.zip) · [版本与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.22) · [SHA-256](SHA256SUMS-0.11.22.txt)

[中文使用说明](Guide-0.11.22-zh.md) · [English user guide](Guide-0.11.22-en.md) · [数据接入](Data-0.11.22-zh.md) · [Data setup](Data-0.11.22-en.md)

### 本版重点更新（0.11.22）
- 区间有界加载与停牌预热自动回溯：在 16 GB 内存 Mac 上可顺利运行全市场多月策略回测（同时保留指标预热、反未来函数保护与内存护栏）；
- 大盘统计与覆盖口径透明化：明确区分局部未隔离样本与全市场有效统计，清晰展示各原因隔离数量；
- 多数据源角色自动调和：在「设置 → 数据」将某个来源切换为补充来源（supplement）或主来源（primary）后，后台自动重算历史冲突并解除无意义的同值/舍入隔离；
- 投资总监检索与自然语言策略优化：支持跨策略历史经验利用、模型费用单位（USD）明确标注，并在「进化中心」提供只读历史档案浏览视图。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验与隔离启动验证。应用采用本地签名，未经 Apple 公证（首次打开需按系统隐私与安全性提示手动放行，无须关闭系统保护）。首次激活的新用户钥匙串保存和中国大陆网络实测仍待现场确认。Windows x64 版本仅保留本地供原故障机实机验收，暂未对公开发行或共享更新渠道放行。

The Mac invitation prerelease runs on Apple silicon. It is locally signed and is not notarized by Apple. Fresh-user Keychain activation and mainland China connectivity await field checks. Windows x64 remains local-only pending hardware verification and is not published on the shared channel.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

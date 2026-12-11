# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.21 · Mac 邀请预发布

[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.21/StrategyLab-0.11.21-mac-arm64.zip) · [版本与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.21) · [SHA-256](SHA256SUMS-0.11.21.txt)

[中文使用说明](Guide-0.11.21-zh.md) · [English user guide](Guide-0.11.21-en.md) · [数据接入](Data-0.11.21-zh.md) · [Data setup](Data-0.11.21-en.md)

### 本版重点更新（0.11.21）
- 修复大批量多源导入导致的本地核心阻塞与断连问题，大幅降低增量导入耗时与内存占用；
- 新增「设置 → 数据与存储」图形化自定义行情存储目录（支持外置硬盘安全迁移与断盘保护）；
- 内置签名更新渠道，支持直接检查更新并无损保留策略、模拟账本、研究与费用记录；
- 移除添加数据时的权限手动输入框，优化多源下载/导入队列状态与到达时间文案。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验与隔离启动验证。应用采用本地签名，未经 Apple 公证。首次激活的新用户钥匙串保存和中国大陆网络实测仍待现场确认。Windows x64 已同步构建签发，仍仅供原故障机现场验证，暂未对普通用户公开放行。

The Mac invitation prerelease runs on Apple silicon. It is locally signed and is not notarized by Apple. Fresh-user Keychain activation and mainland China connectivity await field checks. Windows x64 remains under hardware validation.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

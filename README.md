# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.28 · 正式迁移至 NotBot Labs 官网（Mac 邀请预发布）

**官方下载中心**：[中文下载页](https://notbotlabs.com/zh/downloads/#strategy-lab) · [English downloads](https://notbotlabs.com/downloads/#strategy-lab) · [产品介绍](https://notbotlabs.com/zh/products/strategy-lab/)

**备用 GitHub 镜像（仅 Mac Apple 芯片，兼容旧版自动升级桥接）**：[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.28/StrategyLab-0.11.28-mac-arm64.zip) · [版本页](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.28) · [SHA-256](SHA256SUMS-0.11.28.txt)

[中文使用说明](Guide-0.11.28-zh.md) · [English user guide](Guide-0.11.28-en.md) · [数据接入](Data-0.11.28-zh.md) · [Data setup](Data-0.11.28-en.md)

### 本版重点更新（0.11.28）
- **独立接入 NotBot Labs 自有域名**：官网下载与签名自动更新迁移至 `https://downloads.notbotlabs.com/strategy-lab/channels/invite`，邀请授权及管理后台迁移至 `https://sl-api.notbotlabs.com`（继续复用既有后台与数据库，已有邀请码、设备绑定及本地研究资产连续有效）；
- **统一签名验证与双格式兼容**：新增 `notbotlabs-v1` 严格清单校验、纯 Python 公钥 PEM 导出、SemVer 排序及 HTTPS 单次 `no-cache` 验签重试；
- **Cloudflare 兼容修复**：邀请接口显式携带 `StrategyLab/<version>` `User-Agent`，避免 Python 默认 UA 触发 `403/1010`；
- **旧版无缝桥接**：GitHub 旧渠道保留 `0.11.28` 签名桥接清单，协助 `0.11.27` 客户端自动升级至 NotBot Labs 新渠道。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验、隐私泄露扫描与隔离启动验证。应用采用本地签名，未经 Apple 公证。Windows x64 版本仍仅保留本地供原故障机实机验收，**暂未对公开发布**。

Strategy Lab `0.11.28` completes independent migration to NotBot Labs (`notbotlabs.com`, `downloads.notbotlabs.com`, and `sl-api.notbotlabs.com`). Existing invitations, device bindings, and local workspaces remain continuously valid. Windows x64 remains local-only pending hardware acceptance and is not published.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

# Strategy Lab

本地 AI 投资策略研究及模拟交易。朋友使用个人邀请码，首次联网激活起计 60 个 UTC 自然日。下载和解压均免密。

## 0.11.24 · Mac 邀请预发布

[Mac Apple 芯片 ZIP](https://github.com/ninghan-notbot/strategy-lab-releases/releases/download/v0.11.24/StrategyLab-0.11.24-mac-arm64.zip) · [版本与验收状态](https://github.com/ninghan-notbot/strategy-lab-releases/releases/tag/v0.11.24) · [SHA-256](SHA256SUMS-0.11.24.txt)

[中文使用说明](Guide-0.11.24-zh.md) · [English user guide](Guide-0.11.24-en.md) · [数据接入](Data-0.11.24-zh.md) · [Data setup](Data-0.11.24-en.md)

### 本版重点更新（0.11.24）
- **首页秒开与市场脉搏（Market Pulse）持久化缓存**：后台静默预热并将最新已提交版本快照写入本机缓存，切换标签或重开软件不再因读取外接磁盘行情阻塞 `.health-bar` 渲染；
- **数据源逾期延迟告警（P2-2）与便携迁移原子提交/回滚（P2-6）**：正常未到发布时间保持中性等待；若后续交易日已提交而旧日仍 `NOT_YET`，准确提示“延迟未发布”琥珀提醒；换机恢复先同盘暂存再原子落位，中途异常自动清空回滚；
- **自然语言策略与只读档案检索增强**：修正“单只止损 8%”与“单只仓位不超过 12%”解析冲突，补齐投资总监对“GPT 归档委托”、41 项验证回执元数据边界及增量方法论归档的中文检索与表述；
- **英文界面全量对齐**：新增状态、离线提示与归档译文通过英文全覆盖校验。

Mac 安装包已在 Apple 芯片 Mac 完成签名校验与隔离启动验证。应用采用本地签名，未经 Apple 公证（首次打开需按系统隐私与安全性提示手动放行，无须关闭系统保护）。首次激活的新用户钥匙串保存和中国大陆网络实测仍待现场确认。Windows x64 版本仅保留本地供原故障机实机验收，暂未对公开发行或共享更新渠道放行。

The Mac invitation prerelease runs on Apple silicon (`0.11.24`). It is locally signed and not notarized by Apple, and features cached non-blocking Home Market Pulse rendering, overdue data-publication alerts, atomic portable migration restore/rollback, improved NL stop-loss/archive handling, and complete English i18n parity. Fresh-user Keychain activation, mainland China connectivity, and Windows hardware validation await field checks; Windows x64 remains local-only and is not published on the shared channel.

文档按软件版本独立维护。主动反馈可保留 180 天并可申请提前删除，活跃度单独征得同意。[产品展示](https://github.com/ninghan-notbot/strategy-lab)

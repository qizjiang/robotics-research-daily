# 机器人研究日报

VLA、World Action Model、机器人强化学习与经典机器人理论的中文研究日报。

自 2026-12-28 起，qzdot 每天北京时间 08:00 与机器人晨报同步检索，核验后发布。按来源滚动回看并对历史去重；每篇包含背景、创新点、实验、结论、评价和研究展望。

本仓库存放网页与公开研究摘要。原始归档由先前的本地任务生成；后续检索更新由 qzdot 云端维护；GitHub Pages 负责持续提供网页访问。引文与原始研究链接见网页。

## 增量归档维护

- 原 `data.json`、`data.js` 为历史基线，完整保留，不覆盖。新增数据存放于 `qzdot/YYYY-MM.json`，索引 `qzdot/index.json` 保存月份列表。
- 每月 JSON 使用原归档的 `records`、`briefs`、`editions`、`dailyHighlights` 结构；每期使用 YYYY-MM-DD-0800，论文按 arXiv ID 或规范来源去重。保留历史ID与已有归档的快照，校验新旧引用。
- 更新当月文件及月份索引、`preview.json`（最新日期和 Top 5）与 `site-manifest.json`（readerVersion、records、briefs、lastScanAt、latestEditionId、contentHash）；仅前端变更才调整 assetsVersion / APP_VERSION 与 index.html 资源版本。data.json 的 baseReaderVersion 独立。
- 只发布经核读的公共研究摘要；补录明确原文日期和收录日期，热度未核实时不虚构。正常同步不另发邮件。检查 GitHub Pages 部署、当天及历史搜索。
- 收藏使用各浏览器本地存储，域名变更时旧域名收藏不会自动跨域；如有旧备份，可由页面导入。

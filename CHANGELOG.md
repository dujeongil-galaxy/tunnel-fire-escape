# CHANGELOG · tunnel-fire-escape

## 2026-12-06 · 全站检查：补齐 README 四语校验

- 新增 `scripts/verify-readme-i18n.mjs`：校验中/英/日/韩四份 README 的语言切换栏互链、章节数、链接数、表格行数一致性，内含 3/3 故障注入自检。
- 起因：全站巡检发现本仓库有四项 README 却无任何校验脚本，中文 README 更新后其他语言无机器强制同步。
- 校验：`node scripts/verify-readme-i18n.mjs` → 4 READMEs / 7 sections / 1 url / 10 table rows，3/3 故障注入判红。

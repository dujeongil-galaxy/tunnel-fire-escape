## 2026-12-10 · 新增 Android 每日打卡提醒友链

- 全站友链区新增 https://github.com/dujeongil-galaxy/android-daily-checkin-reminder，与账号下其他仓库相互挂链；多语页面按语种显示卡片文案。
- 该仓库为纯 Android 源码、无 GitHub Pages，按约定挂 GitHub 仓库页。

## 2026-12-10 · 新增 Visa / Mastercard 多币种余额账本友链

- 全站友链区新增 https://github.com/dujeongil-galaxy/visa-mastercard-balance-ledger，与账号下其他仓库相互挂链；多语页面按语种显示卡片文案。
- WorkBuddy 托管项目按站长约定只挂 GitHub 仓库页，不挂托管域名。


## 2026-12-10 · 1cb5716 · 全站源码按钮 + 暴力年检链接修正

- 每个网页挂指向本仓库 GitHub 的源码按钮（a[data-src-btn="1"]），四语文案；新增 verify-friendlinks.mjs 断言 + 故障注入（删按钮必判红）。
- 友链清单里暴力年检从 Pages 改 GitHub 仓库链接。

## 2026-12-10 · c7b58a0 · 全站统一友链卡片

- 所有网页页脚统一为卡片式友链（17 个账号内项目互推，按页面语言显示四语文案，跳过本站自身）。
- 删除此前批量插入的纯文字链区块；全站禁止 qpet，新增 scripts/verify-friendlinks.mjs 机器断言（含故障注入）。
# CHANGELOG · tunnel-fire-escape

## 2026-12-06 · 友链卡片网格（d7be0cd）

- 友链从单列列表改为三列自适应卡片网格，保留圆角边框、悬停反馈与原有链接文案。
- 新增 `scripts/verify-friend-cards.mjs`：校验卡片结构 + 注入故障确认判红。

## 2026-12-06 · 全站检查：补齐 README 四语校验

- 新增 `scripts/verify-readme-i18n.mjs`：校验中/英/日/韩四份 README 的语言切换栏互链、章节数、链接数、表格行数一致性，内含 3/3 故障注入自检。
- 起因：全站巡检发现本仓库有四项 README 却无任何校验脚本，中文 README 更新后其他语言无机器强制同步。
- 校验：`node scripts/verify-readme-i18n.mjs` → 4 READMEs / 7 sections / 1 url / 10 table rows，3/3 故障注入判红。

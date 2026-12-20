## 2026-12-21 · be5471e · 页头「先玩一局」按钮水平居中

- `a.game-cta` 由 `display:inline-block` 改为 `display:block; width:fit-content; max-width:100%; margin:26px auto 0`，在 `.hero-inner` 容器内水平居中；`margin-top` 保持 26px，与上方导语间距不变。
- 仅调整该按钮样式，其余版式与友链真源未动。

## 2026-12-20 · 首页加入「隧道火灾逃生模拟 · 90 秒」入口

- 页头导语下方新增行动按钮 `a.game-cta`，指向 https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/（新标签打开）。
- 「一分钟行动清单」末尾补一条文字链，把清单和 90 秒模拟串起来，提示中/英/韩/日四语。
- 只加本站正文入口，不改友链真源与友链区块。

## 2026-12-15 · 85417cd · 友链区套用根仓库分类模板

- 站长统一模板：把本站友链区从旧平铺网格换成根仓库的四分类卡片模板——教程·工具·理财 / 安全·维权·应急 / 社会事件·公共议题 / 数据·观察·随笔，左侧 sticky 分类导航（手机端横排），组内按加入时间从旧到新。
- 本站不推本站：剔除指向本站自身的友链卡片，分类计数与导航计数相应减 1；"查看源码"按钮仍指向本站仓库。

- 全量校验通过（friendlinks / friend-cards / i18n / readme-i18n）。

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

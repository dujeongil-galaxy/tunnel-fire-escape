> 语言：**中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
> **CI 推送规则（2026-12-07 新增，长期有效）**：每次推送前必须先在本地跑一遍全量校验、确认所有 CI 检查项全绿，全绿才准推送；禁止推完再补验、等 CI 红了再修——「推完才出问题」会不断触发邮件告警。README 改动也要四语同步后再推。
> **推送硬规则（机器强制，2026-12-07 定）**：本机 `.git/hooks/pre-push` 已装好，推送时自动跑全量校验；任一校验项判红，push 直接被拒——这不是靠自觉，是钩子拦截。禁止用 `--no-verify` 绕过，禁止推完再补验。


# 隧道火灾怎么逃生？前车起火，坐车里等还是下车跑

一份能背下来的隧道起火自救指南：浓烟为什么比火更致命、三秒内怎么决定「进、过、弃」、弃车时钥匙为什么要留在车上、人行横通道在哪、客车起火怎么走。纯静态单页，关掉 JavaScript 也能读。

**在线访问：** https://dujeongil-galaxy.github.io/tunnel-fire-escape/

## 这份指南想回答什么

隧道火灾里，绝大多数人不是被火烧死的，而是被烟呛死的。烟顺着隧道这条长管子往前推，速度接近甚至超过人小跑，吸几口就会失去判断力。所以现场真正的难题不是「敢不敢救火」，而是三个必须在几秒内做完的决定：

1. **还没进洞，洞口冒烟、车道灯亮红叉** —— 不进。
2. **已经在洞里，火在前方但能过去** —— 开近光灯、拉开车距、直接开出去，不停车、不围观、不掉头。
3. **前方堵死、烟已经压过来** —— 熄火弃车，钥匙留在车上、车门不锁，人往火点上风侧跑，进最近的人行横通道。

## 页面包含

| 章节 | 内容 |
| --- | --- |
| 为什么不能等 | 烟气蔓延速度、毒性、隧道没有横向出口、车内挡不住烟 |
| 三秒决策 | 进 / 过 / 弃 三选一，配隧道逃生方向示意图 |
| 下车之后 | 方向、低姿、湿毛巾捂口鼻、贴侧壁摸行、横通道门 |
| 车辆处置 | 钥匙留车上、车门不锁、靠边停、不掉头、不回头拿包 |
| 客车场景 | 应急门、破窗锤敲四角、不挤门口、下车往上风侧走 |
| 五个致命错误 | 车里等、掉头、往火里冲、回头看包、停车围观 |
| 一分钟清单 | 七条可背诵的行动序列 |
| 常见问题 | 坐车里等安全吗 / 钥匙为什么留车上 / 横通道在哪 / 能不能逆行 |

## 关键词与命名

仓库名 `tunnel-fire-escape` 直接用英文高频搜索词组合（tunnel fire escape），页面标题把中文搜索问句前置：**「隧道火灾怎么逃生」「隧道起火怎么办」「前车着火坐车里等还是下车跑」**，正文覆盖「隧道浓烟」「人行横通道」「弃车逃生」「客车起火逃生」等长尾表达。不追冷门词，只用真实有人在搜的问句。

配套 `robots.txt`、`sitemap.xml`、`canonical`、`og:*`、`Article` + `FAQPage` 结构化数据，只按 Google / Bing 的规则做，不针对百度做任何特殊处理。

## 文件结构

```
index.html     单文件自包含页面（内联 CSS、内联 SVG 示意图、JSON-LD）
favicon.svg    站点图标
robots.txt     允许收录并指向 sitemap
sitemap.xml    单页站点地图
.nojekyll      关闭 GitHub Pages 的 Jekyll 处理
README*.md     中 / 英 / 日 / 韩 四语说明
```

## 内容来源与免责

背景事实来自 2026 年 12 月 5 日沈海高速福鼎段吉坑隧道货车起火事故的公开通报（福鼎市应急管理局、新华社）。安全要点为公开交通安全常识整理，仅作科普参考；现场请以消防救援与高速交警指挥为准。

本站不引用、不转载任何短视频内容，页面内也不含视频来源标注。

## 授权

内容可自由转载，转载请注明来源链接。

<!-- FLN:START -->
## 友链

同一账号下的其他项目，内容各自独立，按兴趣自取：

- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [Git 与 GitHub 中文教程](https://github.com/dujeongil-galaxy/git-github-tutorial)
- [隧道火灾逃生模拟](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [Q 宠游戏收藏](https://qpetlover.cn/QPetGamesWeb/)
- [投资理财五个公式](https://github.com/dujeongil-galaxy/investment-formulas)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [关于疼痛的观察笔记](https://dujeongil-galaxy.github.io/crab-pain/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [双休购 · 查公司双休评级](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)
- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [站点首页](https://dujeongil-galaxy.github.io/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [莆田系医院名单](https://dujeongil-galaxy.github.io/putian-hospital-list/)

<!-- FLN:END -->

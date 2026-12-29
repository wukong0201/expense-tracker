# 日常开销 · Expense Tracker

一个个人记账小工具：单文件 HTML，浏览器打开即用，数据只存在你自己的浏览器（localStorage），不上传任何服务器。核心记账完全离线可用；只有收据 OCR 引擎在你点击识别时才从 CDN 按需加载。

A personal expense tracker: a single HTML file that runs in your browser, with all data stored locally (localStorage) and never uploaded anywhere. Core bookkeeping works fully offline; only the receipt OCR engine is loaded from a CDN on demand when you tap "recognize".

## 功能 / Features

- 记一笔：支出/收入、9 个分类（餐饮、买菜与食品、交通、日用品、购物、娱乐、医疗、住房与账单、其他）、日期、店铺与逐行内容
- **多币种**：JPY / CNY / USD / EUR / GBP / KRW / TWD / HKD / AUD / CAD / SGD / THB，每种货币独立统计、独立预算，默认互不换算；符号与小数位按币种规范（JPY、KRW、TWD 无小数）
- **手动汇率视图（可选）**：自己填汇率，把某月各币种支出折算到基准币种看总量。汇率是手动填写的、不是实时汇率，没填的币种不计入
- **收据拍照识别**：上传/拍摄收据 → 浏览器本地 OCR（Tesseract.js，日文/中文/英文）→ 解析店铺、日期、总金额（合計/合计/TOTAL）、明细行 → 填入记账表单待你确认，**绝不自动入账**；把握不大的字段标黄。图片不上传任何服务器。引擎加载失败（离线等）时降级为粘贴文本解析或手动填写。附虚构示例收据 `sample-receipt.svg`
- 月度汇总：分类环形图 + 条形占比，按币种分别统计
- 月预算：按币种设置，达到 80% 提醒、超支标红
- **周报 / 月报**：打开页面时自动检查生成（周一后首次打开生成上周周报，每月 1 日后首次打开生成上月月报），含分类汇总、环比、预算执行（月报）、最大单笔，按币种分开；报告存档在本机历史列表，可导出文本 / JSON / PNG 图片；可开启浏览器通知（页面打开期间有效）；也可手动立即生成
- 历史记录：按月份、分类、关键词筛选，可删除
- 数据管理：JSON 导出备份 / 导入恢复（含报告、汇率、报告设置）、清除示例数据、一键清空
- 手机优先的底部导航界面（记账 / 统计 / 历史 / 报告 / 设置）

- Income/expense entries across 9 categories, with date, merchant and per-item notes
- **12 currencies** (JPY/CNY/USD/EUR/GBP/KRW/TWD/HKD/AUD/CAD/SGD/THB), tracked and budgeted separately with no automatic conversion; symbols/decimals follow each currency's convention
- **Optional manual-FX view**: enter your own rates to see a month's spending converted into a base currency. Rates are manual, not live; currencies without a rate are excluded
- **Receipt photo recognition**: upload/shoot a receipt → in-browser OCR (Tesseract.js, Japanese/Chinese/English) → parsed merchant/date/total/items fill the entry form for your confirmation, **never auto-booked**; low-confidence fields are highlighted. Images never leave the device. If the engine fails to load (offline etc.), it degrades to paste-text parsing or manual entry. A fictional sample receipt (`sample-receipt.svg`) is included
- Monthly summary with a category donut chart and bars, per currency
- Monthly budgets per currency, with 80% and over-budget alerts
- **Weekly/monthly reports**: generated automatically when you open the page after Monday / after the 1st, with category totals, period-over-period change, budget execution (monthly) and largest expense, per currency; archived locally, exportable as text/JSON/PNG; optional browser notifications while the page is open; manual generation anytime
- History filtering, JSON backup/restore, sample-data clearing, full reset
- Mobile-first bottom-tab UI

## 使用 / Usage

直接用浏览器打开 `index.html` 即可记账，无需安装。首次打开会载入一组虚构示例数据（界面有「示例数据」标记），在「设置」里可以一键清除。收据识别首次使用需联网下载 OCR 引擎与语言包（浏览器会缓存），识别本身在本机完成。

Just open `index.html` in a browser. Fictional sample entries load on first run (marked 示例数据) and can be cleared in Settings. Receipt OCR needs network once to download the engine/language data (cached afterwards); recognition itself runs locally.

## 局限 / Limitations

- **OCR 准确率有限**：光线、角度、褶皱、热敏纸褪色都会影响结果。解析出的金额、日期、店铺、明细都只是候选，务必逐项核对（标黄字段尤其）再保存；本工具不会自动入账。
- **周报/月报不是真定时推送**：纯静态页面没有服务器，你关掉页面时它不会在后台生成或推送报告。实现是「打开页面时检查补生成 + 存档 + 可选通知」。错过周一/1 日也没关系，下次打开会补上最近一期（空期不生成报告）。
- **汇率非实时**：折算视图只用你手动填的汇率，过期汇率会让折算总额失真；各币种原始统计不受影响。

- **OCR accuracy is limited** by lighting, angle and faded thermal paper. Parsed values are candidates only — always verify (especially highlighted fields) before saving; nothing is auto-booked.
- **Reports are not true scheduled pushes**: a static page has no server and cannot run while closed. Reports are generated and archived when you next open the page, with optional notifications. Missed periods are caught up for the most recent week/month (empty periods are skipped).
- **FX rates are manual**, not live; stale rates skew only the converted view, never the per-currency records.

## 自托管后端接口占位 / Self-hosted backend placeholder

想要真定时推送（关页面也生成并推送周报/月报），需要自托管一个小后端。建议接口（本仓库未实现，仅占位说明）：

- `POST /api/reports` — 接收报告 JSON（与本工具导出的报告 JSON 同构：`type`、`key`、`label`、`start`、`end`、`byCurrency[]`），需鉴权（如 Bearer token），服务端按 `key` 去重存档
- 服务端 cron：每周一 08:00、每月 1 日 08:00 检查当期报告是否已收到，未收到则通过你选的渠道（邮件/推送服务）提醒打开页面生成，或由服务端基于同步的账目数据直接生成
- 账目同步如需实现，另设 `PUT /api/backup` 接收本工具导出的 JSON 备份，同样需鉴权与加密传输

For true scheduled delivery, self-host a small backend: accept report JSON at `POST /api/reports` (same shape as this app's report export, authenticated, deduped by `key`), run a cron on Monday / the 1st to check and notify via your channel of choice, and optionally accept backups at `PUT /api/backup`. Not implemented in this repo — placeholder only.

## 说明 / Notes

这是个人记账工具的脱敏开源版。附近超市优惠采集依赖外部服务，未包含；收据识别、周报/月报、多币种按浏览器端可实现的方式加入（见上文局限）。示例中的店铺、金额、日期、收据均为虚构。

This is a sanitized open-source edition of a personal expense tracker. Nearby supermarket deal collection depends on external services and is not included; receipt recognition, weekly/monthly reports and multi-currency support are implemented browser-side (see Limitations). All sample merchants, amounts, dates and the sample receipt are fictional.

## License

MIT

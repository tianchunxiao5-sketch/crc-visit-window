# CRC Visit Window Calculator · 访视窗口计算器

A single-file, offline tool for clinical research coordinators (CRCs) to compute
subject visit windows from a first-dose date (Day 1).

单文件、离线可用的访视窗口计算工具，供临床研究协调员（CRC）按首剂日（Day 1）
计算受试者各访视节点的目标日与窗口。

## Why

Visit scheduling mistakes usually come from three places: counting Day 1 wrong,
forgetting the ± window, and landing the target date on a weekend. This tool
makes all three explicit.

访视排期出错通常来自三处：Day 1 数错、忘了 ± 窗口、目标日撞上周末。
本工具把这三件事都摆到明面上。

## Features

- Anchor on first-dose date (Day 1); target date = Day 1 + offset days
- Fully configurable visit nodes (name / offset / ± window), saved in localStorage
- Weekend targets highlighted; in-window / opening-soon / overdue status
- One-click CSV export for the follow-up tracking table
- Printable visit checklist: print view shows only the checklist (subject code,
  Day 1, print date, and the node / target / window / status table)
- Batch calculation for multiple subjects: one `code,Day 1` per line (tab-
  separated paste from Excel works), sharing the same node configuration,
  with batch CSV export
- No server, no upload: all data stays in your browser. Use de-identified
  subject codes only.

- 以首剂日为 Day 1，目标日 = Day 1 + 偏移天数
- 节点可自由增删改（名称 / 偏移 / ± 窗口），保存在浏览器本地
- 目标日撞周末高亮；窗内 / 即将开窗 / 已超窗状态一目了然
- 一键导出 CSV，可贴入随访跟踪表
- 访视清单打印：打印时只输出清单本身（脱敏编号、首剂日、打印日期与节点/目标日/窗口/状态表），输入区和按钮自动隐藏
- 多受试者批量计算：每行一个「脱敏编号,首剂日」（支持从 Excel 粘贴制表符分隔），共用同一套节点配置，批量结果可导出 CSV
- 无服务器、不上传：数据只存本地浏览器。编号请用脱敏筛选号。

## Usage

Open `index.html` in any browser. Enter the subject code and first-dose date,
adjust the node table to your protocol, and read the windows.

用任意浏览器打开 `index.html`，填筛选号与首剂日，按方案调整节点表即可。

The preset nodes (V2 +13±3 … V8 +167±7) are a generic example from a
titration-style protocol — always replace them with your own protocol's
schedule. This tool only does date arithmetic; it does not replace the
protocol or source-data verification.

预置节点（V2 +13±3 … V8 +167±7）只是滴定类方案的通用示例，
请务必换成自己项目的方案排期。本工具只做日期计算，
不替代方案原文与源数据核对。

## License

MIT

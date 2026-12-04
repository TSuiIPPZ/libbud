# 萌字台 · LitBud

> 一个单文件、零依赖、在电脑浏览器里用的宝宝识字启蒙工作台。

萌字台（LitBud）是一款面向 3–6 岁宝宝的汉字 / 字母启蒙工具。整个应用是**一个 HTML 文件**，在电脑上双击即可用任意浏览器打开。无需联网、无需安装、无账号——宝宝的学习数据只存在你自己的电脑里。

**LitBud** is a single-file, zero-dependency literacy workbench for toddlers (ages 3–6). The whole app is one HTML file with everything inlined — no CDN, no build step, no account. Just open it in any desktop browser. All data stays on the user's own computer.

---

## ✨ 特性 / Features

- 💻 **单文件零依赖 / Single-file, zero-dependency**：所有 CSS / JS / 图标 / 插画全部内联，不引用任何外部 CDN、字体或图表库，离线可用。
- 🗂️ **宝宝 / 家长双模式 / Kid & Parent modes**：家长模式用 4 位密码保护，可看学情、管奖励、导出备份。
- 🃏 **翻转识字卡片 / Flip cards**：点击翻面看释义，跟读用浏览器原生的 Web Speech API 朗读（中英文分别音色）。
- 📅 **学习日历 / Learning calendar**：按月记录每天完成量，与真实进度、清空 / 重置操作实时联动。
- 🌟 **小红花 + 奖励兑换 / Sticker rewards**：完成任务得花，申请奖励走「申请 → 确认兑换」状态机。
- 💾 **本地存储 + 备份 / Local storage & backup**：数据存浏览器 `localStorage`，支持一键导出 / 导入 JSON 备份。

---

## 📸 截图预览 / Screenshots

### 主界面（宝宝模式）

<img src="img/progress.png" alt="主界面 - 今日任务与学习进度" width="780">

<p align="center"><i>打开即见「今天要处理」区域，逾期项标红可一键补学；下方展示学习进度总览。</i></p>

### 🔤 翻转识字卡

<img src="img/han.png" alt="汉字翻转卡" width="780">

<p align="center"><i>点击卡片翻转看释义和组词，学会点「我会啦 🌸」，不会点「💪 还不会」。已学会的卡片自动标记完成。</i></p>

### 🔡 英文字母卡

<img src="img/letter.png" alt="英文字母卡" width="780">

<p align="center"><i>字母同样做成翻转卡片，配单词跟读（Web Speech API 自动朗读），中英文双语启蒙。</i></p>

### 🌸 小红花 + 奖励商城

<img src="img/flower.png" alt="小红花奖励商城" width="780">

<p align="center"><i>完成任务得小红花，攒够朵数申请兑换奖励（动画片/冰淇淋/公园…），走「申请→确认」状态机。</i></p>

### 👨‍👩‍👧 家长模式 · 总览

<img src="img/overview.png" alt="家长概览面板" width="780">

<p align="center"><i>5 大分区（概览 / 学情 / 日历 / 设置 / 数据），右上角一键返回宝宝模式。</i></p>

### 📊 家长模式 · 学情统计

<img src="img/statistic.png" alt="学情数据统计" width="780">

<p align="center"><i>逐字 / 逐字母追踪掌握状态、对错次数，薄弱项自动排到前面优先复习。</i></p>

---

## 🚀 快速开始 / Quick Start

1. 下载仓库中的入口 HTML（`index.html`）。
2. 在电脑上用任意现代浏览器（Chrome / Edge / Safari / Firefox）双击打开即可使用。

> 说明：本工具主要面向电脑端使用。手机浏览器直接打开本地 HTML 文件不便，如需在手机上看，建议先在电脑上打开、或把文件传到支持本地文件的文件管理器。

> 提示：首次打开是示例数据，进入家长模式点「清空示例」即可开始真实使用。

1. Download the entry HTML from this repo (`index.html`).
2. Open it in any modern **desktop** browser (Chrome / Edge / Safari / Firefox) by double-clicking.

> Note: LitBud is designed for desktop use. Opening a local HTML file on a phone browser is inconvenient, so a desktop is recommended.

> Tip: the app ships with demo data. Go to Parent mode and tap "清空示例 / Clear demo" to start real use.

---

## 🧱 技术说明 / Tech Notes

| 项目 / Item         | 说明 / Detail                               |
| ----------------- | ----------------------------------------- |
| 形态 / Form         | 单文件 HTML（零构建）                             |
| 依赖 / Dependencies | 无（零外链）                                    |
| 存储 / Storage      | 浏览器 `localStorage`（key 前缀 `wb_literacy_`） |
| 朗读 / TTS          | Web Speech API（`speechSynthesis`）         |
| 适配 / Responsive   | PC / 移动端响应式，移动端底部导航 + 顶部吸顶 Tab            |
| 图表 / Charts       | 手写内联 SVG（环形进度、柱状、饼图等）                     |

---

## 🔒 隐私与安全 / Privacy & Security

- **数据完全本地 / Data stays local**：所有学习记录、小红花、兑换只存在你本机浏览器，不会上传任何服务器。
- **家长密码是防误触，不是真加密 / Parent PIN is anti-misclick, not real encryption**：密码以明文形式存于本机 `localStorage`，仅用于避免宝宝误入家长模式。请勿把它当作高安全级别的密码。
- **开源即模板 / Open source = template**：仓库里的 HTML 是空模板（含示例数据），你自己的学习数据不会进入代码仓库。

---

## 🗺️ 路线图 / Roadmap

欢迎 Issue 和 PR。可改进方向：

- [ ] 更多字库 / 自定义字卡（More word lists / custom cards）
- [ ] 多宝宝档案（Multi-child profiles）
- [ ] 学习报告导出 CSV / PDF（Export reports）
- [ ] 深色模式（Dark mode）

---

## 📄 许可证 / License

[MIT](./LICENSE) © 2026 Yuan

Permission is hereby granted, free of charge, to any person obtaining a copy of this software. See the [LICENSE](./LICENSE) file for the full text.

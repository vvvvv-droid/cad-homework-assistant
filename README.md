# CAD Homework Assistant

Turn messy CAD requests into itemized quotes, missing-spec checklists, and trackable orders in under 60 seconds.

A quoting desk for freelance CAD drafters: paste a client's request (Chinese or English), and it parses the job, flags what's missing, and produces a price quote you can copy and send back.

把客户一团乱的 CAD 需求，变成条目化报价、缺项清单和可追踪订单——60 秒内搞定。

## Features / 功能

- **Bilingual request parsing / 中英双语解析** — Understands requests in Chinese and English, including Chinese numerals （三张、十二张） and mixed formats.
- **Missing-spec radar / 缺项雷达** — Flags unspecified details (units, sheet size, target CAD software and version, fonts, deadline) before you quote, so you don't price a job blind.
- **Itemized 4-tier pricing / 四档条目化报价** — Quote ranges with a per-item breakdown, not a single magic number.
- **One-click quote copy / 一键复制报价单** — Copy the finished quote and paste it straight back to the client.
- **Local order tracking / 本地订单追踪** — Orders are saved in `localStorage` only. No backend, no account, no payment.
- **Share links / 分享链接** — Encode a quote into a URL fragment and share it.
- **Reference-image checks / 参考图校验** — Attach reference images with basic validation and preview.
- **Bilingual UI / 双语界面** — English by default, one-tap switch to Chinese.

## Run it / 运行

It's a single self-contained HTML file with no dependencies and no build step:

```bash
# just open it
open index.html

# or serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

单文件、零依赖、无构建步骤，直接用浏览器打开 `index.html` 即可。

## How it works / 实现

- Vanilla HTML/CSS/JavaScript in one file (`index.html`), no frameworks.
- A local rule engine parses the request text — no API calls, nothing leaves the browser.
- Orders and drafts persist in `localStorage`; refreshing restores your input and quote.

## Background / 背景

Built for the [Merry Shipmas](https://app.merryshipmas.com) Open Build hackathon (December 2026), based on real freelance CAD drafting work: clients send vague requests, and quoting them accurately takes longer than it should.

为 Merry Shipmas 线上黑客松（2026 年 12 月）而作，源于真实的 CAD 代画接单经验：客户需求写得越乱，报价越容易出错。

## License / 许可

[MIT](LICENSE)

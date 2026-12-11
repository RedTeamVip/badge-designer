# ID Badge Designer

**Design and print a convincing photo ID or access badge for under $5, instead of buying an $800 badge printer.**

A single-file, browser-based badge designer. No install, no account, no internet required after the page loads. Everything runs locally in your browser and nothing you type or upload ever leaves your machine.

[![Live tool](https://img.shields.io/badge/Live_tool-redteam.vip-2ea44f?style=for-the-badge)](https://redteam.vip/id-badge-designer/)
[![Read the User Manual](https://img.shields.io/badge/%F0%9F%93%96_Read_the_User_Manual-0969da?style=for-the-badge)](docs/MANUAL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

![The ID Badge Designer interface](docs/images/interface.png)

> **Authorized use only.** This tool is built for physical security professionals doing authorized red team assessments, penetration tests, and security research under a signed scope of work, and for training, props, and demonstrations. Impersonating a real company, agency, or person to gain access you are not authorized to have is a crime in most places. Only make badges for organizations and engagements you have written permission to test. You are responsible for how you use it.

## Why

A commercial PVC card printer runs $800 and up, before ribbons, blank cards, and cleaning kits. For most assessments you do not need one. You need a badge that looks right at arm's length and survives a glance from a guard or an employee holding a door.

This tool prints that badge for the cost of a sheet of label paper and a blank card:

- **Full-sheet label (sticker) paper:** roughly $0.30 to $0.60 per sheet, and one sheet prints up to nine badges.
- **Blank PVC CR80 card:** roughly $0.10 to $0.25 each in bulk.

Design the badge, print it at true CR80 size onto label paper, cut it out, and stick it to a blank PVC card. Total cost per badge lands well under $5, with gear you already own.

## Features

- **True CR80 sizing** (2.125 by 3.370 in) with a one-click **Print Badge** button that forces 100% scale and zero margins, plus a per-printer **export calibration** so the print matches a real card.
- **Nine independent slots**, so you can lay out a whole team and print them all on one sheet, each badge its own design.
- **Template library** covering corporate, security and access, field service, medical, education, and event badges.
- **Full design control:** headshot, company logo, custom artwork, free text, twelve built-in fonts, accent and background colors, brand overrides, and a worn/aged look.
- **Access-card elements:** barcodes, QR codes, an IC chip graphic, lanyard slot, and borders.
- **Works fully offline.** All fonts and the QR generator are inlined, so the whole tool renders identically with no internet.
- **Private by design.** No server, no account, no analytics, no outbound connections. Your designs and uploads stay in your browser.

## Quick start

1. Open [redteam.vip/id-badge-designer](https://redteam.vip/id-badge-designer/), or download `id-badge-designer.html` from this repo and open it in any browser.
2. Pick a **Template**, fill in the name, title, ID, and dates, and add a headshot and logo.
3. Click **Print Badge**, set **Scale 100%** and **Margins None** on **Letter** paper.
4. Print onto full-sheet label paper, cut out the badge, and stick it to a blank PVC card.

Full walkthrough, including true-size printing, calibration, and sticker-to-PVC assembly, is in the [User Manual](docs/MANUAL.md).

## Offline and self-contained

The entire tool is one HTML file. Save it to your laptop and run it with no network at all. On an engagement you can work from a hotel or a client site without making any outbound requests.

## License

MIT. See [LICENSE](LICENSE). A badge you create is yours; use it only where you are authorized to.

---

Built by [Red Team LLC](https://redteam.vip) for the physical security community.

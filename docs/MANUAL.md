# ID Badge Designer: User Manual

A single-file, browser-based tool for designing and printing photo ID and access badges. No install, no account, no internet required after the page loads. Everything runs locally in your browser and nothing you type or upload ever leaves your machine.

**Live tool:** https://redteam.vip/id-badge-designer/

![The ID Badge Designer interface: design controls on the left, a live true-size badge preview on the right.](images/interface.png)

> **Authorized use only.** This tool is built for physical security professionals doing authorized red team assessments, penetration tests, and security research under a signed scope of work, and for training, props, and demonstrations. Impersonating a real company, agency, or person to gain access you are not authorized to have is a crime in most places. Only make badges for organizations and engagements you have written permission to test. You are responsible for how you use it.

---

## Contents

- [The point: a real badge for under $5](#the-point-a-real-badge-for-under-5)
  - [Cost compared to a badge printer](#cost-compared-to-a-badge-printer)
  - [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Printing at true size (read this first)](#printing-at-true-size-read-this-first)
  - [Why scale is everything](#why-scale-is-everything)
  - [Print Badge button vs Download](#print-badge-button-vs-download)
  - [Browser print settings](#browser-print-settings)
  - [Export calibration: dialing in true size](#export-calibration-dialing-in-true-size)
  - [Printing one badge vs a full sheet of nine](#printing-one-badge-vs-a-full-sheet-of-nine)
- [Assembly: sticker to PVC card](#assembly-sticker-to-pvc-card)
- [Designing a badge](#designing-a-badge)
  - [Templates](#templates)
  - [Slots: designing one to nine badges](#slots-designing-one-to-nine-badges)
  - [Badge font](#badge-font)
  - [Colors, brand, and worn look](#colors-brand-and-worn-look)
  - [Orientation and grid](#orientation-and-grid)
  - [Uploads: custom design, logo, headshot](#uploads-custom-design-logo-headshot)
  - [Adding images and logos](#adding-images-and-logos)
  - [Adding text](#adding-text)
  - [Barcodes, QR codes, IC chips, and borders](#barcodes-qr-codes-ic-chips-and-borders)
- [Saving your work](#saving-your-work)
- [Working offline](#working-offline)
- [Privacy and security](#privacy-and-security)
- [Troubleshooting](#troubleshooting)

---

## The point: a real badge for under $5

A commercial PVC card printer runs $800 and up, before you buy ribbons, blank cards, and cleaning kits. For most assessments you do not need one. You need a badge that looks right at arm's length and survives a glance from a guard or an employee holding a door.

This tool lets you print that badge for the cost of a sheet of label paper and a blank card:

- **Full-sheet label (sticker) paper:** roughly $0.30 to $0.60 per sheet, and one sheet prints up to nine badges.
- **Blank PVC CR80 card:** roughly $0.10 to $0.25 each in bulk.

You design the badge here, print it at true CR80 size onto label paper, cut it out, and stick it to a blank PVC card. Total cost per badge lands under $5, usually well under, with gear you already own.

### Cost compared to a badge printer

| | Badge printer route | This tool |
| --- | --- | --- |
| Up-front cost | $800+ printer, plus ribbons and software | $0, runs in your browser |
| Per-badge cost | Card + ribbon panels + maintenance | Sticker paper + blank card, under $5 |
| Lead time | Order hardware, set it up | Design and print in minutes |
| Portability | A printer to haul or ship | Any laptop and any office printer |
| Internet needed | Often, for software or licensing | None after the page loads |

The trade-off is that a sticker-on-PVC badge is not a true dye-sublimation card. Up close, under good light, a trained eye can tell. For most access scenarios, where the badge is seen briefly and from a distance, it does the job.

### What you need

- A laptop or desktop with a modern browser (Chrome, Edge, Firefox, or Safari).
- Any color inkjet or laser printer.
- **Full-sheet label paper**, also sold as full-sheet sticker paper or shipping-label paper. Matte or glossy both work; glossy reads more like a plastic card.
- **Blank PVC CR80 cards**, the standard credit-card size (2.125 by 3.370 inches). Sold in packs of 100 for a few dollars.
- Optional: a slot punch (for a lanyard hole), a corner rounder, and a laminator or self-laminating pouch for a tougher finish.

---

## Quick start

1. Open the tool at https://redteam.vip/id-badge-designer/.
2. Pick a **Template** from the dropdown (start with Corporate Standard or one of the field-service presets).
3. Fill in the name, title, ID number, and dates, and upload a headshot and a company logo if you have them.
4. Click **🖨 Print Badge**. In the print dialog set **Scale to 100%** and **Margins to None**, on **Letter** paper. (More on this below. It matters.)
5. Load your label paper, print, cut out the badge, and stick it to a blank PVC card.

That is the whole loop. The rest of this manual makes each step better.

---

## Printing at true size (read this first)

This is the one step people get wrong, so it comes before the design features. If the badge prints even slightly scaled, it will not match a real CR80 card and the whole thing falls apart.

![The "Before you print" reminder: Scale 100%, Margins None, Paper Letter.](images/print-tip.png)

### Why scale is everything

A real ID badge is a CR80 card: **2.125 inches wide by 3.370 inches tall**. Access-card slots, lanyard clips, badge holders, and the muscle memory of every person who handles badges all assume that exact size. If your print comes out at 94% or 103% because the printer "fit it to the page," it will sit wrong in a holder and look off next to a genuine card.

The tool renders the badge at true CR80 size. Your job is to stop the printer from resizing it.

### Print Badge button vs Download

There are two ways out of the tool, and they serve different needs:

![The export controls: Print Badge, Download (1 Badge), Download (All 9), and the true-size reminder.](images/print-panel.png)

- **🖨 Print Badge** opens a print window that is locked to Letter paper with zero margins and the badge at 100%. This is the fastest correct path. Use it unless you have a reason not to.
- **Download** saves a PNG of the full Letter sheet with the badge placed at true size. Use this when you want to print later, print from another machine, or keep a file. When you print the PNG, you still have to set 100% scale and no margins yourself.

Both routes also show a short reminder before they run: **Scale 100%, Margins None, Paper Letter.** You can tick "do not show this again" once you have it memorized.

### Browser print settings

In the print dialog, set these three things every time:

- **Scale: 100%** (not "Fit to page," not "Shrink to fit"). This is the critical one.
- **Margins: None** (or Minimum if your printer refuses None).
- **Paper size: Letter** (8.5 by 11 inches).

If your printer forces a small margin and clips the edge, nudge margins to Minimum and the badge will still print at the correct size, just with a little more white space around it.

### Export calibration: dialing in true size

Printers vary. Some lay down ink very slightly larger or smaller than the file says. The tool has an **Export calibration %** setting (default 102%) to correct for this on your specific printer.

To calibrate once:

1. Print a badge at the default calibration.
2. Lay it on top of a real CR80 card, or measure it with a ruler. It should be 2.125 by 3.370 inches.
3. If it printed a hair large, lower the calibration a point or two. If it printed small, raise it. Reprint and check.

Once you find the number that matches a real card on your printer, leave it there. You only do this once per printer.

### Printing one badge vs a full sheet of nine

- **Download Badge** (single) places one badge on the sheet.
- **Download All 9** places whatever you have designed across slots 1 through 9 onto one sheet, each at true size, with crop marks. Empty slots are left blank.

This is how you print a whole team at once: design each person in their own slot, then print the sheet one time. Each badge comes out as its own design, so five different people print as five different badges, not five copies of one.

---

## Assembly: sticker to PVC card

1. Print the badge at true size onto full-sheet label paper.
2. Cut it out just inside the crop marks. A paper trimmer gives cleaner edges than scissors.
3. Peel the label backing and line the top-left corner up with the corner of a blank PVC card. Lay it down slowly from one edge to the other so you do not trap air bubbles.
4. Press it flat, working from the center out. A credit card or a bone folder helps seat it.
5. Optional: round the corners with a corner punch, add a lanyard hole with a slot punch, and run it through a laminator or a self-laminating pouch for a tougher, shinier finish that reads more like a real card.

If your badge is double-sided, print the back on a second label and apply it to the other face, lining up the edges before pressing.

---

## Designing a badge

![A finished badge in the preview: accent header, photo area, name, title, ID number, and dates.](images/badge.png)

### Templates

The **Template** dropdown loads a complete starting layout. There are families for corporate, security and access, field service (telecom, security systems, IT, facilities), medical, education, and events, plus plain layouts with accent bands and stripes. Pick the one closest to your target, then edit from there. Switching templates resets the current slot's layout, so choose before you fine-tune.

### Slots: designing one to nine badges

Across the top are **nine slots**. Each slot holds its own independent badge design. Click a slot to switch to it; the one with the outline is the active slot you are editing.

![The nine slots: slot 1 holds a finished badge, slots 2 through 9 are empty and ready for more designs.](images/slots.png)

- **Duplicate** copies the current slot into the next open one, handy for a team that shares a layout but differs by name and photo.
- **Clear Slot** empties the active slot.
- **Clear All** empties every slot.

Design each person in their own slot, then use **Download All 9** to print the whole set on one sheet.

### Badge font

The **Badge font (sets all text)** dropdown changes the typeface across the whole badge at once. The list covers twelve common corporate and ID fonts (DM Sans, Roboto, Open Sans, Lato, Montserrat, Poppins, Nunito, Raleway, Source Sans, PT Sans, Oswald, Merriweather) plus a System default. All of them are built into the tool, so they render the same whether or not you have internet. Match the font to the organization you are modeling; most badge text is a clean sans-serif.

### Colors, brand, and worn look

- **Custom accent** sets the badge's accent color (header bands, rails, stripes).
- **Background** sets the card background.
- **Override brand colors with Accent** forces your accent color over a template's built-in brand palette.
- **Worn / Aged look** adds subtle wear so a brand-new print does not look suspiciously pristine. Useful when the story is that the badge has been clipped to a lanyard for a year.

### Orientation and grid

- **Orientation** switches the card between Vertical (portrait) and Horizontal (landscape).
- **Snap to grid** keeps elements aligned as you drag them. A smaller grid value gives finer control; a larger one keeps things tidy.

### Uploads: custom design, logo, headshot

Three upload slots feed the badge:

- **Custom Design** drops in a full badge artwork you made elsewhere, if you want to use the tool only for sizing and printing.
- **Company Logo** places a logo, which you can then move and resize.
- **Headshot Photo** adds the ID photo. Toggle it on and off with the checkbox next to the slot.

Everything you upload is processed in your browser and never uploaded anywhere.

### Adding images and logos

**Add Image / Logo** places an image you can position freely. With an element selected, the controls let you set its **Shape** (rounded or square), corner **Radius**, **Flip** horizontally or vertically, and **Rotate** by degrees. Use this for seals, watermarks, or a second logo.

### Adding text

**Add Text** drops a new text element onto the badge. Click it to edit the words, then position it. Combine text elements for things a template does not cover: a department line, a clearance level, a barcode caption.

### Barcodes, QR codes, IC chips, and borders

Along the bottom are the pieces that make a badge read as an access card:

- **Barcode** adds a 1D barcode.
- **QR Code** adds a QR code, generated locally in the tool.
- **IC Chip** adds a smart-card chip graphic, the gold contact pad seen on many access cards.
- **Slot** adds a lanyard slot graphic.
- **Border** adds a card border.

These are visual elements. They make the badge look the part; they do not program a working access credential.

---

## Saving your work

- **Save** stores your current design so you can come back to it.
- **Presets** loads saved starting points.
- **Undo** and **Redo** step through your recent changes.

Because everything lives in your browser, keep your own copy of anything important by using **Download** to save the PNG. For a team you print often, save the layout and reload it rather than rebuilding it each time.

---

## Working offline

The entire tool is one self-contained HTML file. All twelve fonts and the QR code generator are built in, so once the page has loaded you can disconnect from the internet and everything still renders and prints exactly the same. This matters on engagements where you are working from a hotel, a client site, or anywhere you would rather not be making outbound requests.

You can also save the page to your laptop (right-click, Save Page As, or just keep the HTML file) and run it with no network at all.

---

## Privacy and security

Nothing you do in this tool is sent anywhere. There is no server, no account, and no analytics. The design, the names, the photos you upload, and the finished badge all stay in your browser's memory and on your own disk. The tool is locked down so it cannot make outbound network connections at all. Close the tab and the working data is gone unless you saved it yourself.

---

## Troubleshooting

**The printed badge is the wrong size.**
The printer scaled it. Set **Scale to 100%** and **Margins to None** in the print dialog. If it is still off, measure the print against a real CR80 card (2.125 by 3.370 inches) and adjust **Export calibration %** until it matches, then leave that number set for your printer.

**The edges get cut off.**
Your printer has a hard margin it will not print inside. Set margins to **Minimum** instead of None. The badge keeps its true size; you just get a little more white border to trim.

**Colors look dull or wrong.**
Inkjet and laser printers render color differently from a screen, and matte paper mutes color more than glossy. Try glossy label paper, and if your printer driver has a "vivid" or "photo" color mode, use it.

**The photo or logo looks blurry.**
Upload a higher-resolution image. Small images stretched to fill a space will look soft when printed.

**Fonts or the QR code did not load.**
They are built in, so this should not happen even offline. If something looks wrong, do a full reload of the page (Ctrl+Shift+R or Cmd+Shift+R) to clear a stale cache.

**I printed nine badges but they are all the same.**
Make sure you designed each person in a **separate slot** before using Download All 9. The sheet prints whatever is in each slot; empty slots print blank.

---

*ID Badge Designer v4 · © Red Team LLC · redteam.vip*

# ID Badge Designer: User Manual

**v4, desktop edition**

This manual walks through the Badge Designer the way you will actually use it: on a computer, start to finish, from a blank card to a printed badge you can clip to a lanyard. Every screenshot is from the live tool, and the numbered arrows on each image match the numbered list under it.

**Live tool:** https://redteam.vip/id-badge-designer/

> **About the screenshots.** Everything shown is demo content. "John Smith / Software Engineer / EMP-004521" is invented and the photo is a placeholder. Design only badges you are authorized to make.

> **Authorized use only.** This tool is built for physical security professionals doing authorized red team assessments, penetration tests, and security research under a signed scope of work, and for training, props, and demonstrations. Impersonating a real company, agency, or person to gain access you are not authorized to have is a crime in most places. Only make badges for organizations and engagements you have written permission to test. You are responsible for how you use it.

---

## Contents

- [1. Before you start](#1-before-you-start)
  - [What you need](#what-you-need)
  - [The cost case](#the-cost-case)
- [2. The workspace](#2-the-workspace)
- [3. Design the badge](#3-design-the-badge)
  - [Templates, colors, and look](#templates-colors-and-look)
  - [Font, orientation, and grid](#font-orientation-and-grid)
- [4. Add photos, logos, and artwork](#4-add-photos-logos-and-artwork)
- [5. Add text and access-card elements](#5-add-text-and-access-card-elements)
- [6. Print a team: the nine slots](#6-print-a-team-the-nine-slots)
- [7. Print at true size](#7-print-at-true-size)
  - [The print reminder](#the-print-reminder)
  - [Export calibration](#export-calibration)
  - [One badge or a full sheet](#one-badge-or-a-full-sheet)
- [8. Assemble: sticker to PVC card](#8-assemble-sticker-to-pvc-card)
- [9. Save your work](#9-save-your-work)
- [10. Work offline](#10-work-offline)
- [11. Privacy and security](#11-privacy-and-security)
- [12. Troubleshooting](#12-troubleshooting)

---

## 1. Before you start

A commercial PVC card printer runs $800 and up, before ribbons, blank cards, and cleaning kits. For most assessments you do not need one. You need a badge that looks right at arm's length and survives a glance from a guard or an employee holding a door. This tool prints that badge for the cost of a sheet of label paper and a blank card.

### What you need

- A laptop or desktop with a modern browser (Chrome, Edge, Firefox, or Safari).
- Any color inkjet or laser printer.
- **Full-sheet label paper**, also sold as full-sheet sticker paper or shipping-label paper. Matte or glossy both work; glossy reads more like a plastic card.
- **Blank PVC CR80 cards**, the standard credit-card size (2.125 by 3.370 inches). Sold in packs of 100 for a few dollars.
- Optional: a slot punch for a lanyard hole, a corner rounder, and a laminator or self-laminating pouch for a tougher finish.

### The cost case

| | Badge printer route | This tool |
| --- | --- | --- |
| Up-front cost | $800+ printer, plus ribbons and software | $0, runs in your browser |
| Per-badge cost | Card + ribbon panels + maintenance | Sticker paper + blank card, under $5 |
| Lead time | Order hardware, set it up | Design and print in minutes |
| Portability | A printer to haul or ship | Any laptop and any office printer |
| Internet needed | Often, for software or licensing | None after the page loads |

The trade-off is that a sticker-on-PVC badge is not a true dye-sublimation card. Up close, under good light, a trained eye can tell. For most access scenarios, where the badge is seen briefly and from a distance, it does the job.

---

## 2. The workspace

When you open the tool you get a control panel on the left and a live, true-size preview of the badge on the right. Everything you change on the left updates the preview instantly.

![The Badge Designer workspace, with the control panel on the left and the live preview on the right](images/01-workspace.png)

1. **Toolbar.** Undo, redo, and save or load a named preset.
2. **Slots.** Nine independent badge designs. The highlighted one is the badge you are editing.
3. **Template.** The starting layout for the current badge.
4. **Design controls.** Colors, fonts, uploads, text, and access-card elements, covered in the next sections.
5. **Live preview.** The badge at true CR80 size. This is exactly what prints.
6. **Print and download.** Send the badge to your printer or save it as a PNG.

---

## 3. Design the badge

### Templates, colors, and look

Start from a template, then adjust the colors and finish to match your target.

![Template, color, font, orientation, and look controls](images/02-design.png)

1. **Template.** Loads a complete starting layout. Families cover corporate, security and access, field service, medical, education, and events. Switching templates resets the current slot's layout, so choose before you fine-tune.
2. **Custom accent.** The badge's accent color: header bands, rails, and stripes.
3. **Background.** The card background color.
4. **Override brand colors with Accent.** Forces your accent color over a template's built-in brand palette.
5. **Worn / Aged look.** Adds subtle wear so a fresh print does not look suspiciously pristine.
6. **Badge font.** Sets the typeface across the whole badge. Twelve common ID fonts plus a system default, all built in so they render the same offline.
7. **Orientation.** Switches the card between vertical (portrait) and horizontal (landscape).
8. **Snap to grid.** Keeps elements aligned as you drag them. A smaller value gives finer control.

### Font, orientation, and grid

These three (items 6, 7, and 8 above) shape the overall layout. Most badge text is a clean sans-serif, so match the font to the organization you are modeling, keep the orientation vertical unless the real badge is landscape, and leave snapping on while you place elements.

---

## 4. Add photos, logos, and artwork

Everything you upload is processed in your browser and never sent anywhere.

![Upload rows, quick field buttons, add-image, and image adjustment controls](images/03-images.png)

1. **Upload rows.** File pickers for a full **Custom Design** (a badge you made elsewhere), a **Company Logo**, and a **Headshot Photo**. The checkbox next to the headshot toggles it on and off.
2. **Quick field buttons.** Jump straight to replacing the headshot, background, or logo.
3. **Add Image / Logo.** Drops in an extra image you can position freely, for a seal, watermark, or a second logo.
4. **Selected-image tools.** With an image selected, set its shape (square, rounded, circle), corner radius, flip it horizontally or vertically, and rotate it.

Upload high-resolution images. Small images stretched to fill a space look soft when printed.

---

## 5. Add text and access-card elements

These are the pieces that make a badge read as a real access card. They are visual elements: they make the badge look the part, they do not program a working credential.

![Add Text and the access-card element buttons](images/04-elements.png)

1. **Add Text.** Drops a new text element onto the badge. Click it to edit the words, then position it. Use it for a department line, a clearance level, or anything a template does not cover.
2. **Slot.** Adds a lanyard slot graphic.
3. **Barcode.** Adds a 1D barcode.
4. **QR Code.** Adds a QR code, generated locally in the tool.
5. **IC Chip.** Adds a smart-card chip graphic, the gold contact pad seen on many access cards.
6. **Border.** Adds a card border.

---

## 6. Print a team: the nine slots

Each slot holds its own independent badge. This is how you lay out a whole team and print them on a single sheet.

![The nine slots and the Duplicate, Clear Slot, and Clear All buttons](images/05-slots.png)

1. **Slot strip (1 to 9).** Click a slot to switch to it. The one with the outline is the badge you are editing.
2. **Duplicate.** Copies the current slot into the next empty one, handy for a team that shares a layout but differs by name and photo.
3. **Clear Slot.** Empties the active slot.
4. **Clear All.** Empties every slot.

Design each person in a separate slot, then use **Download (All 9)** to print the whole set on one sheet. Each slot prints its own design, so five different people come out as five different badges, not five copies of one. Empty slots print blank.

---

## 7. Print at true size

This is the step people get wrong. A real ID badge is a CR80 card, **2.125 inches wide by 3.370 inches tall**. Access-card slots, lanyard clips, and badge holders all assume that exact size, so if the print comes out scaled it will sit wrong in a holder and look off next to a genuine card. The tool renders the badge at true size; your job is to stop the printer from resizing it.

![The print, download, save, and advanced controls](images/06-print.png)

1. **Print Badge.** Opens a print window locked to Letter paper, zero margins, and the badge at 100%. The fastest correct path.
2. **Download (1 Badge).** Saves a PNG of the sheet with one badge at true size, to print later or from another machine.
3. **Download (All 9).** Saves the full nine-slot sheet as a PNG.
4. **True-size reminder.** A standing note of the three settings that keep the print at the right size.
5. **Save State.** Saves all nine slots to a .json file.
6. **Load State.** Reloads a saved .json file.
7. **Advanced.** Opens the export-calibration setting (below).

### The print reminder

When you print or download, a short reminder appears. Match these three settings every time and the badge prints at the right size.

![The before-you-print reminder](images/07-print-reminder.png)

1. **Scale: 100%.** Not "Fit to page" or "Shrink to fit." This is the critical one.
2. **Margins: None.** If your printer refuses None, use Minimum; the badge keeps its size, you just get a little more white border to trim.
3. **Paper: Letter** (8.5 by 11 inches).
4. **Export calibration.** If the print still measures off, adjust this under Advanced.

### Export calibration

Printers vary. Some lay down ink slightly larger or smaller than the file says. The **Export calibration %** setting (default 102%) corrects for this on your specific printer. Calibrate once: print a badge, lay it on a real CR80 card or measure it, then nudge the calibration down a point or two if it printed large, or up if it printed small. Once it matches a real card, leave it there.

### One badge or a full sheet

**Download (1 Badge)** places one badge on the sheet. **Download (All 9)** places whatever you designed across all nine slots, each at true size, with crop marks. Use the nine-up sheet to print a whole team in one pass.

---

## 8. Assemble: sticker to PVC card

1. Print the badge at true size onto full-sheet label paper.
2. Cut it out just inside the crop marks. A paper trimmer gives cleaner edges than scissors.
3. Peel the backing and line the top-left corner up with the corner of a blank PVC card. Lay it down slowly from one edge to the other so you do not trap air bubbles.
4. Press it flat, working from the center out. A credit card or a bone folder helps seat it.
5. Optional: round the corners, add a lanyard hole with a slot punch, and run it through a laminator or a self-laminating pouch for a tougher, shinier finish that reads more like a real card.

For a double-sided badge, print the back on a second label and apply it to the other face, lining up the edges before pressing.

---

## 9. Save your work

- **Save** and **Presets** (in the toolbar) store a design and reload it later as a named starting point.
- **Save State** and **Load State** write all nine slots to a .json file and read them back, so a team you print often is one file away instead of a rebuild.
- **Undo** and **Redo** step through recent changes.

Because everything lives in your browser, keep your own copy of anything important by downloading the PNG or the .json state file.

---

## 10. Work offline

The entire tool is one self-contained HTML file. All twelve fonts and the QR generator are built in, so once the page has loaded you can disconnect from the internet and everything renders and prints exactly the same. You can also save the page to your laptop and run it with no network at all, which matters on an engagement where you would rather not make outbound requests.

---

## 11. Privacy and security

Nothing you do in this tool is sent anywhere. There is no server, no account, and no analytics, and the tool is locked down so it cannot make outbound network connections at all. The design, the names, the photos you upload, and the finished badge all stay in your browser and on your own disk. Close the tab and the working data is gone unless you saved it yourself.

---

## 12. Troubleshooting

**The printed badge is the wrong size.** The printer scaled it. Set **Scale to 100%** and **Margins to None**. If it is still off, measure the print against a real CR80 card and adjust **Export calibration %** until it matches, then leave that number set for your printer.

**The edges get cut off.** Your printer has a hard margin it will not print inside. Set margins to **Minimum** instead of None. The badge keeps its true size; you just get a little more white border to trim.

**Colors look dull or wrong.** Inkjet and laser printers render color differently from a screen, and matte paper mutes color more than glossy. Try glossy label paper and a "vivid" or "photo" color mode in your printer driver.

**The photo or logo looks blurry.** Upload a higher-resolution image. Small images stretched to fill a space look soft when printed.

**Fonts or the QR code did not load.** They are built in, so this should not happen even offline. If something looks wrong, do a full reload of the page (Ctrl+Shift+R or Cmd+Shift+R) to clear a stale cache.

**I printed nine badges but they are all the same.** Make sure you designed each person in a separate slot before using Download (All 9). The sheet prints whatever is in each slot; empty slots print blank.

---

*ID Badge Designer v4 · © Red Team LLC · redteam.vip*

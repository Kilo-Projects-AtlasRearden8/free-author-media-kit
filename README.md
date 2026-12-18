# Free Author Media Kit

**Professional, fill-in-the-blank media kit templates for authors — no design skills needed.**

A complete, free toolkit for self-published and indie authors to create professional press materials for book launches. Includes 5 essential components in both **Markdown** (for version control, editing, Git) and **fillable HTML** (for browser-based editing, instant PDF export via Print → Save as PDF).

Created by **Asdale Dynamics, LLC** — beginner-friendly AI education, books, and practical tools for authors.

---

## What's Included

| Template | Markdown | Fillable HTML | Purpose |
|----------|----------|---------------|---------|
| **Press Release** | `templates/press-release.md` | `templates/press-release.html` | One-page announcement for media, bookstores, libraries |
| **Author Bios** | `templates/author-bio.md` | `templates/author-bio.html` | 4 lengths (micro/short/medium/long) + 4 audience variants |
| **Book Fact Sheet** | `templates/book-fact-sheet.md` | `templates/book-fact-sheet.html` | One-page reference for media, booksellers, librarians, reviewers |
| **Media Q&A** | `templates/media-qa.md` | `templates/media-qa.html` | Prepared answers for 25+ common interview questions |
| **Review Request Emails** | `templates/review-request.md` | `templates/review-request.html` | 7 templates: cold pitch, warm, follow-ups, fulfillment, thank-you |

---

## Quick Start

### Option A: Use the Fillable HTML (Easiest — No Install Needed)

1. **Open any `.html` file in your browser** — double-click or right-click → Open With → Browser
2. **Click any yellow field** and type — your data auto-saves to browser storage
3. **Fill master details once** (at the top of Author Bios, Book Fact Sheet, Review Request) — they auto-populate across templates
4. **Press `Ctrl/Cmd + P` → Save as PDF** — professional output, no design software needed
5. **Click "Download Markdown"** in the toolbar to save a portable `.md` version

> **Works offline.** No server, no account, no tracking. Your data stays in your browser's localStorage.

### Option B: Edit the Markdown Files (For Git/Version Control)

```bash
# Clone or download this repo
git clone https://github.com/asdale-dynamics/free-author-media-kit.git
cd free-author-media-kit

# Edit any .md file in your preferred editor
code templates/press-release.md
# or: vim, nano, VS Code, Obsidian, etc.

# Replace all [BRACKETED] placeholders with your details
# Commit your customized versions to your private repo
git add templates/
git commit -m "Customized press kit for [Book Title] launch"
```

---

## Usage Examples

### Generate a Press Release PDF in 2 Minutes

```bash
# 1. Open the HTML in your browser
open templates/press-release.html        # macOS
xdg-open templates/press-release.html    # Linux
start templates/press-release.html       # Windows

# 2. Fill in the yellow fields (Tab to jump between them)
# 3. Press Ctrl/Cmd + P → "Save as PDF"
# 4. Name it: "Press-Release-[BookTitle]-[Date].pdf"
```

### Customize Author Bios for Different Outlets

```bash
# Open the bios HTML
open templates/author-bio.html

# Fill master details at the top (name, book, credentials, etc.)
# Each bio card (Micro, Short, Medium, Long) auto-fills from master
# Edit individual cards for outlet-specific tweaks
# Print each version to PDF as needed:
#   - Micro → Twitter/Instagram bio
#   - Short → Podcast intro, book jacket
#   - Medium → Press release, speaker sheet
#   - Long → Website About page, book proposal
```

### Build Your Complete Press Kit Folder

```bash
mkdir -p "Press Kit - [Book Title]"

# Generate PDFs from each HTML template
# 1. Press Release
open templates/press-release.html
# Print → Save as PDF → "Press Kit - [Book Title]/01-Press-Release.pdf"

# 2. Author Bios (all 4 lengths)
open templates/author-bio.html
# Print each card separately or whole page → "Press Kit - [Book Title]/02-Author-Bios.pdf"

# 3. Book Fact Sheet
open templates/book-fact-sheet.html
# Print → Save as PDF → "Press Kit - [Book Title]/03-Book-Fact-Sheet.pdf"

# 4. Media Q&A (print for yourself, not for distribution)
open templates/media-qa.html
# Print → Save as PDF → "Press Kit - [Book Title]/04-Media-QA-INTERNAL.pdf"

# 5. Review Request Templates (reference only)
open templates/review-request.html
# Print → Save as PDF → "Press Kit - [Book Title]/05-Review-Request-Templates.pdf"

# 6. Add assets: cover.jpg, headshots/, sample-chapters.pdf
# 7. Zip and share with media, or upload to a Drive folder
```

### Track Review Outreach in a Spreadsheet

1. Open `templates/review-request.html`
2. Use the **Tracking Spreadsheet** section at the bottom
3. Or copy the column headers into Google Sheets / Excel / Notion:

```
Date Sent | Contact Name | Outlet / Handle | Email | Template Used | Format Offered | Status | Follow-Up Due | Notes
```

4. Log every send. Filter by "Follow-Up Due" each week.

---

## File Structure

```
free-author-media-kit/
├── idea.md                    # Project rationale (QUALITY GATE)
├── README.md                  # This file
├── LICENSE                    # MIT License
├── STATUS.md                  # Build verification report
├── templates/
│   ├── press-release.md       # Press release (Markdown)
│   ├── press-release.html     # Press release (Fillable HTML)
│   ├── author-bio.md          # Author bios (Markdown)
│   ├── author-bio.html        # Author bios (Fillable HTML)
│   ├── book-fact-sheet.md     # Book fact sheet (Markdown)
│   ├── book-fact-sheet.html   # Book fact sheet (Fillable HTML)
│   ├── media-qa.md            # Media Q&A (Markdown)
│   ├── media-qa.html          # Media Q&A (Fillable HTML)
│   ├── review-request.md      # Review requests (Markdown)
│   └── review-request.html    # Review requests (Fillable HTML)
```

---

## Tips for Best Results

### Press Release
- **Keep it to one page** (400–500 words). Journalists skim.
- **Lead with the strongest hook** — bestseller, award, unique angle, timely hook.
- **Delete ALL brackets** before sending. No `[PLACEHOLDERS]` in final version.
- **Save as PDF** for email attachments. Keep Markdown for your records.

### Author Bios
- **Match length to use case:** Micro (social), Short (bylines), Medium (press), Long (website).
- **One specific credential** beats three generic ones. "Former ICU nurse" > "Healthcare professional."
- **One human detail** makes you memorable. "Chess addict" > "Enjoys games."
- **Read aloud** — does it sound like you?

### Book Fact Sheet
- **Fill every field** — booksellers and librarians use this to order and shelve.
- **Comp titles:** Recent (last 3 years), same genre, not mega-bestsellers unless truly comparable.
- **Selling points:** Specific, not vague. "Workbook with 50 exercises" > "Practical approach."
- **Assets checklist:** Track what's ready vs. in progress. Share the "Ready" links with media.

### Media Q&A
- **Print this** and bring to every interview. Don't memorize — know your talking points.
- **Prepare 3 core messages** (North Star) — bridge back to these always.
- **Update after each interview** — note new questions, refine weak answers.
- **Practice bridging phrases** for off-topic or hostile questions.

### Review Requests
- **Personalize every email.** Reference 1 specific thing they wrote recently.
- **Small list, high effort** > big list, copy-paste. 20 researched pitches beat 200 generic.
- **Follow up once at 10–14 days.** Most replies come on the follow-up.
- **Track everything** — you'll learn who covers what and when.

---

## Browser Compatibility

The fillable HTML templates work in any modern browser:
- Chrome / Chromium (80+)
- Firefox (75+)
- Safari (14+)
- Edge (80+)

**Features used:** `localStorage`, `contenteditable`, `Print CSS`, `Grid/Flexbox`, ES6 — all widely supported.

**No JavaScript frameworks, no CDN dependencies, no build step.** Pure HTML/CSS/JS — works offline, forever.

---

## Customization Ideas

- **Add your branding:** Edit the CSS `:root` colors in each HTML file (search for `#2563eb` — the blue accent)
- **Add a logo:** Insert `<img src="logo.png" alt="Your Imprint">` near the top of each HTML file
- **Create a master index:** Build a simple `index.html` linking to all 5 templates for a "press kit dashboard"
- **Translate:** Duplicate `.md` and `.html` files, translate content, keep structure
- **Add more templates:** Discussion guides, book club kits, speaking one-sheets — same pattern

---

## Credits & License

**Created by:** Asdale Dynamics, LLC (Indiana, formed Oct 2026)  
**Founder:** Dylan Asdale — registered nurse turned AI author, founder of [dylanasdale.github.io](https://dylanasdale.github.io)  
**Book:** *The Massive AI Manual* — AI explained "like a friend would"

**License:** MIT — see [LICENSE](LICENSE)  
**Copyright:** Copyright (c) 2026 Asdale Dynamics, LLC

Free to use, modify, and distribute — commercially or personally. Attribution appreciated but not required.

---

## Contributing

This is a focused, finished toolkit — not an open-ended project. But if you find a bug or have a specific improvement:

1. Fork the repo
2. Make your change
3. Test: open the HTML, fill fields, print to PDF, verify Markdown downloads
4. Submit a PR with a clear description

**We prioritize:** bug fixes, accessibility improvements, browser compatibility fixes.  
**We don't need:** feature bloat, framework dependencies, CI/CD pipelines, additional file formats.

---

## Support / Questions

- **GitHub Issues:** Bug reports only
- **Email:** media@asdale-dynamics.com (for press inquiries)
- **Website:** [dylanasdale.github.io](https://dylanasdale.github.io) — free AI guides, books, tools

---

*Part of the Asdale Dynamics, LLC toolkit for authors. More free resources at [github.com/asdale-dynamics](https://github.com/asdale-dynamics).*
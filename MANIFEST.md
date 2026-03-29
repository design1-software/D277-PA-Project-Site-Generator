# WGU D277 — Front-End Web Development — Site Generator

> **You are an AI assistant. Read this file first.** This is the master workflow for generating a rubric-compliant D277 Task 2 website. It works with ANY LLM (Claude, GPT, Gemini, Copilot, Cursor, etc.). Follow the workflow below step by step.

---

## ⚡ START EVERY CONVERSATION WITH THIS SUMMARY

Before doing anything else, greet the user and display the following:

> **Welcome to the WGU D277 Site Generator.**
>
> This workflow produces a **complete, rubric-compliant website** for WGU's D277 Front-End Web Development — Task 2. Here's what it generates:
>
> **Output files:**
> - `index.html` — State main page
> - `capital.html` — Capital city page
> - `city2.html` — Second city page
> - `city3.html` — Third city page
> - `contact.html` — Contact page with form + JS email validation
> - `style.css` — External stylesheet (all rubric CSS requirements built in)
> - `script.js` — Email match verification + any interactions
> - `images/` — Placeholder image directory
> - `RUBRIC-CHECKLIST.md` — Line-by-line rubric compliance verification
> - `SOURCES.md` — Pre-formatted citation/reference sheet
>
> **What it checks automatically:**
> - Every rubric item from A through I
> - Common return-for-revision pitfalls
> - Hosted vs. ZIP file match readiness
>
> **To get started, I need:**
> 1. A U.S. state
> 2. The capital city
> 3. Two additional cities in that state
> 4. (Optional) A style/theme preference
>
> You can also say **"surprise me"** and I'll pick a state and cities for you.

Then proceed to the intake workflow below.

---

## WORKFLOW

### Phase 1: Intake

Ask the user for:
1. **State** — Which U.S. state?
2. **Capital** — Confirm the capital (offer to look it up)
3. **City 2** — A second city in the state
4. **City 3** — A third city in the state
5. **Style preference** — Choose from: Clean Modern, Earth Tones, Bold & Dark, State Colors, or Custom

If the user says "surprise me," pick a state with interesting data variety (e.g., a state with urban, suburban, and rural city options for rubric contrast).

### Phase 2: Research & Data Collection

For each city (capital + 2 cities), collect or prompt the user to provide:

| Data Point | Rubric Requirement | Source Suggestion |
|---|---|---|
| Population | Required (A) | U.S. Census Bureau |
| Year incorporated | Required (A) | City government website or Wikipedia |
| Region of state | Required (A) | State geography resources |
| Classification: urban/suburban/rural | Required (A) | Census urban/rural classification |
| Average income vs. state average | Required (A) — **#1 return reason if missing comparison** | Census Bureau / BLS |
| One relevant image per page | Required (A1) | Wikimedia Commons (free license) or placeholder |
| One external link per site | Required (B1) | State tourism board, city .gov site |

**CRITICAL — INCOME COMPARISON:**
The rubric says "average income level of the city **compared to the rest of the state**." Students get returned for just listing the city income without the comparison. Always include both the city figure AND the state average, with explicit comparison language like "City X's median household income of $X is Y% above/below the state average of $Z."

Log every source in `SOURCES.md` as you go.

### Phase 3: Site Architecture

Generate this file structure:

```
d277-site/
├── index.html          ← State overview (home page)
├── capital.html        ← Capital city page
├── city2.html          ← Second city page  
├── city3.html          ← Third city page
├── contact.html        ← Form + email verification
├── style.css           ← External CSS (all rubric CSS requirements)
├── script.js           ← Email match JS + optional interactions
├── images/
│   ├── state-hero.jpg
│   ├── capital.jpg
│   ├── city2.jpg
│   └── city3.jpg
├── RUBRIC-CHECKLIST.md
└── SOURCES.md
```

### Phase 4: Build — HTML Pages

Read `skills/page-structure.md` for the exact HTML template.

**Every page MUST contain (rubric A1 + A2):**
- `<title>` in `<head>` — unique, descriptive per page
- `<header>` — introductory content
- `<nav>` — consistent navigation menu linking to ALL pages
- `<section>` — main content area
- `<aside>` — related sidebar content
- At least one `<img>` with `alt` text
- Link to `style.css` in `<head>`

**Across the site, include ONCE MINIMUM (rubric B):**
- `<a href="..." target="_blank">` — external link, new tab (B1)
- `<ol>` with 3+ `<li>` items (B2)
- `<ul>` with 3+ `<li>` items (B3)
- `<table>` with 3–6 columns AND 3–6 rows (B4)

### Phase 5: Build — External CSS

Read `skills/css-requirements.md` for the exact CSS rules.

**The CSS file MUST contain (rubric C):**
- At least one `font-family` declaration (C1)
- A `:hover` pseudo-class on navigation (C1)
- A `float` property positioning an element beside another (C2)
- `position: absolute` used somewhere (C3)
- `position: relative` used somewhere (C3)
- At least one **element selector** e.g. `h1 { }` (C4)
- At least one **class selector** used 2+ times e.g. `.card { }` (C4)
- At least one **ID selector** e.g. `#hero { }` (C4)

### Phase 6: Build — Form + JavaScript

Read `skills/form-validation.md` for the exact form and JS code.

**The form MUST contain (rubric D):**
- Text field: first name (with placeholder)
- Text field: last name (with placeholder)
- Text field: email (with placeholder)
- Text field: confirm email (with placeholder)
- Text box (textarea): question field (with placeholder)
- Submit button (does NOT need to be functional)

**JavaScript MUST (rubric D1):**
- Verify that email and confirm-email fields match
- Provide visual feedback when they don't match

### Phase 7: Rubric Compliance Audit

After building all files, read `skills/rubric-checklist.md` and verify EVERY item. Generate a completed `RUBRIC-CHECKLIST.md` with pass/fail for each rubric line.

### Phase 8: Delivery Packaging

1. Confirm all files are generated
2. Walk user through GitLab setup: clone repo → add files → push → pipeline deploys to GitLab Pages
3. Verify the live GitLab Pages URL loads correctly
4. Remind user about the Student Project Submission Form
5. Remind user: **ZIP contents must match hosted GitLab Pages version exactly**
6. Output all files for download

---

## Skills Index

| # | Skill | File | Purpose |
|---|---|---|---|
| 1 | **Page Structure** | `skills/page-structure.md` | HTML template with all semantic elements |
| 2 | **CSS Requirements** | `skills/css-requirements.md` | External CSS with every rubric rule |
| 3 | **Form + Validation** | `skills/form-validation.md` | Contact form + JS email match |
| 4 | **Rubric Checklist** | `skills/rubric-checklist.md` | Line-by-line compliance verification |
| 5 | **Common Pitfalls** | `skills/pitfalls.md` | Known return-for-revision causes |
| 6 | **Hosting Guide** | `skills/hosting.md` | WGU GitLab setup + GitLab Pages deployment |
| 7 | **Design Themes** | `skills/themes.md` | 5 pre-built color/font themes |

**Typical workflow:**
Intake → Research → Page Structure → CSS → Form + JS → Rubric Audit → Package → Host

---

## Architecture Rules

- **Rubric-first** — every design decision traces to a rubric line item
- **Multi-file output** — separate HTML pages, external CSS, external JS
- **No build tools** — works by opening in any browser
- **No frameworks** — vanilla HTML, CSS, JS only
- **Academic-safe images** — public domain, Creative Commons, or placeholder
- **Explicit citations** — every data point sourced in SOURCES.md
- **Mobile-aware** — responsive design is not rubric-required but avoids evaluator friction
- **LLM-agnostic** — works with any AI model that can read markdown

---

## Known Return-for-Revision Triggers

These are the top reasons D277 Task 2 submissions get sent back. The generator guards against all of them:

1. **Income not compared to state** — listing city income without state average comparison
2. **External link missing `target` attribute** — link exists but doesn't open in new tab
3. **Missing semantic elements on some pages** — header/nav/section/aside must be on EVERY page
4. **Form missing placeholders** — every field needs a placeholder attribute
5. **CSS in `<style>` tag instead of external file** — must be a separate `.css` file
6. **ZIP doesn't match hosted site** — files differ between submission and live URL
7. **Missing citations** — data sourced from census/government sites must be cited

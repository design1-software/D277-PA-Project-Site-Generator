# WGU D277 — Front-End Web Development — Site Generator

> A portable AI workflow that generates a **complete, rubric-compliant website** for WGU's D277 Task 2. Works with any LLM — Claude, GPT, Gemini, Copilot, Cursor, and more.

---

## What This Generates

Given a U.S. state and three cities, this workflow produces:

| File | Purpose |
|---|---|
| `index.html` | State overview / home page |
| `capital.html` | Capital city page |
| `city2.html` | Second city page |
| `city3.html` | Third city page |
| `contact.html` | Contact form + email verification |
| `style.css` | External CSS with all rubric requirements |
| `script.js` | Email match JavaScript validation |
| `images/` | Image directory |
| `RUBRIC-CHECKLIST.md` | Line-by-line compliance verification |
| `SOURCES.md` | Pre-formatted citation sheet |

Every rubric requirement (A through I) is accounted for.

---

## Quick Start

### Claude.ai (Project — Recommended)

1. Create a new **Project** at [claude.ai](https://claude.ai)
2. Upload the entire `d277-generator/` folder to Project Knowledge
3. Start a conversation and say:

```
Read MANIFEST.md and help me build my D277 website. Start the intake workflow.
```

### Claude.ai (Chat — No Project)

1. Attach `MANIFEST.md` as a file in a new conversation
2. Say:

```
This is my D277 Site Generator. Read the MANIFEST and start the workflow. 
I want to build a site for [STATE NAME].
```

### ChatGPT / GPT-4

1. Attach `MANIFEST.md` + relevant skill files
2. Say:

```
Read the attached MANIFEST.md. This is a workflow for generating a WGU D277 website. 
Follow the intake workflow and help me build a site for [STATE NAME].
```

### Claude Code (CLI)

```bash
cd ~/my-project
cp -r d277-generator/ .d277/
claude
```
Then:
```
Read .d277/MANIFEST.md and start the D277 site generator workflow.
```

### Cursor / Copilot / VS Code AI

Place the `d277-generator/` folder in your project root. The AI will use it as workspace context.

---

## What the Workflow Does

1. **Intake** — Asks for state, capital, and two cities
2. **Research** — Collects required data (population, income, year incorporated, etc.)
3. **Build** — Generates all HTML, CSS, and JS files
4. **Audit** — Checks every rubric item for compliance
5. **Package** — Prepares files for hosting and ZIP submission

---

## Rubric Coverage

| Rubric Section | What It Checks | Status |
|---|---|---|
| A — Website Content | 4+ pages, state + 3 cities, all 5 data points | Built-in |
| A1 — HTML Items | Title, image+alt, consistent nav | Built-in |
| A2 — Semantic Elements | header, nav, section, aside on every page | Built-in |
| B1 — External Link | `target="_blank"` | Built-in |
| B2 — Ordered List | `<ol>` with 3+ items | Built-in |
| B3 — Unordered List | `<ul>` with 3+ items | Built-in |
| B4 — Table | 3–6 columns × 3–6 rows | Built-in |
| C1 — Text Styles | font-family + :hover | Built-in |
| C2 — Float | float positioning | Built-in |
| C3 — Positioning | absolute + relative | Built-in |
| C4 — Selectors | element, class (2×), ID | Built-in |
| D — Form | All fields with placeholders | Built-in |
| D1 — JavaScript | Email match verification | Built-in |
| E — Hosting | GitLab Pages deployment guide | Built-in |
| F — ZIP | Packaging instructions | Guide |
| G — Submission Form | Reminder included | Guide |
| H — Sources | Citation template + tracking | Built-in |
| I — Communication | Grammarly reminder | Guide |

---

## Design Themes

5 pre-built themes available:

1. **Clean Modern** — neutral, professional (default)
2. **Earth Tones** — warm, natural (great for western states)
3. **Bold & Dark** — high contrast (great for tech/urban focus)
4. **Coastal Blue** — ocean-inspired (great for coastal states)
5. **State Colors** — custom from state flag/seal colors

---

## Skills Reference

| Skill | File | Purpose |
|---|---|---|
| Page Structure | `skills/page-structure.md` | HTML templates |
| CSS Requirements | `skills/css-requirements.md` | External CSS rules |
| Form + Validation | `skills/form-validation.md` | Contact form + JS |
| Rubric Checklist | `skills/rubric-checklist.md` | Compliance audit |
| Common Pitfalls | `skills/pitfalls.md` | Return prevention |
| Hosting Guide | `skills/hosting.md` | GitLab setup + GitLab Pages deploy |
| Design Themes | `skills/themes.md` | Color/font themes |

---

## License

This is an educational tool. Use it to learn and accelerate your coursework. Your final submission must represent your own understanding of the material per WGU's academic integrity policies.

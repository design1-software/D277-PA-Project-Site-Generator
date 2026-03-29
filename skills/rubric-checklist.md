# D277 Skill: Rubric Checklist

> Use this after building all files. Walk through every line and verify compliance. Generate a completed RUBRIC-CHECKLIST.md for the student to include with their submission notes.

---

## How to Use

After all HTML, CSS, and JS files are generated:

1. Open each file
2. Walk through the checklist below
3. Mark each item PASS or FAIL
4. If any item is FAIL, fix it before packaging
5. Output the completed checklist as `RUBRIC-CHECKLIST.md`

---

## Checklist Template

```markdown
# D277 Task 2 — Rubric Compliance Checklist

Generated: [DATE]
State: [STATE_NAME]
Capital: [CAPITAL_NAME]
City 2: [CITY2_NAME]
City 3: [CITY3_NAME]

---

## A: Website Content (4–10 pages, state + capital + 2 cities)

- [ ] 4+ HTML pages exist (index, capital, city2, city3, contact)
- [ ] index.html introduces the chosen state
- [ ] capital.html covers the capital city
- [ ] city2.html covers a second city
- [ ] city3.html covers a third city

### A — Required City Data (check for EACH city page)

#### [CAPITAL_NAME] (capital.html)
- [ ] Population listed with source
- [ ] Year incorporated listed
- [ ] Region of state identified
- [ ] Classification (urban/suburban/rural) stated
- [ ] Income compared to STATE average (not just city income alone)

#### [CITY2_NAME] (city2.html)
- [ ] Population listed with source
- [ ] Year incorporated listed
- [ ] Region of state identified
- [ ] Classification (urban/suburban/rural) stated
- [ ] Income compared to STATE average

#### [CITY3_NAME] (city3.html)
- [ ] Population listed with source
- [ ] Year incorporated listed
- [ ] Region of state identified
- [ ] Classification (urban/suburban/rural) stated
- [ ] Income compared to STATE average

### A1 — HTML Items (check for EVERY page)

| Item | index | capital | city2 | city3 | contact |
|---|---|---|---|---|---|
| `<title>` in head (unique per page) | | | | | |
| Relevant `<img>` with alt text | | | | | |
| Consistent nav menu to all pages | | | | | |

### A2 — Semantic Elements (check for EVERY page)

| Element | index | capital | city2 | city3 | contact |
|---|---|---|---|---|---|
| `<header>` | | | | | |
| `<nav>` | | | | | |
| `<section>` | | | | | |
| `<aside>` | | | | | |

---

## B: Required HTML Elements (across entire site)

- [ ] B1 — External link with `target="_blank"` (opens new tab)
  - Location: ____________
- [ ] B2 — Ordered list `<ol>` with 3+ items
  - Location: ____________
- [ ] B3 — Unordered list `<ul>` with 3+ items
  - Location: ____________
- [ ] B4 — Table with 3–6 columns AND 3–6 rows
  - Location: ____________
  - Columns: ___ Rows: ___

---

## C: External CSS File

- [ ] CSS is in a SEPARATE .css file (not inline `<style>` tags)
- [ ] All HTML pages link to the CSS file via `<link>`

### C1 — Text Styles
- [ ] At least one `font-family` declaration
- [ ] `:hover` pseudo-class on navigation buttons

### C2 — Float
- [ ] `float` property positions an element beside another

### C3 — Positioning
- [ ] `position: absolute` used in at least one place
- [ ] `position: relative` used in at least one place

### C4 — Selectors
- [ ] Element selector used (e.g., `body { }`, `h1 { }`)
- [ ] Class selector used at least 2 times (e.g., `.content` on multiple pages)
- [ ] ID selector used (e.g., `#site-header { }`)

---

## D: Form

- [ ] Form exists on one page
- [ ] First name text field with placeholder
- [ ] Last name text field with placeholder
- [ ] Email text field with placeholder
- [ ] Confirm email text field with placeholder
- [ ] Question textarea with placeholder
- [ ] Submit button present (does not need to function)

### D1 — JavaScript Email Verification
- [ ] JavaScript verifies email fields match
- [ ] Feedback shown when emails don't match
- [ ] Verification triggers when user types in confirm field

---

## E: Hosting

- [ ] Site uploaded to approved hosting platform
- [ ] Hosted URL: ________________________
- [ ] All HTML pages accessible from hosted URL
- [ ] External CSS loads correctly on hosted version
- [ ] Images display correctly on hosted version
- [ ] JavaScript runs correctly on hosted version

---

## F: ZIP File

- [ ] ZIP contains ALL files (HTML, CSS, JS, images)
- [ ] ZIP contents MATCH the hosted version exactly
- [ ] No extra/missing files between ZIP and hosted site

---

## G: Student Project Submission Form

- [ ] Completed form included in submission
- [ ] Hosted URL listed on form

---

## H: Sources / Citations

- [ ] All data (population, income, etc.) has in-text citations
- [ ] Reference list included (SOURCES.md or on page)
- [ ] Author, date, title, and URL provided where available

---

## I: Professional Communication

- [ ] Content is organized and clear
- [ ] Correct grammar and spelling
- [ ] Terminology used appropriately
```

---

## Known Fail Patterns

When auditing, pay extra attention to these — they are the most common reasons for a "Not Competent" return:

1. **A — Income without comparison**: City income is listed but not explicitly compared to the state average
2. **A1 — Missing nav on one page**: The nav menu was accidentally left off or links to the wrong file
3. **A2 — Missing aside on one page**: Aside content was not added to every page
4. **B1 — Link opens but not in new tab**: `target="_blank"` attribute was forgotten
5. **C — CSS in style tags**: Some or all CSS was left in `<style>` instead of the external file
6. **D — Missing placeholder on one field**: One input field doesn't have the `placeholder` attribute
7. **F — ZIP/hosted mismatch**: Student made changes to hosted version after creating the ZIP

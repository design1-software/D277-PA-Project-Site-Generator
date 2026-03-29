# D277 Skill: CSS Requirements

> External CSS file template with every rubric C requirement built in and clearly labeled.

---

## Complete style.css Template

The CSS below satisfies EVERY rubric C requirement. Each rule is labeled with its rubric code.

```css
/* ============================================================
   D277 — External Stylesheet
   Rubric Section C: CSS Rules and Formatting
   ============================================================ */

/* ---------- RESET & BASE ---------- */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* RUBRIC C4: Element selector — styles HTML elements directly */
body {
    /* RUBRIC C1: font-family declaration */
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: [TEXT_COLOR];
    background-color: [BG_COLOR];
}

/* RUBRIC C4: Element selector */
h1, h2, h3 {
    margin-bottom: 0.5em;
    color: [HEADING_COLOR];
}

/* RUBRIC C4: Element selector */
img {
    max-width: 100%;
    height: auto;
}

/* RUBRIC C4: Element selector */
table {
    width: 100%;
    border-collapse: collapse;
    margin: 1.5em 0;
}

th, td {
    border: 1px solid [BORDER_COLOR];
    padding: 0.75em 1em;
    text-align: left;
}

th {
    background-color: [PRIMARY_COLOR];
    color: #ffffff;
}

tr:nth-child(even) {
    background-color: [STRIPE_COLOR];
}


/* ---------- LAYOUT ---------- */

/* RUBRIC C4: ID selector — formats a specific element */
#site-header {
    background-color: [PRIMARY_COLOR];
    color: #ffffff;
    padding: 1.5em 2em;
    text-align: center;
}

main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 2em;
    display: flex;
    flex-wrap: wrap;
    gap: 2em;
}

/* RUBRIC C4: Class selector — used 2+ times across pages */
.content {
    flex: 2;
    min-width: 0;
}

/* RUBRIC C4: Class selector — used 2+ times across pages */
.sidebar {
    flex: 1;
    min-width: 250px;
    background-color: [SIDEBAR_BG];
    padding: 1.5em;
    border-radius: 8px;
    /* RUBRIC C3: Relative positioning */
    position: relative;
}

.sidebar::before {
    content: '';
    display: block;
    width: 40px;
    height: 4px;
    background-color: [ACCENT_COLOR];
    margin-bottom: 1em;
    /* RUBRIC C3: Absolute positioning */
    position: absolute;
    top: 0;
    left: 1.5em;
}


/* ---------- NAVIGATION ---------- */

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 0.25em;
    flex-wrap: wrap;
    margin-top: 1em;
}

nav a {
    color: #ffffff;
    text-decoration: none;
    padding: 0.5em 1em;
    border-radius: 4px;
    transition: background-color 0.3s ease, color 0.3s ease;
}

/* RUBRIC C1: :hover pseudo-class for navigation rollover effect */
nav a:hover {
    background-color: #ffffff;
    color: [PRIMARY_COLOR];
}


/* ---------- FLOAT ---------- */

/* RUBRIC C2: float property — positions element beside another */
.page-image {
    float: left;
    margin: 0 1.5em 1em 0;
    max-width: 300px;
    border-radius: 6px;
}

/* Clearfix for floated elements */
.content::after {
    content: '';
    display: table;
    clear: both;
}


/* ---------- CLASS SELECTORS (used 2+ times) ---------- */

/* RUBRIC C4: Class selector used on multiple pages */
.city-info {
    background-color: [INFO_BG];
    padding: 1.25em;
    border-left: 4px solid [ACCENT_COLOR];
    margin: 1.5em 0;
    border-radius: 0 6px 6px 0;
}

.city-info p {
    margin: 0.4em 0;
}

/* RUBRIC C4: Class selector used on multiple elements */
.card {
    background: #ffffff;
    padding: 1.5em;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    margin-bottom: 1.5em;
}


/* ---------- FORM STYLES ---------- */

.contact-form {
    max-width: 600px;
}

.form-group {
    margin-bottom: 1.25em;
}

.form-group label {
    display: block;
    margin-bottom: 0.4em;
    font-weight: 600;
    color: [HEADING_COLOR];
}

.form-group input,
.form-group textarea {
    width: 100%;
    padding: 0.7em 1em;
    border: 2px solid [BORDER_COLOR];
    border-radius: 6px;
    font-family: inherit;
    font-size: 1em;
    transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    border-color: [PRIMARY_COLOR];
}

.form-group textarea {
    min-height: 120px;
    resize: vertical;
}

/* Email validation feedback styles */
.email-match {
    border-color: #2e7d32 !important;
}

.email-no-match {
    border-color: #c62828 !important;
}

.email-feedback {
    font-size: 0.85em;
    margin-top: 0.3em;
}

.email-feedback.match {
    color: #2e7d32;
}

.email-feedback.no-match {
    color: #c62828;
}

button[type="submit"] {
    background-color: [PRIMARY_COLOR];
    color: #ffffff;
    padding: 0.75em 2em;
    border: none;
    border-radius: 6px;
    font-size: 1em;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

button[type="submit"]:hover {
    background-color: [PRIMARY_DARK];
}


/* ---------- LISTS ---------- */

ol, ul {
    margin: 1em 0 1em 2em;
}

li {
    margin: 0.4em 0;
}


/* ---------- FOOTER ---------- */

footer {
    background-color: [FOOTER_BG];
    color: [FOOTER_TEXT];
    text-align: center;
    padding: 1.5em;
    margin-top: 2em;
}

footer a {
    color: [FOOTER_LINK];
}


/* ---------- RESPONSIVE (Not rubric-required, but recommended) ---------- */

@media (max-width: 768px) {
    main {
        flex-direction: column;
        padding: 1em;
    }

    nav ul {
        flex-direction: column;
        align-items: center;
    }

    .page-image {
        float: none;
        max-width: 100%;
        margin: 0 0 1em 0;
    }

    #site-header {
        padding: 1em;
    }
}
```

---

## Theme Color Variables

Replace the bracketed `[COLOR]` placeholders with values from the chosen theme. See `skills/themes.md` for 5 pre-built options.

| Placeholder | Description |
|---|---|
| `[TEXT_COLOR]` | Main body text color |
| `[BG_COLOR]` | Page background |
| `[HEADING_COLOR]` | Heading text color |
| `[PRIMARY_COLOR]` | Brand / header / button color |
| `[PRIMARY_DARK]` | Darker shade for hover states |
| `[ACCENT_COLOR]` | Highlight / accent color |
| `[BORDER_COLOR]` | Input and table borders |
| `[STRIPE_COLOR]` | Alternating table row background |
| `[SIDEBAR_BG]` | Aside background |
| `[INFO_BG]` | City info box background |
| `[FOOTER_BG]` | Footer background |
| `[FOOTER_TEXT]` | Footer text color |
| `[FOOTER_LINK]` | Footer link color |

---

## Rubric C Compliance Checklist

- [ ] C1 — `font-family` declaration present → `body` rule
- [ ] C1 — `:hover` pseudo-class on nav links → `nav a:hover`
- [ ] C2 — `float` property positions element beside another → `.page-image`
- [ ] C3 — `position: relative` → `.sidebar`
- [ ] C3 — `position: absolute` → `.sidebar::before`
- [ ] C4 — Element selector → `body`, `h1`, `img`, `table`, etc.
- [ ] C4 — Class selector used 2+ times → `.content`, `.sidebar`, `.city-info`, `.card`
- [ ] C4 — ID selector → `#site-header`

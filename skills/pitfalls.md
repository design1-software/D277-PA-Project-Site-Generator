# D277 Skill: Common Pitfalls & Return-for-Revision Prevention

> Sourced from student reports, Reddit, blog posts, and public GitHub submissions. These are the real reasons D277 Task 2 gets sent back.

---

## Pitfall #1: Income Without State Comparison

**Rubric says:** "the average income level of the city **compared to the rest of the state**"

**What students do wrong:** List "$52,000 median household income" without ever mentioning what the state average is or how the city compares.

**Fix:** Always write it as a comparison. Example:
> "The median household income in Austin is $75,752, which is approximately 14% above the Texas state median of $66,463."

Include both numbers and the direction (above/below) with a percentage or dollar difference.

**Source tip:** Use the U.S. Census Bureau's American Community Survey (ACS) data. Search: `census.gov quickfacts [state name]` for the state median, then `census.gov quickfacts [city name]` for the city median.

---

## Pitfall #2: External Link Without target="_blank"

**Rubric says:** "a link that opens an external website in a new window or tab **using the target attribute**"

**What students do wrong:** Include `<a href="https://...">` but forget `target="_blank"`.

**Fix:** Every external link should look like:
```html
<a href="https://example.com" target="_blank">Example Site</a>
```

**Bonus safety:** Add `rel="noopener noreferrer"` for security best practice (not rubric-required, but professional).

---

## Pitfall #3: Semantic Elements Missing on Some Pages

**Rubric says:** "Include the following semantic elements from Task 1 **on each page**"

**What students do wrong:** Put `<header>`, `<nav>`, `<section>`, `<aside>` on 3 out of 5 pages, forgetting one or two pages (often the contact page).

**Fix:** Use a consistent page template. Copy the same outer structure to every page. The generator handles this by using one base template for all pages.

---

## Pitfall #4: CSS in Style Tags Instead of External File

**Rubric says:** "Create an **external CSS file**"

**What students do wrong:** Write CSS inside `<style>` tags in the HTML `<head>`, or mix inline styles with an external file.

**Fix:** All CSS must be in `style.css`. The only CSS-related thing in the HTML should be:
```html
<link rel="stylesheet" href="style.css">
```

No `<style>` blocks. No `style=""` attributes (unless absolutely necessary and supplemental).

---

## Pitfall #5: Missing Placeholders on Form Fields

**Rubric says:** "Ensure **all fields** contain placeholders"

**What students do wrong:** Add placeholders to 4 out of 5 fields, missing one (usually the textarea).

**Fix:** Every single `<input>` and `<textarea>` in the form must have a `placeholder` attribute:
```html
<input type="text" placeholder="Enter your first name">
<textarea placeholder="Type your question here..."></textarea>
```

---

## Pitfall #6: Table Size Non-Compliant

**Rubric says:** "3–6 columns and 3–6 rows"

**What students do wrong:** Create a 2-column table or a 7+ column table. Or count the header row and think 2 data rows is enough.

**Fix:** Aim for exactly 5 columns × 4 rows (1 header + 3 data). The city comparison table on index.html is a natural fit: City | Population | Region | Classification | Income = 5 columns, 3 cities + header = 4 rows.

---

## Pitfall #7: ZIP and Hosted Site Don't Match

**Rubric says:** "The local copy that you submit needs to match the hosted website"

**What students do wrong:** Make last-minute edits to the hosted version without updating the ZIP, or vice versa.

**Fix:** Build locally → test locally → push to GitLab → let the pipeline deploy to GitLab Pages → verify the live site → create the ZIP from the exact same local files you just pushed. Do not touch anything between pushing and zipping.

---

## Pitfall #8: No In-Text Citations

**Rubric says:** "Acknowledge sources, using **in-text citations** and references"

**What students do wrong:** List sources at the bottom but never reference them within the content.

**Fix:** Where you use data, add a citation nearby. It doesn't need to be formal APA inline — even a linked source name works:
```html
<p>Population: 961,855 (Source: <a href="https://www.census.gov/quickfacts/..." target="_blank">U.S. Census Bureau, 2023</a>)</p>
```

Also include a reference list, either on each page or as a separate references section.

---

## Pitfall #9: JavaScript Email Check Doesn't Fire

**Rubric says:** "JavaScript code that verifies the email fields match **when a user enters a second email address**"

**What students do wrong:** Write JS that only checks on form submit, or write JS that doesn't run because the script tag is placed before the DOM loads.

**Fix:** Use `addEventListener('input', ...)` on the confirm email field so it fires as the user types. Load the script at the bottom of the `<body>` or wrap in `DOMContentLoaded`.

---

## Pitfall #10: Float Not Visible

**Rubric says:** "a float property to position at least one HTML element **to the side of another**"

**What students do wrong:** Apply `float: left` to an element but it doesn't visibly sit beside another element (e.g., it's the only element in its container).

**Fix:** Float an image inside a text section so the text wraps around it. This is the clearest, most evaluator-visible way to demonstrate float.

---

## Pre-Submission Sanity Check

Before submitting, the student should:

1. Open every page in a browser and visually confirm nav works on all
2. Check that the floated image has text wrapping beside it
3. Fill out the form and confirm email mismatch message appears
4. View page source on every page to confirm external CSS link (no `<style>` tags)
5. Right-click → Inspect the table and count columns and rows
6. Search every city page for the phrase "state average" or "compared to"
7. Verify the ZIP contents match the hosted files exactly
8. Run content through Grammarly (WGU evaluates professional communication)

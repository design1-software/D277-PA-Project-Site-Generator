# D277 Skill: Page Structure

> HTML template for every page. Includes all rubric A1 and A2 requirements.

---

## Base Template (Use for ALL pages)

Every page in the site follows this structure. Replace the bracketed placeholders.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[PAGE_TITLE] | Discover [STATE_NAME]</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- RUBRIC A2: header with introductory content -->
    <header id="site-header">
        <h1>[STATE_NAME]</h1>
        <p>[Brief tagline or welcome text]</p>

        <!-- RUBRIC A2: nav for site navigation -->
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="capital.html">[CAPITAL_NAME]</a></li>
                <li><a href="city2.html">[CITY2_NAME]</a></li>
                <li><a href="city3.html">[CITY3_NAME]</a></li>
                <li><a href="contact.html">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <!-- RUBRIC A2: section for main content -->
        <section class="content">
            <h2>[Section Heading]</h2>

            <!-- RUBRIC A1: relevant image with alt text -->
            <img src="images/[IMAGE_FILE]" alt="[Descriptive alt text for the image]" class="page-image">

            [MAIN CONTENT HERE]
        </section>

        <!-- RUBRIC A2: aside for related content -->
        <aside class="sidebar">
            <h3>Quick Facts</h3>
            [SIDEBAR CONTENT — related info, fun facts, links]
        </aside>
    </main>

    <footer>
        <p>&copy; 2026 Discover [STATE_NAME]. All data sourced from public records.
        <!-- RUBRIC H: in-text citation example -->
        Data from <a href="https://www.census.gov" target="_blank">U.S. Census Bureau</a>.
        </p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

## Page-Specific Content Guidelines

### index.html — State Main Page

This is the home page. It introduces the state.

**Must include:**
- State name, nickname, and brief overview
- At least one image of the state (flag, landmark, map) with alt text
- Navigation to all other pages
- Consider placing the **ordered list** (B2) or **table** (B4) here

**Suggested content:**
- State history paragraph
- Geography and climate overview
- An ordered list of "Top reasons to visit [STATE]" (satisfies B2)
- A table comparing the 3 cities at a glance (satisfies B4)

**Example table (rubric B4 — 3–6 columns, 3–6 rows):**

```html
<!-- RUBRIC B4: table with 3-6 columns and 3-6 rows -->
<table>
    <thead>
        <tr>
            <th>City</th>
            <th>Population</th>
            <th>Region</th>
            <th>Classification</th>
            <th>Median Income</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>[Capital]</td>
            <td>[pop]</td>
            <td>[region]</td>
            <td>[urban/suburban/rural]</td>
            <td>$[income]</td>
        </tr>
        <tr>
            <td>[City 2]</td>
            <td>[pop]</td>
            <td>[region]</td>
            <td>[urban/suburban/rural]</td>
            <td>$[income]</td>
        </tr>
        <tr>
            <td>[City 3]</td>
            <td>[pop]</td>
            <td>[region]</td>
            <td>[urban/suburban/rural]</td>
            <td>$[income]</td>
        </tr>
    </tbody>
</table>
```

### capital.html / city2.html / city3.html — City Pages

Each city page MUST include all five data points from rubric A:

```html
<section class="content">
    <h2>[CITY_NAME], [STATE_NAME]</h2>
    
    <img src="images/[city-image].jpg" alt="[Descriptive alt text of city]" class="page-image">
    
    <div class="city-info">
        <!-- RUBRIC A: all 5 required data points -->
        <h3>City Overview</h3>
        <p><strong>Population:</strong> [POPULATION] (as of [YEAR/SOURCE])</p>
        <p><strong>Year Incorporated:</strong> [YEAR]</p>
        <p><strong>Region:</strong> [REGION] [STATE_NAME]</p>
        <p><strong>Classification:</strong> [Urban / Suburban / Rural]</p>
        
        <!-- CRITICAL: Income COMPARED to state average -->
        <p><strong>Median Household Income:</strong> $[CITY_INCOME], which is 
        [ABOVE/BELOW] the state average of $[STATE_INCOME] by approximately 
        [PERCENTAGE]%.</p>
    </div>
    
    <h3>About [CITY_NAME]</h3>
    <p>[2-3 paragraphs about the city: history, culture, economy, attractions]</p>
    
    <!-- Place unordered list on one city page (rubric B3) -->
    <!-- RUBRIC B3: unordered list with 3+ items -->
    <h3>Things to Do in [CITY_NAME]</h3>
    <ul>
        <li>[Attraction 1 — with brief description]</li>
        <li>[Attraction 2 — with brief description]</li>
        <li>[Attraction 3 — with brief description]</li>
    </ul>
    
    <!-- Place external link on at least one page (rubric B1) -->
    <p>Learn more at the 
    <!-- RUBRIC B1: external link with target="_blank" -->
    <a href="[EXTERNAL_URL]" target="_blank">official [CITY_NAME] website</a>.
    </p>
</section>

<aside class="sidebar">
    <h3>Did You Know?</h3>
    <p>[Fun fact or related info about the city]</p>
    <p>Source: <a href="[SOURCE_URL]" target="_blank">[Source Name]</a></p>
</aside>
```

### contact.html — Form Page

See `skills/form-validation.md` for the complete form template.

---

## Rubric Element Placement Strategy

Spread required elements across pages so no single page is overloaded:

| Element | Suggested Page | Rubric |
|---|---|---|
| Ordered list (3+ items) | index.html | B2 |
| Unordered list (3+ items) | capital.html or city2.html | B3 |
| Table (3–6 cols × 3–6 rows) | index.html | B4 |
| External link with `target="_blank"` | Any city page | B1 |
| Form with placeholders | contact.html | D |
| JS email validation | contact.html / script.js | D1 |
| Float property | Any page via CSS | C2 |
| Absolute positioning | Any page via CSS | C3 |
| Relative positioning | Any page via CSS | C3 |

**NOTE:** Semantic elements (`header`, `nav`, `section`, `aside`) must appear on **EVERY** page, not just one.

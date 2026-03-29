# D277 Skill: Hosting Guide — GitLab & GitLab Pages

> All D277 work is done through WGU's GitLab environment. GitLab Pages is the hosting method for rubric section E.

---

## Overview

WGU provides each student with a GitLab environment that includes:
- A **Git repository** for version control of your project files
- A **CI/CD pipeline** that automatically deploys your site to **GitLab Pages**
- A **live URL** where evaluators can view your hosted site

Everything runs through GitLab. No external hosting platforms.

---

## Step-by-Step Setup

### 1. Access WGU GitLab

- Find the GitLab link in the **Web Links** section of the Task 2 overview in your course
- Sign in with your WGU student credentials
- If prompted, click the blue **Sign In** button

### 2. Navigate to the Course Area

1. Select the **Students** subgroup
2. Select **D277 Front-End Web Development**
3. Expand the **Build** menu → select **Pipelines** (confirm the pipeline exists)
4. Use the breadcrumb trail to return to the main page

### 3. Find or Create Your Repository

1. Navigate to the **Student Repos** subgroup
2. Search for your repository using your **WGU username** or **student ID**
3. If your repo doesn't exist yet, follow the course instructions to create it

### 4. Create a Working Branch

1. In your repository, create a new branch from `main`
2. This is where you'll do all your work
3. Confirm the branch appears in the branch dropdown

### 5. Clone the Repository Locally

Use Git to clone your remote repo to your computer:

```bash
git clone https://gitlab.com/[wgu-path]/[your-repo-name].git
cd [your-repo-name]
git checkout [your-working-branch]
```

WGU recommends **Visual Studio Code** as your IDE, but any text editor works (Notepad++, Atom, Brackets, etc.).

### 6. Add Your Project Files

Place all your files in the repository root:

```
your-repo/
├── index.html
├── capital.html
├── city2.html
├── city3.html
├── contact.html
├── style.css
├── script.js
├── images/
│   ├── state-hero.jpg
│   ├── capital.jpg
│   ├── city2.jpg
│   └── city3.jpg
└── .gitlab-ci.yml    ← may already exist from the pipeline
```

### 7. Push to GitLab

```bash
git add .
git commit -m "D277 Task 2 - initial site build"
git push origin [your-working-branch]
```

If submitting from `main`:
```bash
git checkout main
git merge [your-working-branch]
git push origin main
```

### 8. CI/CD Pipeline Deploys Automatically

Once you push to the correct branch, the GitLab CI/CD pipeline runs and deploys your files to GitLab Pages. Wait a few minutes for it to complete.

Check pipeline status:
- Go to your repository → **Build** → **Pipelines**
- Look for a green checkmark (passed) or red X (failed)
- If failed, click the pipeline to see error logs

### 9. Find Your Live URL

Your hosted site URL follows this pattern:
```
https://[your-username].gitlab.io/[repo-name]/
```

Or check:
- Repository → **Deploy** → **Pages** (if available in the menu)
- The pipeline job output will also print the URL

---

## .gitlab-ci.yml

Your repository may already include a CI config from the course pipeline. If it doesn't exist or you need to create one, use:

```yaml
pages:
  stage: deploy
  script:
    - mkdir .public
    - cp -r * .public
    - mv .public public
  artifacts:
    paths:
      - public
  only:
    - main
```

This tells GitLab to:
1. Copy all your files into a `public/` directory
2. Serve that directory as a static website via GitLab Pages

**Note:** If the course provides a different CI config, use theirs instead.

---

## Critical File Rules for GitLab Pages

### All paths must be relative

```html
<!-- CORRECT -->
<link rel="stylesheet" href="style.css">
<img src="images/capital.jpg" alt="Capital city">
<a href="capital.html">Capital</a>

<!-- WRONG — absolute paths will break on GitLab Pages -->
<link rel="stylesheet" href="/Users/me/project/style.css">
<img src="C:\project\images\capital.jpg" alt="Capital city">
```

### No spaces in file names

```
CORRECT:  city-2.html, state-hero.jpg, my-style.css
WRONG:    city 2.html, state hero.jpg, my style.css
```

### Case sensitivity matters

GitLab Pages runs on Linux, which is case-sensitive:
```
If your CSS says:  src="images/Capital.jpg"
But the file is:   images/capital.jpg
→ It will NOT load. Names must match exactly.
```

### All files must be committed

If a file isn't tracked by Git, it won't deploy. Verify with:
```bash
git status
```
Any files showing as "untracked" need to be added with `git add`.

---

## Testing Before You Push

Always test locally first:

1. Open `index.html` directly in your browser (File → Open or double-click)
2. Click through all navigation links — do they work?
3. Does the CSS load? (Page should be styled, not plain)
4. Do images display?
5. Go to contact page — type mismatched emails. Does the JS feedback appear?
6. Check the external link — does it open in a new tab?

If everything works locally with relative paths, it will work on GitLab Pages.

---

## Post-Deploy Verification Checklist

- [ ] All 5 pages load at the hosted URL
- [ ] Navigation works between every page
- [ ] `style.css` loads (pages are styled, not unstyled HTML)
- [ ] All images display correctly
- [ ] JavaScript email validation works on the contact page
- [ ] External link opens in a new tab
- [ ] Content matches your local files exactly

---

## ZIP Packaging (Rubric F)

After confirming the hosted site works:

1. Select ALL project files in your local repository (HTML, CSS, JS, images folder)
2. **Do NOT include** `.git/` folder, `.gitlab-ci.yml` (unless required), or any IDE config files
3. Compress into a ZIP file
4. Name it clearly: `D277-Task2-[YourName].zip`
5. File name rules: only letters, numbers, spaces, and `! - _ . * ' ( )`
6. Must be under 400 MB

**Verify the ZIP:**
1. Unzip into a temporary folder
2. Open `index.html` from the temp folder in your browser
3. Confirm it works identically to the hosted version

**CRITICAL:** The ZIP contents must exactly match the hosted GitLab Pages site. If you make changes after creating the ZIP, push the changes to GitLab AND recreate the ZIP.

---

## Troubleshooting

### Pipeline fails
- Check the pipeline logs for error messages
- Common cause: `.gitlab-ci.yml` syntax error or missing file
- Make sure all referenced files exist and are committed

### Site deploys but pages are unstyled
- Verify `style.css` is in the same directory as your HTML files
- Check that the `<link>` tag uses `href="style.css"` (no path prefix)
- Check browser dev tools (F12 → Console) for 404 errors

### Images don't load on hosted site but work locally
- Check case sensitivity: `Images/` ≠ `images/`
- Verify image files are committed: `git status`
- Confirm the `src` path matches exactly

### Pages return 404
- Make sure `index.html` is in the root (or in `public/` if your CI copies it there)
- Check that the pipeline completed successfully
- Wait a few minutes — GitLab Pages can take time to propagate

### Git push rejected
- Pull first: `git pull origin main`
- Resolve any merge conflicts
- Push again

---

## Git Quick Reference

```bash
# Check what's changed
git status

# Stage all changes
git add .

# Commit with a message
git commit -m "Updated city data and fixed nav links"

# Push to GitLab
git push origin main

# Pull latest from GitLab
git pull origin main

# See commit history
git log --oneline
```

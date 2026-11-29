# Quinsha Academic Portfolio — Jekyll

A clean academic/research/engineering portfolio prepared for GitHub Pages.

## 1. Upload to GitHub

For the simplest setup, create a repository named:

`YOUR-GITHUB-USERNAME.github.io`

Then upload the **contents of this folder** to the repository root.

Recommended:
- Branch: `main`
- Keep `_config.yml`, `_layouts/`, `_includes/`, `_data/`, `assets/`, etc. at the repository root.
- Do not put the whole `quinsha-academic-portfolio-jekyll` folder inside another folder.

## 2. GitHub Pages

In the repository:

`Settings → Pages`

Choose deployment from the `main` branch and the repository root.

After GitHub finishes building the site, it will be available at:

`https://YOUR-GITHUB-USERNAME.github.io/`

## 3. Where to edit content

### Main pages

- `index.md` — homepage
- `about.md` — biography/profile
- `research.md` — research interests
- `achievements.md` — achievements/milestones
- `writing.md` — technical writing
- `contact.md` — contact links

### Projects

- `_data/projects.yml` — project cards shown on the homepage/projects page
- `projects/smart-shoes.md` — detailed Smart Shoes case study
- Add additional project pages under `projects/`

### Global design

- `_layouts/default.html` — common HTML shell
- `_includes/navbar.html` — navigation
- `_includes/footer.html` — footer
- `_includes/project-card.html` — reusable project card
- `assets/css/style.css` — global CSS
- `assets/js/main.js` — mobile navigation behavior

## 4. Why this structure is useful

You do **not** need to copy the navbar/footer into every page.

Jekyll builds the pages using:

- `_layouts/default.html` → common page structure
- `_includes/navbar.html` → reusable navbar
- `_includes/footer.html` → reusable footer
- `_data/projects.yml` → reusable project data
- individual `.md` files → only the page-specific content

This is similar in concept to PHP `include`, except the pages are assembled during the Jekyll build.

## 5. Adding a new project

1. Add a project entry to `_data/projects.yml`.
2. Create a new Markdown page under `projects/`.
3. Add front matter such as:

```yaml
---
layout: default
title: My New Project
permalink: /projects/my-new-project/
---
```

4. Write the project content in Markdown.

The project card can then link to the new page.

## 6. Adding images

Put project images in:

`assets/images/`

Then reference them in Markdown with:

```markdown
![Project photo]({{ '/assets/images/project-photo.jpg' | relative_url }})
```

For project cards, add an `image` field to `_data/projects.yml`:

```yaml
image: "/assets/images/project-photo.jpg"
```

## 7. CV

Replace:

`cv/PUT-CV-HERE.txt`

with:

`cv/quinsha-riza-cv.pdf`

The Contact page already points to that filename.

## 8. Important placeholders to replace

Before publishing, update:

- GitHub URL
- LinkedIn URL
- email address
- exact competition results
- verified awards/achievements
- project photographs
- experimental results
- circuit diagrams
- quantitative measurements
- final CV

Avoid adding claims that cannot be supported by evidence.

## 9. Design philosophy

The visual design intentionally favors:
- academic/research presentation
- technical credibility
- readable typography
- evidence over decoration
- project depth over a long list of activities

The Smart Shoes project is currently treated as the flagship case study.

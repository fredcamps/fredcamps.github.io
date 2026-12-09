# CLAUDE.md

## Project
Personal GitHub Pages site for Fred Campos: a career intro as a software engineer focused on **data platforms**.

Goal: keep the site in sync with the **latest version of the resume**.

## Files
- `index.html`: landing page (intro, skills, projects, contact).
- `resume.html`: full resume page.
- `styles.css`: shared styles.
- Static site, no build step. Served by GitHub Pages from `main`.

## Workflow: "sync resume in portfolio"
When asked to sync the resume in the portfolio:

1. **Find the source.** Pick the most recently modified resume file in `~/Documents`
   (e.g. `ls -t ~/Documents | grep -iE 'resume|cv'`). Say which file you picked.
2. **Read it fully** (PDF/DOCX) before editing anything.
3. **Diff against the site.** Compare it with `resume.html` and `index.html`. List the changes
   (roles, dates, skills, projects, contact info) and show this list before editing.
4. **Apply the changes.** Edit `resume.html` first, then `index.html` so the summary,
   skills and project tags match. Keep the current HTML structure, classes and styling.
   Don't redesign anything unless asked.
5. **Verify.** Open the pages locally and check that the content is consistent, the links
   work (including the resume link in the contact section) and the layout isn't broken.

## Rules
- The resume file in `~/Documents` is the source of truth. Don't make up or embellish content.
- Read files outside the project only; never modify them.
- Never commit or push unless asked.

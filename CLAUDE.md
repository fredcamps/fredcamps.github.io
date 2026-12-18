# CLAUDE.md

## Project
Personal GitHub Pages site for Fred Campos: a career intro as a software engineer focused on **data platforms**.

Goal: keep the site in sync with the **latest version of the resume**.

## Files
- `index.html`: landing page (intro, skills, projects, contact).
- `resume.html`: full resume page.
- `styles.css`: shared styles.
- `fred_campos.resume.docx.pdf`: the resume, and the source of truth for the site.
  The Resume cards in the "Get in Touch" sections of both pages link to it.
- Static site, no build step. Served by GitHub Pages from `main`.

## Workflow: "sync resume in portfolio"
When asked to sync the resume in the portfolio:

1. **Use the source.** The source is `fred_campos.resume.docx.pdf` in the project root.
   If the file is missing, stop and ask.
2. **Read it fully** (PDF/DOCX) before editing anything.
3. **Diff against the site.** Compare it with `resume.html` and `index.html`. List the changes
   (roles, dates, skills, projects, contact info) and show this list before editing.
4. **Apply the changes.** Edit `resume.html` first, then `index.html` so the summary,
   skills and project tags match. Keep the current HTML structure, classes and styling.
   Don't redesign anything unless asked.
5. **Verify.** Open the pages locally and check that the content is consistent, the links
   work (including the resume link in the contact section) and the layout isn't broken.

## Rules
- `fred_campos.resume.docx.pdf` is the source of truth. Don't make up or embellish content.
- Never edit or replace the PDF. It is updated by hand.
- **Strict mirror: drop anything that isn't in the resume file.** If resume content on the site
  (a role, bullet, metric, skill, tag, tech-stack item, section, certification, project highlight)
  is not in the resume file, remove it, even if it was true or added earlier. Don't keep it
  "because it's still accurate".
  - Applies to: all of `resume.html`, plus the hero subtitle/tagline and Technical Skills in `index.html`.
  - Does not apply to site-only parts: navigation, GitHub Projects cards, contact links, footer, styling.
  - When a whole section would be emptied, list it in the change list and confirm before deleting it.
- Files outside the project (e.g. `~/Documents`) are read-only: never modify them.
- Never commit or push unless asked.
- Commit messages are straightforward Conventional Commits: `type(scope): short summary`,
  lowercase, imperative, under 72 chars (e.g. `docs(resume): sync with latest pdf`).
  Skip the body unless the why isn't obvious. No filler and no AI co-author trailers.

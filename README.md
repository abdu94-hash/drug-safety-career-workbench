# Drug Safety Career Workbench

Companion tools to *Hired in Drug Safety: The Résumé, Interview and Job Search Playbook for Pharmacovigilance Careers*,
Dr. Hafez Selim, MD, PhD, Selim Medical Press.

**Live site:** https://abdu94-hash.github.io/drug-safety-career-workbench/

The book's worksheets, trackers and self-scored assessments, in a form readers can fill in, check
and keep. The site is one self-contained `index.html`: no build step, no server code, no external
requests, no tracking. What a reader types is saved only in their own browser (with a backup and
restore button on the home page). Nothing leaves the browser.

## Interactive tools

| Stage | Tool | Book | Link |
| --- | --- | --- | --- |
| Choose a role | Posting decoder | Ch. 2, 4 · A1 | https://abdu94-hash.github.io/drug-safety-career-workbench/#decoder |
| Build evidence | Evidence inventory | Ch. 4, 5, 7 · A2 | https://abdu94-hash.github.io/drug-safety-career-workbench/#evidence |
| Build evidence | Résumé line checker (five checks out of ten) | Ch. 4, 5, 7 | https://abdu94-hash.github.io/drug-safety-career-workbench/#resume |
| Build evidence | ATS résumé builder (Word, plain text and PDF; keyword match) | Ch. 4, 5, 7, 8 | https://abdu94-hash.github.io/drug-safety-career-workbench/#builder |
| Build evidence | AI edit audit | Ch. 5 · A3 | https://abdu94-hash.github.io/drug-safety-career-workbench/#aiaudit |
| Search | Application tracker and 30-day review | Ch. 6, 16 · A4 | https://abdu94-hash.github.io/drug-safety-career-workbench/#tracker |
| Search | Weekly routine planner | Ch. 6 · A5 | https://abdu94-hash.github.io/drug-safety-career-workbench/#weekly |
| Search | Contact tracker | Ch. 6 · A6 | https://abdu94-hash.github.io/drug-safety-career-workbench/#contacts |
| Search | Agency submission log | Ch. 6 · A7 | https://abdu94-hash.github.io/drug-safety-career-workbench/#agency |
| Search | LinkedIn profile worksheet | Ch. 6 · A11 | https://abdu94-hash.github.io/drug-safety-career-workbench/#linkedin |
| Screen and panel | Master timeline checker | Ch. 8 · A8 | https://abdu94-hash.github.io/drug-safety-career-workbench/#timeline |
| Screen and panel | Recruiter screen script | Ch. 9 · A10 | https://abdu94-hash.github.io/drug-safety-career-workbench/#screen60 |
| Screen and panel | STAR story bank | Ch. 10 · A9 | https://abdu94-hash.github.io/drug-safety-career-workbench/#star |
| Screen and panel | Oral rubric scorer | Ch. 9, 10, 13 · A15 | https://abdu94-hash.github.io/drug-safety-career-workbench/#oral |
| Assessments | PV knowledge screen, full 30 items | Ch. 12 | https://abdu94-hash.github.io/drug-safety-career-workbench/#screen |
| Assessments | Assessment score sheet (all eight assessments) | Ch. 12 · A14 | https://abdu94-hash.github.io/drug-safety-career-workbench/#scoresheet |
| Offer and growth | Offer comparison sheet | Ch. 15 · A13 | https://abdu94-hash.github.io/drug-safety-career-workbench/#offer |
| Offer and growth | Promotion evidence ledger | Ch. 16 · A12 | https://abdu94-hash.github.io/drug-safety-career-workbench/#promotion |

A link ending in `#tool` opens that tool directly (after a one-time educational-use notice, which the
browser remembers). Every sheet exports to CSV and prints.

The ATS résumé builder writes a plain, single-column résumé (standard headings, no tables, columns,
images, headers or footers; contact details in the body) and generates the Word file in the browser
with no library or upload. It imports dates from the master timeline, adds the book's scope labels to
system terms and work samples, flags unscoped terms and hidden actors, and lists which terms from a
pasted posting the résumé already uses.

## Downloads

Editable files in [`downloads/`](downloads/):

- `resume-templates.docx`: four Word layouts (graduate or fresher CV, clinical career changer,
  experienced PV, physician or medical reviewer) with placeholders, scope-label guidance and no persona content.
- `worksheets-A1-A15.docx` (and `.md`): all fifteen blank forms from Appendix A.
- `job-search-tracker.xlsx`: applications by stage with a 30-day review that counts itself, plus
  contacts, agency log (with a duplicate-requisition check), weekly routine and master timeline (with gap check).
- `pv-knowledge-screen-30.docx` (and `.md`): the full 30-item PV knowledge screen, with the answer key
  and scoring sheet on separate pages. The book prints 16 of these items.

The full assessment materials for assessments 2 to 8 are in chapter 12 of the book; the score sheet here
holds their dimensions and critical errors only.

## Publishing

GitHub Pages serves the `main` branch from the repository root. `.nojekyll` stops GitHub from
running Jekyll over the site.

## Corrections

Please open an issue on this repository.

## Licence and notice

© Dr. Hafez Selim. For education only. Not career, legal, immigration or medical advice, and no tool
predicts whether anyone will get a job. Score bands and thresholds are working rules from the book,
not standards; no employer is known to use them. Regulatory content is dated November 2026; check
current text before relying on it. All examples are fictional. The views expressed are the author's
personal views and do not represent any current or former employer, client, institution,
professional society or regulatory body.

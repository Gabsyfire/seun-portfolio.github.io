# Task 6: Dataverse storage case study

Published the supplied article (`dataverse-storage-article.md` plus 9 screenshots) as a
case study page in the site's existing layout.

## Files changed
- [x] `projects/dataverse-storage-optimisation.html` — NEW, 12 sections
- [x] `assets/images/projects/dataverse-storage/` — 9 screenshots
- [x] `css/project-detail.css` — `.detail-table` and `.project-content ol` (the site had neither)
- [x] `index.html` — Featured Projects card, placed first (newest-first precedent)
- [x] `sitemap.xml` — new URL first among projects; homepage lastmod bumped
- [x] `index.html` — also listed first in the Insights & Articles grid, with an inline
      SVG illustration following the SharePoint card (the only other published article);
      the Unsplash images in that grid belong to the Coming Soon placeholders

## Decisions
**Placed in `projects/`, not the blog.** It is client delivery work with architecture,
metrics and lessons, which is what the other 14 pages in `projects/` are. The blog grid
is thought-leadership. Both folders already share the same `project-detail.css` shell,
so moving it later is a file rename plus two link changes.

**The ASCII architecture block became an inline-SVG schematic.** `tasks/lessons.md`
requires a real schematic on every case study page, and the site has no `pre`/`code`
styling, so a monospace block would have needed new CSS and still looked foreign. The
topology and every label are the same. All prose is verbatim.

**Tables needed new CSS.** `.detail-table-wrap` scrolls horizontally on narrow screens
so the page itself never overflows.

## Known placeholder
The "After" database figure in the Before vs After table is an estimate:
**~41 GB** and **&minus;29%**, with 29% also in the page title, the card heading, the
card stat tile and the meta description. The final figure replaces all five.

## Verification
- [x] Tag balance across all 20 pages; sidebar links to section ids 1:1 (12 of 12)
- [x] All 9 images return 200 and load; the first screenshot run's failures were the
      documented lazy-loading artefact, re-checked with eager loading
- [x] Rendered dark at 1440px and light at 375px: 0px horizontal overflow, no page errors
- [x] sitemap.xml well-formed; every URL resolves to a file
- [x] No em dashes in rendered content (the only `&mdash;` left in the repo are the
      examples inside `tasks/lessons.md` that document the rule itself)

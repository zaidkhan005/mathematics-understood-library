# Self-check record — Interactive arithmetic activities

**Files:** [Chapter 1](../docs/activities/ch01-place-value.html), [Chapter 2](../docs/activities/ch02-addition-subtraction.html), [Chapter 3](../docs/activities/ch03-multiplication-division.html)  
**Status:** Static source inspection by the author. Not browser-tested, learner-tested or independently reviewed.

## Checks performed

- Checked that all three HTML pages have a document title, language attribute, responsive viewport and semantic sections.
- Checked that each page has one paired script block and at least one no-script explanation.
- Checked that referenced activity targets exist: the Chapter 2 lesson links to the negative-balance, error-spotting, make-100 and route-to-37 activities.
- Checked the arithmetic behind the feedback:
  - A digit moving one place left becomes ten times its previous value.
  - 38 + 27 = 65; 15 ones are regrouped as one ten and five ones.
  - ₹7 − ₹20 = −₹13, representing a debt of ₹13.
  - Three different combinations must each total ₹100.
  - A route from 100 to 37 must subtract 63 in total.
  - Four rows of six eggs contain 24 eggs.
  - 18 ÷ 3 = 6 in both sharing and grouping contexts, with different meanings.
  - The area pieces for a 24 m by 13 m garden are 200, 60, 40 and 12 square metres, totalling 312 square metres.
- Checked that every activity has written fallback information so the key explanation is available when JavaScript is unavailable.
- Added a GitHub Pages workflow and a `.nojekyll` marker for the static learning site.

## Limitations

- A deployment was attempted (workflow run 5) but failed at `actions/configure-pages` with a 404 because the repository does not yet have a Pages site configured. The artifact upload and publish steps were skipped.
- The repository's GitHub Pages source must be set to **GitHub Actions** before the site can be deployed. The action's automatic enablement option requires a token other than the default `GITHUB_TOKEN`.
- The live URL and the successful completion of a Pages deployment have not been verified.
- The activities have not been tested in a real browser, with assistive technology, on multiple devices, or with learners.
- No learner testing, classroom trial or learning-effectiveness study has been conducted.

Do not describe these activities as learner-tested or as a live website until the deployment and testing are completed.

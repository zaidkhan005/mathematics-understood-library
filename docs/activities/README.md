# Interactive mathematics activities

These are small, dependency-free HTML activities that accompany the Arithmetic chapters. They use plain HTML, CSS and JavaScript; no account, framework, package installation or external service is required.

## Files

- [Chapter 1 — Place value](ch01-place-value.html)
- [Chapter 2 — Addition and subtraction](ch02-addition-subtraction.html)
- [Chapter 3 — Multiplication and division](ch03-multiplication-division.html)

## Run locally

Download the repository and open any activity HTML file in a modern browser. The activities also include a short no-JavaScript explanation in each section so that the key learning is not hidden when scripts are unavailable.

## Publish as a website

The repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml`. To publish the activities, open the repository's **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. Then run the workflow or push a change under `docs/`.

The expected site address is:

`https://zaidkhan005.github.io/mathematics-understood-library/`

The live address should be considered unverified until the Pages setting is enabled and the deployment workflow succeeds.

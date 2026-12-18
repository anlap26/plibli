# plibli.com

Deploy-only repo for https://plibli.com/ (Plibli). Nothing is edited here.
Source of truth: `games/` in anlap26/anlap26.github.io. The workflow checks that repo out, runs
`node scripts/publish-plibli.mjs` (root-based copy, canonical/sitemap/robots on plibli.com) and publishes it with GitHub Pages.
Runs twice an hour, on every push to this repo, on a `publish` repository dispatch, and on demand: `gh workflow run deploy.yml -R anlap26/plibli`.
A push here republishes whatever is currently on `main` of anlap26/anlap26.github.io. It does not publish a pull request branch.

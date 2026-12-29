# xenograph-org.github.io: the front desk

The front desk of the Xenograph library. Later it will hold the home, browse and search pages, the address index and
the forwarding pages at permanent addresses (`/records/<id>/`, `/events/<slug>/` ...). For now it is a single page
saying that the library is being set up, with a link to the archive at https://xenograph.org.

- `index.html`: the page, in the website's own look, marked `noindex` so search engines leave it out.
- `logo.svg`: the website's logo.
- `.github/workflows/pages.yml`: publishes the two files with GitHub Pages on every push to `main`.

This repository has no custom domain: there is no CNAME file, and the workflow writes none. Keep it that way until the
library is ready to take over the archive's address: moving the address changes the live site.

## Publishing

1. Push these files to the `main` branch of this repository.
2. In the repository's Settings > Pages, set Source to "GitHub Actions". Leave "Custom domain" empty.
3. The `pages` workflow runs on the push (or start it from the Actions tab) and publishes the page at the
   organization's GitHub Pages address.

Licence: Apache 2.0 (`LICENSE`).

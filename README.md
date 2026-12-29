# The Xenograph front desk

This repository publishes the front desk of the Xenograph library at the organization's root address: the home
page, browse pages, one search box over every reading room, the address index, and the forwarding pages at the
permanent addresses of events and hubs. It holds no records and no record pages, and no built pages either: the
workflow builds them from the catalog with the pinned toolkit on every run.

| File | What |
|---|---|
| `build.yaml` | what this repository publishes (`part: front`), the toolkit release, the catalog and the address it is built for |
| `.github/workflows/pages.yml` | gets the catalog and every stacks shelf at the commit the catalog names, builds, checks, deploys to GitHub Pages |

There is no `CNAME` file. A custom domain, when there is one, is set in the repository's Pages settings and in
`build.yaml` (`base_url`).

## The library's addresses

The organization site (this repository) is served at the root; every other repository with Pages on is served at
`/<repository name>/` under the same address. The library uses that:

| Path | Served by |
|---|---|
| `/`, `/browse/`, `/search/`, `/events/<slug>/` (forwarders), `/collections/` ... | this repository |
| `/<room>/...` | each reading room (`ufo-early`, `ufo-1940s` ...) |
| `/api/...` | the `api` repository (generated: the JSON API, every record's JSON, the address index) |
| `/data/...` | the `data` repository (generated: the JSON under `/data/`) |
| `/records/<id>/` | the `records` repository (generated: a forwarding page to the record's room, withdrawn notices, merged forwarders) |

A permanent address never contains a repository name that changes: `/api/`, `/data/` and `/records/` are the
addresses the archive already uses, and their repositories are named after them. Each ID has one home (its stacks
shelf) and one page (in its room); everything else forwards.

**A folder here must never have the name of another repository with Pages on.** GitHub's documentation does not say
which one answers when the organization site has a folder `/api/` and a repository `api` publishes a project site;
reports say the project site wins and the folder becomes unreachable. The builder therefore never writes such a
folder, and `library catalog check` refuses a room or generated shelf named like a folder of the front desk.

## The generated repositories

`api`, `data` and `records` are repositories with only `build.yaml` (with `part: api`, `data` or `records`), this
workflow and a short README. The same files serve the reading rooms (`part: <room name>`).

Sizes at the archive's release v0.247.0 (66,211 records), estimated by the catalog: api 298 MB, data 202 MB,
records 50 MB; the GitHub Pages limit is 1 GB per site and the library's alarm is 700 MB. At the present bytes per
record, api reaches 700 MB at about 155,000 records and data at about 229,000.

## Publishing a step of a librarian operation

A librarian command that needs a deployment stops and says which sites to publish. For this repository and the
generated ones that is always after the flip: push the catalog commit the command made, then run this workflow
(Actions, "pages", Run workflow, `catalog_ref` empty). The command's next run (`--resume N --apply`) confirms the
pages answer and goes on. A reading room's first deployment in an operation comes before the flip and is built from
the operation's proposed catalog (`<work>/op-<n>/catalog`): commit that folder to a branch of the catalog and give the
branch as `catalog_ref` to the room's workflow.

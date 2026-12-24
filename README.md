# positron 3d interactive manuals

the site at https://manuals.positron3d.com: one folder per interactive assembly manual.

| manual | address | source |
|---|---|---|
| Positron V3.2 | https://manuals.positron3d.com/positron-32/ | https://github.com/erikbuild/positron32-interactive-manual |
| Prusawire 2026.R1 | https://manuals.positron3d.com/prusawire-r1/ | https://github.com/erikbuild/prusawire-interactive-manual |

## how the site is put together

| branch | holds |
|---|---|
| `main` | this file and `site/`: the page at the root of the site, and `CNAME`, which tells GitHub Pages the site's address |
| `gh-pages` | the site as GitHub Pages serves it, always one commit: the files of `site/` at the root, `.nojekyll`, and one folder per manual |

nobody edits `gh-pages`. each manual is built in its own repository and publishes itself from
there with `npm run deploy`. the publish replaces the manual's folder, copies `site/` of `main`
to the root, keeps every other folder as it is, and pushes the result as the branch's only
commit. so a change to `site/` shows after the next publish of any manual.

`site/` holds files only: every folder at the root of the site is a manual's.

## adding a manual

1. its repository gets `scripts/publish-pages.sh` and its tests from a manual that is already
   here, and a `deploy` script that names this repository and the manual's folder
2. `site/index.html` here gets a line for it, and the table above a row

## licenses

each manual's folder is a build of that manual's repository and comes under that repository's
license and credits: see the source column above.

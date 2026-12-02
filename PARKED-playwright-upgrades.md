# Parked: Playwright upgrades

*Parked 2026-12-02.* This branch holds no code, only this note: an idea to pick up later. It is
made from `ubl-2.6` as it was then; start the work from the `ubl-2.6` of that day, and drop this file.

**Proposal in one line:** one pin for Playwright, the package list derived from it, and upgrades
proposed by Dependabot and checked by the build, but adopted by a person.

The figures are rendered with Playwright **1.56.1** and its Chromium (build 1194). Upgrading it is a manual job today, and there is no check of what an upgrade changes, unlike draw.io, which has `tools/drawio_upgrade.py` in `kduvekot/ubl-work-on-svg-images` (it renders all 96 drawings with the old and the new version and ends in `VERDICT: SAFE` or `REVIEW`).

## Where the version is now

- `.github/workflows/build.yml`: `npm install -g playwright@1.56.1` (step "Artwork tools"); the list of packages Chromium needs, in "Dependencies" (taken from `playwright install-deps --dry-run chromium` for 1.56.1 on Ubuntu 24.04); the comment that 1.56.1 cannot install its browser on Ubuntu 26.04.
- `utilities/artwork/render.sh` and `utilities/artwork/README.md`: in the text.
- `utilities/artwork/export_drawio.js`: `PINNED_CHROME = '/opt/pw-browsers/chromium-1194/…'`, the Chromium preinstalled in Claude's cloud containers.

## Why not "always the latest"

Chromium does more than draw the PNGs: the export lets it lay out each label and writes where each line of text lands into the SVG. A new Chromium can lay out text slightly differently, so the SVGs could change without anyone editing a drawing, possibly all 96, the build then warning "the committed SVG is not what its drawing gives". A new version can also need other system packages (Chromium then does not start; the build uses the committed figures and says so in `ARTWORK-PROBLEMS.txt`), and each version supports a fixed set of Ubuntu versions. Like draw.io, it should stay pinned, and move only when someone decides to.

## Proposal: proposed and checked automatically, adopted by a person

- [ ] **a. One place for the version**, e.g. `utilities/artwork/package.json` with `"playwright": "1.56.1"`, read by the workflow, so that an upgrade is one line.
- [ ] **b. The package list from the pinned version itself**: "Dependencies" asks `npx playwright@<pin> install-deps --dry-run chromium` instead of a list kept by hand (Node is on the runner already).
- [ ] **c. Dependabot** on that `package.json`: a PR when a new Playwright appears; its build shows straight away whether the SVGs change (the existing warning). No change: merge; a change: look first.
- [ ] **d. Optional:** a `playwright_upgrade` check like `drawio_upgrade.py`, rendering with the old and the new version and comparing per figure.
- [ ] Keep `PINNED_CHROME` in `export_drawio.js` in step, or let it follow the pin.

Discussed in a Claude Code session on 2026-12-02, after [kduvekot/ubl#9](https://github.com/kduvekot/ubl/pull/9) moved Chromium's packages into "Dependencies".

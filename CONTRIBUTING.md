# Contributing

Thanks for helping. This repo holds rules data only; the checker lives in the [validator](https://github.com/Force-Organization-Army-Builder/fo_data_validator).

## Flow

1. Fork the repo (or branch, if you have write access).
2. Create a branch: `faction/<name>`, `fix/<what>`.
3. Make your change. See [docs/getting-started.md](docs/getting-started.md) and [docs/adding-a-faction.md](docs/adding-a-faction.md).
4. If players will notice the change, add a bullet under `## Unreleased` in [CHANGELOG.md](CHANGELOG.md).
5. Run `npm run validate` until it reports `0 errors`.
6. Run `npx prettier --write <files you changed>`.
7. Open a pull request and fill in the template. Cite where each value comes from.
8. A reviewer checks it against [docs/review-checklist.md](docs/review-checklist.md). Fix feedback by pushing to the same branch.

## Rules

- **Original data entry only.** Enter rules values and short rule text the format needs. Do not paste rulebook paragraphs or art.
- **Cite your source** for rules values (book and page, or the published reference you checked). Before encoding a rule, compare it with the game's authoritative published reference and flag any conflict in the pull request rather than choosing silently.
- **Ids are slugs and never change** once merged: saved army lists point at them.
- **Keep diffs small.** Don't reformat or edit records unrelated to your change.
- By submitting, you certify you wrote the contribution yourself and have the right to submit it. This repository has no license, so no reuse rights are granted beyond GitHub's terms of service.

## Changelog

The Force Org app shows [CHANGELOG.md](CHANGELOG.md) to players in Settings → Change log and when the source updates, so write it for them.

- Write changes that aren't released yet under `## Unreleased`.
- Each version has its own heading, newest first: `## 1.2.0`, or `## 1.2.0 - 2026-11-24` with the optional `YYYY-MM-DD` date. The number must match `version` in `game.json`.
- Keep the file beside `forceorg.json`. Don't list it in the manifest.

To release (maintainers): raise `version` in `game.json`, add a heading for it below `## Unreleased`, move the unreleased bullets under it, then tag the release once that is merged.

## Recommended branch protection (maintainers)

Template repositories don't copy settings. On `main`, enable:

- Require a pull request before merging, with at least one approving review
- Require status checks to pass: **`validate`**
- Block force pushes and deletion

## Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

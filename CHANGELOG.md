# Changelog

What changed in each release of the starter, for the person creating a site from it and for a
site carrying a change to the shared theme files over by hand. A site made from the starter keeps
no link to it, so each entry names the files a site would copy (the shared theme files) or
change (its own copy of a file it started from). The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/), where below 1.0 a minor version may change what a
site has to do.

## [0.2.0] - 2026-11-28

### Added

- Four guides in `docs/`: `STARTING_A_SITE.md` (from "Use this template" to a new site whose
  checks pass), `GITHUB_SETTINGS.md` (the repository's settings, how Claude sets them with `gh`,
  reads them back and tests the protection, and where to see them on GitHub's website),
  `DEVELOPER_GUIDE.md` (for a developer new to a site) and `FIRST_CONTENT.md` (a new site's real
  pages and photos, from planning to launch). A site made from 0.1.0 can copy all four.

### Changed

- The comments and documents no longer cite the first site's plans ("template plan T9", "plan
  D29"), which a new site does not have; each says its reason in plain words instead, or simply
  drops the reference. References to the old `docs/SITE_CHECKLIST.md`, which the starter never
  had, now name the handbook's chapter 12 item. The theme's comments also tell the first site's
  story without "the user" (who, in a new site, is that site's developer), name no page of the
  first site, and use American spelling. Comments only: no code changed. A site carrying
  this over copies the shared theme files and `docs/ROUTINES.md`, and makes the same changes by
  hand in its own `.github/dependabot.yml`, `site-packages/composer.json`, `phpstan.neon.dist` and
  `records/README.md`.
- `README.md`'s steps for starting a site moved into `docs/STARTING_A_SITE.md`; the README lists
  the guides instead.
- `CLAUDE.md` names the guides, and states the shared ports (10102 and 10103) instead of asking
  for a block of ports.
- The theme's `Version` is 0.1.1, since a comment in `patterns/` changed.

## [0.1.0] - 2026-11-27

### Added

- The starter as its own repository, from the first DTS site's `starter/` folder: the full child
  theme `themes/dts-starter/` (the shared theme files and a neutral site layer), `site.json`,
  the downloaded plugins in `site-packages/`, neutral test pages, its own contact form in
  `config/`, the tools pinned in `composer.json`, the three workflows and Dependabot's settings,
  the PHP checkers' settings, `docs/ROUTINES.md` with a blank `docs/SITE_SPECIFIC_ROUTINES.md`,
  `records/README.md`, a project `CLAUDE.md` to fill in, and this repository's license.

[0.2.0]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.2.0
[0.1.0]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.1.0

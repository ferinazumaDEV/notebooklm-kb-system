# Changelog

Notable changes, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

This is a kit of shell scripts rather than a package, so a "version" is a state of
the scripts and their documentation. Only `main` is supported; `git pull` is the
upgrade path.

## [Unreleased]

### Added

- **Dated notes (2026-09-23) across the README and `docs/`, from a review of upstream and
  Google sources.** Each note carries its date and its source; nothing earlier is rewritten.
  What they record: Google renamed NotebookLM to Gemini Notebook on 2026-07-16 (the CLI,
  the package and this repository keep the old name); a Preview, enterprise-only API exists
  and has no documented ask/chat operation, so "no supported API" still holds for the consumer
  product this kit drives; the published product limits (sources per notebook by plan,
  500,000 words or 200 MB per source, compute-based usage limits with a 5-hour refresh since
  2026-09-02); `notebooklm-py` 0.8.2 is the latest release on PyPI and upstream `main` already
  labels its unreleased work v0.9, so the `<0.9` pin stops at the next release by design;
  0.8.2 ships a master-token Android backend that this kit deliberately does not use; the
  default host is `notebook.google.com` since 0.8.1; two upstream reports that sharpen
  existing rules (an oversize `ask` payload surfaced as a misleading parse error on CLI
  0.7.3, fixed upstream in 0.8.0 — on the pinned 0.8.2 it is a `ChatError` with server
  status 3, issue #2425; the studio wait step reported `REMOVED` for finished generations,
  issue #2432);
  and Python 3.10, the floor upstream declares, reaches end of life in October 2026.
- **Dated notes (2026-11-23), from re-opening upstream and Google sources.** Nothing earlier is
  rewritten; the 2026-09-23 notes describe that day.
  - PyPI lists `notebooklm-py` 0.8.6, uploaded 2026-10-29, as the latest release, after 0.8.3
    (2026-09-26), 0.8.4 (2026-10-01) and 0.8.5 (2026-10-13); `Requires-Python` is still `>=3.10`
    (Source: [PyPI, release 0.8.6](https://pypi.org/project/notebooklm-py/0.8.6/) and the
    [PyPI JSON record](https://pypi.org/pypi/notebooklm-py/json), read 2026-11-23). The pin
    `>=0.8.2,<0.9` therefore now admits five releases, not one, and no 0.9 is published. This
    kit's scripts were not exercised against 0.8.3–0.8.6 in this review, so nothing is claimed
    about their behaviour on those releases.
  - A Google Workspace Updates post dated 2026-11-18 says Gemini Notebook "can now turn sources
    into interactive sites" (web, gradual rollout from 2026-11-16) (Source:
    [Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/11/transform-your-notes-and-research-into-dynamic-tools-with-Gemini-Notebook.html)).
    The post says nothing about an API, source limits or sessions, and this kit does not drive
    that output type.
- **Dated note (2026-12-07), from re-opening the Google source of the rename.** Nothing earlier
  is rewritten; the 2026-09-23 and 2026-11-23 notes describe those days. Google's own post,
  printed date "Jul 16, 2026", still resolves and reads "Today, we’re renaming NotebookLM to
  Gemini Notebook. It remains a standalone product" (Source:
  [blog.google](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/),
  read 2026-12-07; the page's structured data gives `datePublished` 2026-07-16). The text read
  from that post says nothing about an API, limits, sessions or authentication, and the word
  "redirect" was not found in it, so the redirect behaviour of existing links rests on the
  other sources cited in the README and FAQ, which were not re-opened today. The CLI, the
  package and this repository keep the old name; no script changed.
- **Dated notes (2026-12-14), from two Google posts dated 2026-12-09.** Nothing earlier is
  rewritten; the earlier dated notes describe their own days. No script changed.
  - Google says Gemini Notebook chat now runs on Gemini 4 reasoning models, with the upgrade
    "rolling out to Google AI subscribers now", and that "A new control now lets you fully
    disable web search in chat"; the post adds that "The web search control is available to
    everyone" (Source:
    [blog.google](https://blog.google/innovation-and-ai/products/gemini-notebook/better-quality-speed-gemini-notebook/),
    read 2026-12-14; the page's structured data gives `datePublished` 2026-12-09). The same post
    mentions "large source libraries (up to 600 sources)" and says an answer finishes "in the
    background" if the connection drops or the browser or app is closed. Its quality figures
    (hallucinations "dropped by 93%", citation frequency up 21%) are Google's own, reported on
    "NotebookBench, an evaluation framework covering everyday work and study scenarios"; the
    post gives no size, task list or methodology for it and the comparison is against Gemini 3.
    The post announces no API for notebook content or queries; its only mention of an API is
    that routing via the "Gemini Decisions API" is "arriving in the coming weeks" inside
    Notebook chat. It says nothing about authentication or session lifetime, and does not say
    which model accounts without a subscription get. This kit's scripts were not exercised against the updated chat
    in this review, so nothing is claimed about how the web search control or background
    completion appear through the CLI.
  - A Google Workspace Updates post, printed date "December 9, 2026", says Workspace
    administrators can see Gemini Notebook usage "at both the organization level and the
    individual user level" in the Gemini reports dashboard, and can query utilization events
    "using the Admin SDK Reports API (under gemini_in_workspace_apps) or BigQuery log exports"
    (Source:
    [Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/12/view-gemini-notebook-usage-metrics-in-the-Gemini-reports-dashboard-in-the-Admin-console.html),
    read 2026-12-14). This is admin reporting of usage events, not an API for notebook content
    or queries, so "no supported API" for the consumer product this kit drives is unaffected.
    The logged action names still carry the old product name. The linked Help Center and
    Reports API reference pages were not opened.
- **Dated note (2026-12-21), from a Google Workspace Updates post dated 2026-12-18.** Nothing
  earlier is rewritten; the earlier dated notes describe their own days. No script changed.
  The post, printed date "December 18, 2026", says "Gemini Notebook is expanding Studio
  artifacts with an immersive format in beta for Audio Overviews and a new comic creation
  experience powered by Nano Banana 3"; it states "There is no admin control for these
  features", gives the rollout as "Available now" and the availability as "all Google
  Workspace customers and users with personal Google accounts who are 18 years and older"
  (Source:
  [Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/12/more-ways-to-learn-with-immersive-audio-Overviews-and-comics-in-Gemini-Notebook.html),
  read 2026-12-21). The post states no generation limits per plan and says nothing about an
  API, authentication or sessions, and this kit does not drive those output types, so "no
  supported API" for the consumer product is unaffected. The Help Center pages and the two
  "News from Google" posts it links were not opened.

### Changed

- **`RELEASING.md` records the result of the licence check.** The v0.1.2 record
  (10.5281/zenodo.22923166) was archived with `agpl-3.0-or-later`: `.zenodo.json`
  works. Earlier records keep `apgl-v3` and are not edited.

## [0.1.2] — 2026-09-23

One purpose: find out, on a real record, whether `.zenodo.json` fixes the archived
licence id. Everything else in this version is the licence wording change that was
already on `main`.

### Added

- **`.zenodo.json`.** Zenodo's GitHub integration archived v0.1.0 and v0.1.1 with the
  licence id `apgl-v3`, which is not in Zenodo's licence vocabulary, while the
  repository declares AGPL-3.0-or-later; adding `CITATION.cff` did not change it
  (measured on the v0.1.1 record). This file hands Zenodo the licence explicitly,
  as the vocabulary id `agpl-3.0-or-later` (checked against
  `/api/vocabularies/licenses/agpl-3.0-or-later`), together with title, creators,
  description and keywords copied from `CITATION.cff`. Whether it fixes the
  archived licence is verified on the next release by reading
  `metadata.license.id` from the new Zenodo record; until then this is a change
  in what we send, not a claim about what Zenodo records.

### Changed

- **The licence is now AGPL-3.0-or-later, stated everywhere.** Until this change the
  repository said "AGPL-3.0" in every source header, both READMEs, the FAQ, the
  provenance notes and `CITATION.cff` — which is the "only" form. The cluster's
  licence policy for a service-with-a-moat has been AGPL-3.0-or-later since
  25 August 2026, and this repository had drifted from it. Nineteen occurrences
  moved in one change so that no two files disagree. `LICENSE` itself is untouched:
  it is the Free Software Foundation's text, and the "or later" choice is expressed
  in the notices, as the licence's own instructions say. This is a relaxation made
  by the sole copyright holder; it grants more, not less.

## [0.1.1] — 2026-09-22

### Added

- **`CITATION.cff`.** Until now this repository had none, so Zenodo derived the
  deposit metadata on its own, and the v0.1.0 record was archived with the license id
  `apgl-v3` while the repository declares AGPL-3.0. That id **is not in Zenodo's
  licence vocabulary**, which lists `agpl-3.0-only` and `agpl-3.0-or-later` and
  nothing resembling `apgl-v3`. The file carries the concept DOI read from the
  existing deposit, not a guessed one, and `AGPL-3.0-only` because that is what
  `LICENSE` and the README already say.

  **It did not fix the licence, and this entry said it would.** Measured after
  publishing v0.1.1: the deposit was minted with `{"id": "apgl-v3"}` again, with the
  citation file present and declaring `AGPL-3.0-only`. Whatever produces that id is
  upstream of `CITATION.cff`. Everything else in the deposit is correct — version,
  concept DOI, and an archive byte-for-byte identical to the tag across all 30 files.
  The mechanism is not established and is not guessed at here; see `RELEASING.md` for
  what to try next and how to test it without risking a deposit.
- **`RELEASING.md`.** The procedure for this repository, whose important half is that
  it is the *opposite* of a package repository: there is no `release.yml`, the tag
  triggers nothing, and publishing the GitHub Release **by hand** is what fires the
  Zenodo webhook and mints the version DOI. Doing that in a package repository breaks
  the run after PyPI has published, which is how two releases were repaired by hand on
  14 September 2026.
- **A bilingual README**, `README.es.md`, with a check that keeps the pair honest: it
  keys on a content hash of the English file rather than on a commit, so it survives
  squash merges and refuses a pull request that moves one side without the other.
- **`CONTRIBUTING.md` and `.github/CODEOWNERS`**, so the repository says how it
  actually works rather than leaving it to be inferred.

### Changed

- **The "~99%" figure now says what it is, everywhere it appears.** It is one
  documented comparison, not a benchmark, and reading it as a general claim was
  possible before this change. A number that travels without its scope is a number
  that will be quoted without it.
- Every GitHub Action is **pinned to a commit SHA**, with Dependabot keeping the pins
  current, and the workflows moved to `actions/checkout@v7` and `setup-python@v7`.

## [0.1.0] — 2026-09-06

First tagged release. The kit had been usable for a while, but nothing marked a
state you could point at, compare against, or roll back to.

### Fixed

- **The public installation path was broken.** Three separate blockers, found by
  the 2026-09-04 audit and all of the same shape: the scripts called a
  `notebooklm-py` CLI form the dependency had stopped accepting. Fixed, and the
  dependency is now pinned to `>=0.8.2,<0.9` so it cannot drift again silently.
- Minimum Python corrected to **3.10+**, which is what `notebooklm-py` actually
  requires.
- Virtualenv path handling made robust, and macOS compatibility improved by using
  alternatives to GNU-only tool flags.
- Query strings that look like options (`--help`) are passed as queries instead of
  being parsed by the CLI.

### Added

- **`healthcheck.sh`** — NotebookLM authentication is a browser session that rots on
  two clocks, and `doctor` / `auth check` report "valid" while every real call
  fails. This makes that failure loud instead of silent, with an email alert and a
  cooldown.
- **`tests/run.sh`** — 21 checks driven by a mock `notebooklm` binary, so the suite
  needs no Google account, no credentials and no network. Plus five more that run
  against the real CLI when it is present, which are the ones that catch the
  failure mode above.
- **CI on every push and pull request**: `bash -n` on all four scripts, `shellcheck`
  at warning severity, the mock-CLI harness, and a Windows job that parses
  `install.ps1` — the only Windows install path, which no Linux runner can execute.
- **`SECURITY.md`**, with the two things that matter said plainly: the auth profile
  is a *live Google session*, not a scoped token, and deleting it locally does not
  invalidate it; and everything placed in a notebook goes to Google by design.
- **Compatibility table and honest test coverage** in the README, including what is
  *not* covered and why.
- The unofficial-dependency warning moved **above** the installation instructions.
  It used to sit in the FAQ, 200 lines below the point where somebody installs.

[0.1.1]: https://github.com/ferinazumaDEV/notebooklm-kb-system/releases
[0.1.0]: https://github.com/ferinazumaDEV/notebooklm-kb-system/releases

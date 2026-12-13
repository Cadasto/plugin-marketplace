# Changelog

All notable changes to this catalog will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

- Keep a Changelog: https://keepachangelog.com/en/1.1.0/
- Semantic Versioning: https://semver.org/spec/v2.0.0.html

Versions here track the **catalog**, not the plugins it lists; see [docs/versioning.md](docs/versioning.md).

## [Unreleased]

## [1.32.0] - 2026-12-13

### Changed
- Manifest: `sdd` repinned to **v0.26.0**: `sdd-check context <SPEC> §<N>` prints one cited section of a specification, or one named part of it, and a section over 16,000 characters answers with its lead text and an outline of its parts; `context <REQ>` follows the same rule, with `--full` printing the section whole. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.31.0] - 2026-12-13

### Changed
- Manifest: `sdd` repinned to **v0.25.0**: archived identifiers stay reserved; `sdd-check next-id` gives the next free identifier, counting the archive page, and `/sdd-specify` assigns identifiers with it; the `archive` error no longer offers deleting the archive line, `context` on an archived id prints its archive row, and released changelog sections stop warning about the ids they cite. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.
- Docs: shortened the landing page's plugin cards, clarified the `sdd` contract and CI checks, and added PostgreSQL to the tagline.
- Docs: the landing page no longer shows the `openehr-assistant-dev` card; the plugin stays in the catalog and on its own page.

## [1.30.0] - 2026-12-13

### Changed
- Manifest: `sdd` repinned to **v0.24.0**: `/sdd-scaffold --tidy` moves retired requirements and withdrawn ADRs to one archive page and compacts the normative documents, with `sdd-check rules-diff` listing every rule a commit changed; the gate gains the `archive` and `citations` families; skills keep their main path in `SKILL.md` and rarer modes in skill-local references. `docs/upgrading.md` describes the move from 0.23.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.
- Docs: the plugin choice page gives `sdd`'s gate its Python 3.11 floor and says what still works without Python or a forge CLI; the landing page's `sdd` card names the tidy pass.

## [1.29.1] - 2026-12-12

### Changed
- Manifest: `go-coding` repinned to **v0.11.1**, a patch: the symbol hook stays silent where `gosym` cannot answer (a `grep` filtering piped output, a standard package's call, `func Test`, a type's method listing), and the main agent's three hints are counted apart from its subagents'. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `sdd` repinned to **v0.23.1**, a patch: `sdd-pr start` leaves a `none` code-index line out of the review brief, and a code-index command may start with `<worktree>`. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `go-coding` and `sdd` READMEs at the new tags.

## [1.29.0] - 2026-12-12

### Changed
- Manifest: `go-coding` repinned to **v0.11.0**: `gosym` asks `gopls` about several definitions at once, adds `callers`, and is a bare command in Claude Code, subagents included; a new hook names the `gosym` call when a search asks a Go symbol question. The plugin now ships a `bin/` folder, which claude.ai and Cowork do not install. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `sdd` repinned to **v0.23.0**: the code-index line of `docs/ai-workflow.md` may name a command with `<worktree>` in it, which `sdd-pr brief` fills in and `sdd-pr start` adds to the review brief. `docs/upgrading.md` describes the move from 0.22.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `go-coding` and `sdd` READMEs at the new tags.

## [1.28.0] - 2026-12-07

### Changed
- Manifest: `go-coding` repinned to **v0.10.0**: `go-coding` and `go-reviewer` route dependency vulnerabilities (`govulncheck`), `go.mod` hygiene and `tool` directives; `go-idioms` adds the newer `go fix` modernizers and `//go:fix inline`; the skills follow the Google style guide `4e404ae`, gopls v0.24 and go1.27.4. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `php-coding` repinned to **v0.3.0**: a Laravel seam (`laravel.md`), PHP 8.6 hints, symbol lookups through the `LSP` tool, and library rules re-read against their changelogs up to Guzzle 8.6.2, Monolog 3.13.0, OpenTelemetry SDK 1.19.0, Slim 4.16.1 and Symfony 8.2.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `pgsql-coding` repinned to **v0.2.0**: PostgreSQL 19 additions are labelled `## Needs PostgreSQL 19` and its behaviour changes `## Changes on PostgreSQL 19`, a server upgrade routes to `versions.md`, and `REPACK (CONCURRENTLY)` locking is corrected; the floor stays PostgreSQL 18. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `go-coding`, `php-coding` and `pgsql-coding` READMEs at the new tags.

## [1.27.1] - 2026-12-03

### Changed
- Manifest: `sdd` repinned to **v0.22.1**, a patch: `sdd-pr board` also lists a branch that has delivery notes and no findings file yet, so a delivery stopped at its gate shows before its first review pass. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.27.0] - 2026-12-02

### Changed
- Manifest: `sdd` repinned to **v0.22.0**: `/sdd-intake`, run only on request, takes one idea to a design note and draft documents and stops at the spec gate; documents can name their issue and a change set's siblings reach the reviewers; `sdd-pr status` blocks a merge while the branch adds a dependency that will not resolve once merged; a repository can opt in to keeping its backlog as GitHub issues. `docs/upgrading.md` describes the move from 0.21.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.26.0] - 2026-11-30

### Changed
- Manifest: `sdd` repinned to **v0.21.0**: a program running the skills headlessly can ask the maintainer through `sdd-pr ask`, read the delivery's ready line, and get the review package, findings, re-review rule and reviewer roster as JSON; `references/headless.md` lists what it relies on, all opt-in. `docs/upgrading.md` describes the move from 0.20.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.25.0] - 2026-11-29

### Changed
- Manifest: `sdd` repinned to **v0.20.0**: `sdd-pr status --json` prints the status report's facts as JSON with a `schema_version`, and `sdd-pr board` lists every branch of the clone that has a findings file, with its passes and open counts. `docs/upgrading.md` describes the move from 0.19.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.24.0] - 2026-11-21

### Changed
- Manifest: `sdd` repinned to **v0.19.0**: `sdd-check` and `sdd-pr` need Python 3.11 or newer and name an older one; `/sdd-deliver` opens every pull request as a draft and `/sdd-close` marks it ready when it pushes the close-out; a change amends the sentence that holds its topic in place, and a new ADR records only a decision nothing else covers. `docs/upgrading.md` describes the move from 0.18.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.23.0] - 2026-10-31

### Changed
- Manifest: `sdd` repinned to **v0.18.0**: workers start from a filled brief with a code map, and a mechanical task may run on a cheaper model; `/sdd-review` reads the whole branch unless asked for `--since-last`; an area-prefixed id may carry up to two sub-areas; and fixes align the references, the tools and the scaffold templates. `docs/upgrading.md` describes the move from 0.17.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `go-coding` repinned to **v0.9.0**: the `go-coding` skill bundles `gosym`, which answers a Go symbol question (where a symbol is defined, who uses, implements or calls it) in one shell call; the skills, the Cursor rule and `go-reviewer` route their lookups through it, and the session line names its path. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.
- Docs: `sources.json` pulls the `go-coding` README at the new tag.

## [1.22.0] - 2026-10-27

### Added
- Plugins: `pgsql-coding` at **v0.1.0**, PostgreSQL 18 coding standards: queries, `jsonb`, schema, indexing, plan analysis and safe migrations, with a SQL reviewer and an `EXPLAIN` plan analyst. Category `development`, beside `go-coding` and `php-coding`.
- Docs: `pgsql-coding` gets a site page, a nav entry, an `llms.txt` line, a home-page card and rows in `pages/choose.md`; `sources.json` pulls its README at `v0.1.0`.

### Changed
- Manifest: `sdd` repinned to **v0.17.0**: a retired requirement keeps its section in place and the drift gate stops warning on it; `/sdd-specify` retires a requirement on request. `docs/upgrading.md` describes the move from 0.16.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `go-coding` repinned to **v0.8.1**: the Go standards move to a Go 1.27+ floor, and Go symbol questions (where defined, who uses, implements or calls it) go to the `gopls` command line. On Cursor, the session line and the skill nudge arrive as `additional_context`, the nudge on Cursor 3.9.8 or newer. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `php-coding` repinned to **v0.2.1**: on Cursor, the session-start and format-on-save hooks read the workspace from `CURSOR_PROJECT_DIR` instead of the plugin install, and the session line arrives as `additional_context`. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.
- Docs: `sources.json` pulls the `go-coding` README at the new tag; `pages/choose.md` lists Go 1.27 and golangci-lint v2.13.0 or newer for `go-coding`.
- Docs: `sources.json` pulls the `php-coding` README at the new tag.

## [1.21.0] - 2026-10-25

### Changed
- Manifest: `sdd` repinned to **v0.16.0**: the maintainer's instruction outranks a specification sentence and the lane the maintainer names is final; RFC-2119 force goes only to what a caller relies on, with a guard proof only for a new obligation; wrong behaviour is never a suggestion, a defect in a changed file is fixed there, and the backlog stays short; the per-task review is off by default and the document reviewer runs only when something normative changed; the PR body drops its checklist. `docs/upgrading.md` describes the move from 0.15.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the `sdd` README at the new tag.

## [1.20.0] - 2026-10-19

### Changed
- Manifest: `sdd` repinned to **v0.15.0**: a review pass reads less and blocks on less (the conformance reviewer guards only the MUSTs a change wrote, `agents.skip` keeps data from every reviewer, no re-review for a fix that only rewords text), findings and PR bodies get a length limit, and the review panel is removed. `docs/upgrading.md` describes the move from 0.14.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `go-coding` repinned to **v0.7.0**: `go-reviewer` reviews only `.go` files and `go.mod`, and two skill descriptions are shorter. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `php-coding` repinned to **v0.2.0**: `php-reviewer` follows the agent description form and reviews only `.php` files and `composer.json`. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `sources.json` pulls the three READMEs at the new tags.

### Fixed
- CI: the `prose` job accepts `maintainer's`, which failed Vale's spelling check in the 1.17.0 notes and left `validate` red since.

## [1.19.0] - 2026-10-13

### Changed
- Manifest: `sdd` repinned to **v0.14.0**: the close-out is its own skill, `/sdd-close`, which ships the requirement in the pull request, asks once whether to carry leftovers into that pull request, and after the merge runs `sdd-pr clean`; `/sdd-deliver` ends at the maintainer's review. `docs/upgrading.md` describes the move from 0.13.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.18.0] - 2026-10-13

### Changed
- Manifest: `sdd` repinned to **v0.13.0**: a review pass starts with one call (`sdd-pr start`), which writes each reviewer's hunks and one shared brief and prints the dispatch plan; passes by different hosts run side by side; a panel host gets `/sdd-review --pr N` instead of a block to paste; each pass is one comment on the pull request; delivery reconciles documents on both profiles, the close-out writes the changelog line and the acceptance ticks, and fix rounds go to a new worker instead of a resumed one. `docs/upgrading.md` describes the move from 0.12.x, which adds `review_panel.external` by hand for a reviewer that never loads the plugin. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.17.1] - 2026-10-11

### Changed
- Manifest: `sdd` repinned to **v0.12.1**: `sdd-check generate` keeps a wrapped `Resolves:` or `Amends:` bullet whole in the ADR index, where it kept the first line only. Only the vendored gate changed; `docs/upgrading.md` describes the move from 0.12.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.17.0] - 2026-10-11

### Changed
- Manifest: `sdd` repinned to **v0.12.0**: findings are graded by harm wherever they are (a defect in code or a document the branch did not change keeps its severity as `outside` and blocks nothing, and a document's form is a suggestion), a review pass reuses the gate's log and runs one at a time, the pass over the fixes waits for the maintainer's review, `/sdd-triage --backlog` consolidates the backlog into themes, and `/sdd-deliver` opens a pull request ready for review, a draft only on request. `docs/upgrading.md` describes the move from 0.11.x, which adds a permission rule for `sdd-pr`. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.16.2] - 2026-10-07

### Changed
- Manifest: `sdd` repinned to **v0.11.1**: a fix release; the ADR index fills its *Resolves / amends* column from a Traceability label in Markdown emphasis (`- **Amends:** REQ-X`), which it had left as `—`. `docs/upgrading.md` describes the move from 0.11.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.16.1] - 2026-10-06

### Changed
- Manifest: `go-coding` repinned to **v0.6.2**: a fix release; the post-edit skill nudge now reaches the model under Claude Code (it had been shown only to the user), the hook commands quote the plugin path, `go-testing` gains the can-fail rule its description already promised, and the skills and the reviewer agent drop guidance they stated more than once. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.16.0] - 2026-10-05

### Changed
- Manifest: `sdd` repinned to **v0.11.0**: a review's suggestions stay on the pull request in a comment of their own per pass, only leads are filed, and after merge `/sdd-triage --backlog` carries them to `docs/backlog.md` instead of the close-out. `docs/upgrading.md` describes the move from 0.10.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.15.0] - 2026-10-02

### Added
- Docs: public documentation site (MkDocs Material, `docs-theme`), with `Makefile` targets `docs-serve` and `docs-check`, and `docker-compose.yml` for the local preview.
- CI: `docs-ci.yml` gates pull requests with `make docs-check`; `docs-site.yml` publishes `main` to GitHub Pages.

### Changed
- Manifest: `sdd` repinned to **v0.10.0**: the pull request's body describes the branch only, suggestions left at merge go to a committed `docs/backlog.md`, and a delivery runs its tasks in sequence with a parallel wave sharing one branch. `docs/upgrading.md` describes the move from 0.9.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.14.0] - 2026-10-01

### Changed
- Manifest: `sdd` repinned to **v0.9.0**: the findings file moves into the clone's git directory and `sdd-pr` makes every write to it, a review reads the whole branch so a second agent or model gives a second opinion, and every pass leaves a short summary on the pull request; a committed plan carries `kind: plan` and nothing reads or cites it; delivery keeps its state in a notes file and names its worker branches. `docs/upgrading.md` describes the move from 0.8.1. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.13.0] - 2026-10-01

### Added
- Plugins: `php-coding`: idiomatic PHP coding standards (`Cadasto/php-coding-plugin`), pinned to `v0.1.0`.

### Changed
- Manifest: `docs-editing` repinned to **v0.4.1**: a docs-only release; the README follows the `go-coding` layout without the `Status` column, and the README and `docs/` pages correct statements that had drifted from the plugin's tree. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `go-coding` repinned to **v0.6.1**: a docs-only release; the README drops the `Status` column and groups its components by kind, `docs/testing.md` lists what the validator checks, including its three Go-specific invariants, and the `docs/` pages correct statements that had drifted from the plugin's tree. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: marketplace `description` names the PHP coding standards plugin.

## [1.12.0] - 2026-09-30

### Changed
- Manifest: `sdd` repinned to **v0.8.0**: review findings now live in a git-ignored file per branch, with three severity levels and at most two review passes, one before the maintainer reviews and one after, and a new `sdd-pr` tool mirrors the critical and important ones to pull-request threads on GitHub or Azure DevOps; a second profile, `informative`, keeps `docs/` as a knowledge base bound by one constitution document; `/sdd-archive` becomes `/sdd-deliver --close-out`, and the plan template and `paths.plans` are removed. `docs/upgrading.md` describes the move from 0.7.x. The entry's `description` follows the plugin manifest; `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.11.0] - 2026-09-27

### Changed
- Manifest: `sdd` repinned to **v0.7.0**: a plan is now a working file that is never committed, the gate reads nothing under `paths.plans`, and `/sdd-finalize` is retired because nothing is left to sweep; the close-out sets the requirement to `shipped` in its own PR. `docs/upgrading.md` describes the move from 0.6.x. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: `README.md` restructured into intro, fit and requirements paragraphs, a table of contents, and `Installation`, `Releases`, `Development`, `Documentation` sections; badge row added, including the catalog version.
- Docs: each `docs/` page opens with an orienting paragraph under a sentence-case H1; `docs/testing.md` documents the Vale prose job and the CI triggers; `docs/versioning.md` adds a release step for the README version badge.

## [1.10.0] - 2026-09-24

### Changed
- Manifest: `docs-editing` repinned to **v0.4.0**: adds `/humanize`, which removes AI writing patterns from existing prose and never judges authorship, backed by an `ai-tells` catalogue and a seven-rule `ai-tells` Vale style; the house style now keeps em dashes out of assistant-written prose while keeping a human author's. The entry's `description` follows the plugin manifest; `keywords` are unchanged. `version` and `source.ref` moved together.
- Docs: em dashes removed from `README.md`, `AGENTS.md`, `docs/`, this changelog, `.vale.ini`, `.gitignore` and `scripts/validate.py`; entry `description` fields and their README cells stay verbatim from each plugin.

## [1.9.0] - 2026-09-24

### Changed
- Manifest: `sdd` repinned to **v0.6.0**: the rules the plugin stated are now enforced by one vendored, versioned, self-testing gate, `sdd-check`, which checks the traceability chain both ways, lints the checkable prose rules and generates every derived index. `/sdd-scaffold --upgrade` moves a 0.5.x repository across without overwriting hand-written content. v0.5.1 was never listed here; its fixes ship inside v0.6.0. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.
- Manifest: `go-coding` repinned to **v0.6.0**: the skills now draw on Google's normative Style Decisions, not only its advisory Best Practices: eight sourced rules across the layout, error, testing and idiom skills, each tied to the linter that enforces it, and a weekly link check on every cited source. The entry's `description` and `keywords` are unchanged. `version` and `source.ref` moved together.

## [1.8.0] - 2026-09-08

### Changed
- Manifest: `sdd` repinned to **v0.5.0**: the plugin now owns the delivery pipeline as well as the document layer. `/sdd-deliver` drives one requirement from the dispatch preconditions through `sdd-implementer` workers, a per-task gate, and round 0 of a single findings ledger to a draft pull request; `/sdd-triage` works each review round back into that ledger; `/sdd-finalize` sweeps finished plans at a version bump, and a plan is flipped to done in place instead of moved to an archive. Two lanes, full and maintenance, scale the ceremony to whether a normative statement changes. The optional general engineering plugin leaves the surface; a quick start, prompt examples, and a 0.4.x upgrade table are added. The entry's `description` follows the plugin manifest. `version` and `source.ref` moved together.

## [1.7.0] - 2026-09-04

### Changed
- Manifest: `go-coding` repinned to **v0.5.0**: the router now routes. A usage analysis of session transcripts found it loaded often and the skills it routes to almost never, so the release adds a table mapping the change in hand to the skill that owns it, a minimum checklist, trigger-first skill descriptions, a post-edit hook that names one matching skill per session, and a session banner naming the next step. The surface shrinks from nine skills to seven: `go-linting` is merged into `go-lint-setup`, and `/go-explain` is removed, a one-shot lookup the focused skills already answer. Go 1.27 is supported alongside the unchanged Go 1.26.4+ floor. `version` and `source.ref` moved together.

## [1.6.0] - 2026-08-26

### Added
- CI: `.vale.ini` plus a `prose` job pinned to Vale 3.18.0: gates on errors only, with warnings and suggestions left as a backlog. Project terminology lives in `styles/config/vocabularies/Cadasto/`; the downloaded packages under `styles/` are gitignored.

### Changed
- Manifest: `openehr-assistant` repinned to **v0.9.2**: the reworded `description` (archetypes, templates, compositions, AQL, CKM reuse search, and specification lookup), the `claude plugin add` correction, that repo's own Vale setup, and the follow-up docs fixes it shipped. `version` and `source.ref` moved together.
- Manifest: `openehr-assistant-dev` repinned to **v0.3.0**: corrects a `claude plugin add` install command that never existed, which the `release-workflow` skill and `repo-conventions-scout` agent had propagated into the repos that plugin documents, and adds the marketplace repin step to `release-workflow`. `version` and `source.ref` moved together.
- Manifest: `sdd` and `go-coding` repinned to **v0.4.1**: both correct a `PostToolUse` hook timeout that was five hours rather than twenty seconds (Claude Code reads the field in seconds), plus agents that described themselves as read-only while holding `Bash`. `sdd` also stops its always-on router inheriting every tool; `go-coding` gives `go-lint-setup` the `Bash` it needs to run the migration it offers. `version` and `source.ref` moved together for both.
- Manifest: `docs-editing` repinned to **v0.3.0**: the shipped Vale setup now lints clean on first run (a seeded vocabulary, `Google.Quotes` off, and `Vocab` renamed off this organisation's name), plus corrections to three tooling claims its docs made without running the tool. `version` and `source.ref` moved together.
- Docs: the Cursor caveat (this catalog is not a Cursor marketplace) is stated once in `README.md` and once in `docs/install.md`, in the Cursor section each time, rather than twice per file.
- Docs: `docs/authoring.md` points at the remote tag check before a pin is committed; `docs/testing.md` records the `source.repo` shape the validator enforces.
- Docs: slash-command blocks are tagged `text`, shell blocks `bash`; Claude Code links use `docs.claude.com`.

### Fixed
- Docs: `docs/install.md`: the local-development install named `claude plugin add`, which is not a Claude Code command. Replaced with loading the working copy from `~/.claude/skills/<name>/`.
- Docs: `docs/versioning.md`: release step 9 passed a prose placeholder to `gh release create --notes-file`. It now pipes the CHANGELOG section in through `-F -`, with the version held in `VER` so the heading match, the tag, and the title cannot drift; the first form matched a literal `[X.Y.Z]`, which no heading ever equals.
- Docs: `.vale.ini`: the copied header still described the docs-editing reference config and cited sections of a style guide this repo does not carry.

## [1.5.0] - 2026-08-25

### Added
- Plugins: `docs-editing`: documentation, editing and content standards (`Cadasto/docs-editing-plugin`), pinned to `v0.2.0`.
- Docs: `docs/versioning.md`, `AGENTS.md`: tag and release naming rules: annotated `vX.Y.Z` tags, a GitHub release per tag titled exactly the tag name, never move a published tag, plus the repair procedure for a mis-named tag.

### Changed
- Manifest: marketplace `description` names the documentation and content standards plugin.
- Releases: tags `1.2.0`, `1.2.1`, `1.3.0` re-cut as annotated `v1.2.0`, `v1.2.1`, `v1.3.0` at their original commits and the bare refs deleted; GitHub releases backfilled for every historical tag.

## [1.4.0] - 2026-08-25

### Added
- Cursor: generated `.cursor-plugin/marketplace.json` (Claude manifest minus `$schema`).
- Manifest: `version`, `displayName`, `author`, `homepage`, `license`, `category`, and `keywords` on every entry.
- Manifest: `source.ref` pins `openehr-assistant` `v0.9.0`, `openehr-assistant-dev` `v0.2.0`, `go-coding` `v0.4.0`, `sdd` `v0.4.0`.
- Manifest: top-level `$schema` and `owner.url`.
- CI: `scripts/validate.py` checks entry completeness, release-tag pinning, `version`/`ref` agreement, field placement, twin sync, README names and order, and changelog coverage of `metadata.version`.
- CI: `.github/workflows/validate.yml` runs the validator on every push and pull request.
- Docs: `docs/install.md`, `docs/authoring.md`, `docs/testing.md`, `docs/versioning.md`, and this changelog.

### Changed
- Manifest: marketplace `description` moved from `metadata` to the top level. `metadata.version` stays as the catalog release counter.
- Manifest: repository references normalised to the `Cadasto/…` casing.
- Manifest: `openehr-assistant-dev` description restored to the `plugin.json` text.
- Manifest: `$schema` points at `https://json.schemastore.org/claude-code-marketplace.json`.
- Docs: Cursor install is per plugin repo. This catalog is the Claude Code marketplace.

### Fixed
- Validation: `source.source` other than `github` is an error; pin checks always run.

## [1.3.0] - 2026-06-18

### Added
- Plugins: `sdd`: Spec-Driven Development workflow (`Cadasto/sdd-plugin`).

## [1.2.1] - 2026-06-14

### Changed
- Plugins: renamed `go-coding-plugin` to `go-coding`, matching the plugin's own manifest name. Recorded as a patch at the time; under the current rules a rename is a major bump (see [docs/versioning.md](docs/versioning.md#history-note)).

## [1.2.0] - 2026-06-13

### Added
- Plugins: `go-coding-plugin`: idiomatic Go coding standards (`Cadasto/go-coding-plugin`).

## [1.1.0] - 2026-06-07

### Added
- Plugins: `openehr-assistant-dev`: maintainer plugin for the openEHR Assistant MCP server and plugin (`Cadasto/openehr-assistant-dev-plugin`).

## [1.0.0] - 2026-03-16

### Added
- Initial catalog: marketplace manifest, `openehr-assistant`, README, and contributor guidance in `AGENTS.md`.

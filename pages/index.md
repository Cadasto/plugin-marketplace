---
title: Cadasto plugins for Claude Code and Cursor
description: >-
  Seven plugins for Claude Code and Cursor, each pinned to a release tag:
  openEHR modelling, spec-driven development, Go, PHP and PostgreSQL
  standards, and documentation. Add the marketplace once, then install by name.
hide:
  - navigation
  - toc
template: home.html
---

<div class="home-hero" markdown="1">

![](assets/logo.svg){ .home-hero__mark }

# Cadasto Plugin Marketplace

<p class="home-tagline">
Plugins that teach Claude Code and Cursor a specific job:<br>
openEHR modelling, spec-driven development,<br>
Go, PHP, and PostgreSQL standards, and documentation.
</p>

<div class="home-cta" markdown="1">

[Add the marketplace](quick-start.md){ .md-button .md-button--primary }
[Choose a plugin](choose.md){ .md-button }
[View on GitHub](https://github.com/Cadasto/plugin-marketplace){ .md-button }

</div>

<p class="home-reassure" markdown="1">
MIT-licensed. Every entry names a release tag, so an install is never a branch tip. Cursor installs each plugin from its own repository.
</p>

</div>

<h2 class="section-title">The plugins</h2>

<div class="features-grid" markdown="1">

<div class="feature-card" markdown="1">

:material-heart-pulse:

### openEHR Assistant
Before it answers an openEHR question, the assistant loads the implementation guide for it from a hosted MCP server; the default install needs no server setup. It searches CKM for an archetype to reuse before it writes a new one, and it writes templates, compositions in FLAT, STRUCTURED, or CANONICAL form, and AQL.

[Plugin page](plugins/openehr-assistant.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-hammer-wrench:

### openEHR Assistant Dev
A maintainer plugin for the openEHR Assistant's MCP server and plugin repositories. It scaffolds guides, prompts, and MCP tools with their PHPUnit tests, detects which of the two repositories you are in, and keeps their versions compatible at release. For modelling itself, install openEHR Assistant.

[Plugin page](plugins/openehr-assistant-dev.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-language-go:

### Go coding standards
Formatting and vetting stay with `gofmt`, `go vet`, and `golangci-lint`. The skills cover the calls those tools cannot make, such as error wrapping, goroutine lifetimes, tests, and package layout, and cite the source of each rule. A hook formats each Go file the assistant edits, and a report-only agent reviews what the linters miss.

[Plugin page](plugins/go-coding.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-code-tags:

### PHP coding standards
Holds the PHP 8.4 rules that a clean php-cs-fixer and PHPStan level 8 run can still miss: types, exceptions, PHPUnit, security, and libraries such as Guzzle, Monolog, and Slim. At session start it names the library references that match your `composer.json`, and a report-only agent reviews the diff.

[Plugin page](plugins/php-coding.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-database:

### PostgreSQL coding standards
Proposes no index or rewrite without a query plan, and checks a migration with squawk for a lock on a live table. Covers queries, jsonb, schema, and indexing on PostgreSQL 18, in `.sql` files and in Go (pgx) or PHP (PDO) code. A plan analyst reads a long `EXPLAIN` and points at the node where the row estimate goes wrong.

[Plugin page](plugins/pgsql-coding.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-file-document-check-outline:

### Spec-driven development
Keeps a versioned specification as the contract your code is measured against, in any language. Requirements, RFC-2119 specifications, and ADRs carry stable identifiers, and `sdd-check` traces each one to code and tests and fails the build on drift. The skills write those documents and take a change from requirement to a reviewed pull request.

[Plugin page](plugins/sdd.md){ .md-button }

</div>

<div class="feature-card" markdown="1">

:material-text-box-edit-outline:

### Docs editing
For docs an assistant writes or edits. It refuses to invent a statistic, testimonial, or superlative, and its editing skills replace one they find with the mechanism behind the claim. Skills cover technical writing, copy editing, AI-tell removal, marketing copy, and SEO; once Vale is set up, a hook reports its alerts after each Markdown edit.

[Plugin page](plugins/docs-editing.md){ .md-button }

</div>

</div>

<h2 class="section-title">Why a catalog</h2>

<div class="features-grid" markdown="1">

<div class="feature-card" markdown="1">

:material-shield-check:

### Pinned, not tracking
Each entry names a version and the matching `vX.Y.Z` tag. A plugin that tags a release reaches nobody until this catalog moves, and a check fails the build when an entry's version and tag disagree.

</div>

<div class="feature-card" markdown="1">

:material-package-variant:

### One id per plugin
Add the marketplace once. After that, every install is `<plugin>@cadasto`, and an update is `/plugin marketplace update cadasto` followed by `/plugin update <plugin>`. You get the version this catalog names, not a branch tip.

</div>

<div class="feature-card" markdown="1">

:material-cube-outline:

### Claude Code and Cursor
Each plugin ships a manifest for both hosts from one set of skills and agents. Claude Code installs from this catalog. On Cursor, you install from the plugin's own repository.

</div>

<div class="feature-card" markdown="1">

:material-book-open-variant:

### Open and separate
Every plugin lives in its own repository under the MIT licence. This repository holds only the catalog and this site, and the site fetches each plugin's README at its pinned tag.

</div>

<div class="feature-card" markdown="1">

:material-toolbox:

### Needs stated up front
Most plugins are Markdown and JSON with no build step. The ones that use more, such as a hosted MCP server, a Go toolchain, or Python for the drift gate, say so on [Choose a plugin](choose.md#what-each-plugin-needs).

</div>

<div class="feature-card" markdown="1">

:material-file-check:

### Checked on every change
CI validates the manifest and its Cursor copy, and runs a prose check over the docs, on every pull request and every push to `main`. Claude Code users track `main`, so a broken manifest would be live at once.

</div>

</div>

<h2 class="section-title">Where you install them</h2>

<div class="two-products" markdown="1">

<div class="product-card" markdown="1">

:material-console:

### Claude Code
Add this marketplace once. Install any listed plugin as `<plugin>@cadasto`.

[Quick start](quick-start.md){ .md-button }

</div>

<div class="product-card" markdown="1">

:material-monitor:

### Cursor
Install each plugin from its own repository. Importing this catalog finds nothing to install.

[Cursor install](install.md#cursor){ .md-button }

</div>

</div>

<div class="quick-start" markdown="1">

## Quick start

```text
/plugin marketplace add Cadasto/plugin-marketplace
/plugin install <plugin>@cadasto
```

Restart the session to load the plugin. Not sure which one? [Choose by job](choose.md), or read how [updates and Cursor](install.md) work.

</div>

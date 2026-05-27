# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repo is

The source for the n8n product documentation site published at `https://docs.n8n.io` (canonical config in `CNAME` and `mkdocs.yml`). It is **a static documentation site**, not application code:

- **Generator:** MkDocs with the Material for MkDocs theme. The full theme lives as a git submodule at `_submodules/insiders` and is the n8n-private Insiders fork; external contributors fall back to the free `mkdocs-material` package.
- **Language:** Markdown (Python-Markdown flavor) plus a small amount of Python for build-time macros (`main.py`).
- **Hosting / deploy:** Netlify (`netlify.toml` runs `pip install _submodules/insiders && mkdocs build --strict`). Redirects are served by Cloudflare Pages via `docs/_redirects` (read the comment at the top of that file before adding rules).
- **Out of scope:** This repo is docs only. Bugs in n8n itself belong in `n8n-io/n8n`. Do not add product code, tests, or app features here.

## Tech stack & versions

- Python 3.12 (`runtime.txt`), Python 3.8+ supported locally per `README.md`.
- Pinned packages in `requirements.txt`: `mkdocs-exclude`, `mkdocs-glightbox`, `mkdocs-llmstxt==0.3.1`, `mkdocs-macros-plugin==1.3.7`. The Material theme itself is installed from the submodule (Insiders) or from PyPI (external contributors).
- Vale for prose linting (`.vale.ini`, `styles/`).
- Lychee for link checking (`lychee.toml`, output to `_lychee/`).
- Lexi (`Rebilly/lexi`) for readability reports on PRs.

## Repository layout

```
docs/                  Source markdown. Each top-level dir maps to a site section.
  _extra/              CSS + JS assets referenced from mkdocs.yml.
  _images/             Site-wide images.
  _includes/           Includes (e.g. integrations partials).
  _macros/             HTML templates for the macros plugin.
  _redirects/          Cloudflare Pages redirect rules (NOT mkdocs).
  _video/, _workflows/ Embedded media and workflow JSON for the workflowDemo macro.
  integrations/
    builtin/{app-nodes,trigger-nodes,cluster-nodes,core-nodes,credentials}/
                       One file per node. Filename MUST match the codex node id,
                       e.g. n8n-nodes-base.activeCampaign.md.
    creating-nodes/    Guidance for node authors.
    community-nodes/   Community-distributed node docs.
  hosting/             Self-hosting (architecture, configuration, scaling, etc.).
  release-notes.md     Latest release notes (current line of n8n).
  release-notes/       Archived release notes (0-x.md, 1-x.md).
  ...                  Other top-level sections mirror nav.yml.
_snippets/             Reusable markdown fragments included via the snippets
                       extension (`--8<-- "_snippets/path/to/file.md"`).
_overrides/            Material theme template overrides (404, main, partials).
_yaml/                 Data files loaded by the macros plugin (data-functions.yml).
_glossary/             Auto-appended to every page by pymdownx.snippets.
_doctools/             One-off Python utilities (not run during build).
_lychee/               Lychee link-checker output (committed config + ignored output).
_submodules/insiders/  Material Insiders theme (private, n8n org only).
document-templates/    Starter templates for new content (copy, don't edit).
styles/                Vale style packs (n8n-styles, from-microsoft, etc.).
archive/, docs-site-feature-tests/   Historical or build-test content.
main.py                Defines macros (templatesWidget, workflowDemo) for mkdocs-macros.
mkdocs.yml             Theme, plugins, markdown extensions. INHERITs nav.yml.
nav.yml                Full site navigation tree (~1300 lines). Edit when adding pages.
```

When you create a new page, you almost always have to add it to `nav.yml` — `mkdocs serve --strict` will warn on omitted files.

## Development workflow

### Local preview

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# n8n org members:
pip install _submodules/insiders
# External contributors instead:
pip install mkdocs-material
mkdocs serve --strict
```

Useful flags / env vars:

- `mkdocs serve --strict --dirty` — faster incremental rebuilds after the first build.
- `NO_TEMPLATE=true mkdocs serve --strict` — skip live calls to `api.n8n.io` from the `templatesWidget` and `workflowDemo` macros (much faster, renders placeholders).
- Temporarily uncomment `- integrations/builtin/*` under the `exclude` plugin in `mkdocs.yml` to skip the largest section. Revert before committing.

If you don't have the Insiders submodule, some features in `mkdocs.yml` will error. Comment them out locally to preview, then revert — never commit Insiders-feature removals.

### Build (what CI / Netlify runs)

```bash
mkdocs build --strict
```

Strict mode treats warnings as errors. Navigation warnings (`omitted_files`, `not_found`) and link warnings (`not_found`, `anchors`, `unrecognized_links`, `absolute_links`) are all configured to `warn` in `mkdocs.yml`, so strict builds will fail on bad links or missing nav entries.

### Linting

There are no local make targets — CI runs three independent jobs on every PR:

| Workflow | Tool | What it checks |
|---|---|---|
| `.github/workflows/lint.yml` | Vale (`errata-ai/vale-action`) | Prose style across `docs/` and `_snippets/` using the configs in `styles/`. |
| `.github/workflows/lexi.yml` | Rebilly/lexi | Readability delta on changed `**/*.md`. |
| `.github/workflows/lychee-pr-check.yml` | Lychee | External links on changed `docs/**/*.md` only. Result posted as a PR comment. |
| `.github/workflows/lychee.yml` | Lychee | Scheduled full-site link check. |

To run Vale locally, install Vale and `vale docs/ _snippets/` from the repo root.

## Documentation conventions

### Frontmatter

Every page has YAML frontmatter. Minimum:

```yaml
---
title: <Page title>
description: <Meta description, 1 sentence, used by search engines and previews>
contentType: <see below>
---
```

Observed `contentType` values include `reference`, `[integration, reference]`, `overview`, `tutorial`. Match an adjacent page if unsure. Optional fields seen in the wild: `tags:` (list), `hide: [tags]`, `priority: medium`.

### File and content patterns

- **Indentation is tabs**, four-space wide (`.editorconfig`). YAML files use two-space indent. Do not let an editor convert tabs to spaces — n8n explicitly relies on tabs in code samples for node authors.
- **Snippets:** Reuse via `--8<-- "_snippets/<path>.md"`. The glossary at `_glossary/main.md` is auto-appended to every page (see `pymdownx.snippets.auto_append` in `mkdocs.yml`), so terms wrapped with `*[abbr]: definition` syntax tooltip automatically.
- **Admonitions:** Use `pymdownx.blocks.admonition` syntax — the new block form, not the legacy `!!!` form. Allowed types: `note`, `info`, `tip`, `question`, `warning`, `danger`, `details`.
  ```
  /// note | Optional title
  Body text.
  ///
  ```
- **Macros:** Templated via Jinja2 with non-default delimiters to avoid clashing with code samples — `[[ macro() ]]` for expressions and `[[% block %]]` for blocks (see `mkdocs.yml`). The two macros defined in `main.py` are:
  - `templatesWidget(title, slug, toLoad=3)` — pulls trending workflows from `api.n8n.io`. Typically `[[ templatesWidget(page.title, page) ]]`.
  - `workflowDemo("file:/path.json")` or `workflowDemo("https://…")` — embeds an interactive `<n8n-demo>` widget. Local JSON lives under `docs/_workflows/`.
- **Code blocks:** Highlight + line numbers are on globally. Use fenced code with a language. `mermaid` is wired up as a custom fence.
- **Tabs:** Use `pymdownx.tabbed` (`=== "Tab name"`).
- **Links:** Prefer repo-relative paths starting with `/` to docs files (e.g. `/integrations/builtin/credentials/activecampaign.md`). `absolute_links: relative_to_docs` will resolve them. Use the `.md` extension — MkDocs rewrites it.

### Naming

- Node docs: filename matches the codex `node` field exactly, e.g. `n8n-nodes-base.activeCampaign.md`. The folder form (`n8n-nodes-base.airtable/index.md`) is used when a node has subpages.
- Credential docs live at `docs/integrations/builtin/credentials/<service>.md`.
- Match brand capitalization exactly in titles (e.g. `GitHub`, not `Github`).

### Style

n8n follows the [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/). The full n8n style guide is in the GitHub wiki: <https://github.com/n8n-io/n8n-docs/wiki/Styles>. Vale enforces a subset; vocabulary lives in `styles/config/vocabularies/default/accept.txt` — add new product/brand names there if Vale flags them.

## Common tasks

### Add a new app/trigger/cluster node doc

1. Copy the matching template from `document-templates/` (`app-nodes.md`, `trigger-nodes.md`, `cluster-nodes.md`, `credentials.md`, `common-issues.md`).
2. Create the file under `docs/integrations/builtin/<type>/n8n-nodes-base.<nodeId>.md` (filename = codex node id).
3. If the node has predefined credentials, also add a credentials page and link both ways.
4. Add the page to `nav.yml` under the relevant section. Convention: `NodeName: <relative path>`.
5. Run `mkdocs serve --strict` to catch nav / link warnings.

### Add a release note

1. Copy `document-templates/release-notes.md`.
2. Paste at the **top** of `docs/release-notes.md` (current line) — older lines are archived under `docs/release-notes/`.
3. Fill in `## n8n@<version>`, the GitHub `compare` link, and `**Release date:** yyyy-MM-dd`.
4. The release notes file has `<!-- vale off -->` near the top; don't move that line.

### Add a redirect

Edit `docs/_redirects`. Format: `<from> <to> <status>`. Static rules go before dynamic ones. These are served by Cloudflare Pages, not MkDocs — they apply at the edge after build.

### Add a Vale-allowed term

Append to `styles/config/vocabularies/default/accept.txt` (one regex/term per line). Re-run Vale to confirm.

## PR conventions

- **Branching:** This sandbox session is pinned to `claude/claude-md-docs-Nw87W`. Develop on that branch and push it; do not push to `main`.
- **Commits:** Recent history (`git log`) shows short, sentence-case subjects, sometimes prefixed with an emoji (e.g. `:rocket: Release note 2.2.4 (#4072)`). Match the surrounding style.
- **PRs:** Don't open one unless the user explicitly asks. The repo enforces strict contribution quality — labels like `ai-slop`, `low-effort-unusable`, `spam` lead to closure (see `CONTRIBUTING.md` and `.github/workflows/auto-handle-on-label.yml`). Write a meaningful PR title and description.
- **Course content:** Not accepted — n8n is replacing it.

## Pitfalls to avoid

- Don't replace tabs with spaces in markdown or code samples (breaks node-author code blocks).
- Don't commit changes to `mkdocs.yml` that disable Insiders features you turned off only to preview locally.
- Don't add a page without also wiring it into `nav.yml`.
- Don't hard-code absolute `https://docs.n8n.io/…` URLs for internal links — use repo-relative `.md` paths so the link checker and edit-on-GitHub buttons work.
- Don't touch `_submodules/insiders` content. It's a separate private repo.
- The `info` mkdocs plugin is commented out in `mkdocs.yml` on purpose — enabling it breaks Netlify builds.
- The `low-effort-unusable` / `ai-slop` labels exist because of low-quality automated contributions. Treat that as a standing reminder: changes need to be specific, accurate, and tested with a local build.

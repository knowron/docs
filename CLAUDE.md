# CLAUDE.md — KNOWRON Docs Briefing File

This file is your starting point whenever you work on this repository. Read it fully before making any changes.

---

## What is KNOWRON?

KNOWRON is an AI-powered knowledge management platform for blue-collar and service workers. The core value proposition is simple: instead of searching across manuals, SharePoint folders, email threads, and colleagues, a technician or service engineer asks KNOWRON a question and gets an answer in seconds.

KNOWRON is built for **industrial and manufacturing environments** — think service technicians maintaining machines on factory floors, not office workers. Keep this context in mind when writing documentation.

---

## The Two Products

KNOWRON has two distinct products that must be treated separately throughout the docs:

### Control Suite (Web)
- **URL:** [suite.knowron.com](https://suite.knowron.com)
- **Users:** Admins, editors, managers — the people who *set up and manage* the knowledge base
- **Purpose:** Upload documents, create articles/tutorials, manage users, view analytics (Insights), manage machine inventory, respond to user feedback
- **File suffix convention:** `_cs` (e.g., `logbook_cs.en.md`)

### Native Assistant (Mobile)
- **Users:** Blue-collar workers, field technicians, service engineers — the people who *consume* the knowledge base on the job
- **Purpose:** Search, ask questions, view documents, log entries in the logbook, access troubleshooting guides, view machine details
- **File suffix convention:** `_na` (e.g., `logbook_na.en.md`)

Some features (like Search, Logbook concept, AI Answers) span both products — there will be a shared overview page and then platform-specific detail pages.

---

## Repository Structure

```
knowron-docs/
├── CLAUDE.md                  ← you are here
├── README.md                  ← human-facing setup notes
├── TODO.md                    ← your task list; update it as you work
├── CHANGELOG.md               ← log every change you make here
├── .github/workflows/ci.yml   ← builds and deploys the site on every push to main
├── _context/                  ← reference material; gitignored, never committed or published
│   ├── products.md            ← detailed product descriptions
│   ├── packages.md            ← pricing tiers and feature availability
│   ├── audiences.md           ← who reads the docs and what they need
│   ├── style-guide.md         ← tone, terminology, formatting rules, German glossary
│   ├── feature-inventory.md   ← master list of all features and their doc status
│   ├── _drafts/               ← product-team drafts for new feature pages
│   └── _archive/              ← retired pages (e.g. Extended Answers), kept for reference
├── docs/                      ← the actual MkDocs source files (published to site)
│   ├── index.en.md / index.de.md
│   ├── Features/              ← incl. Features/Articles/
│   ├── Getting Started/
│   ├── Admin Documentation/   ← incl. Security and Access/, client_spaces
│   └── stylesheets/extra.css
├── mkdocs.yml                 ← site configuration and nav structure
└── requirements.txt
```

**The GitHub repo (`knowron/mkdocs-test`) is public.** `_context/` is gitignored on purpose because it contains pricing and internal drafts — never commit anything from it, and never copy pricing or internal notes into `docs/` or into tracked files like this one. Everything inside `docs/` is published to [docs.knowron.com](https://docs.knowron.com).

---

## How MkDocs Works Here

This site uses **MkDocs with the Material theme** and the **i18n plugin**. Key things to know:

### File naming
- Every page has an English version (`feature.en.md`) and a German version (`feature.de.md`). English and German are the only languages; the old es/it/pl/zh variants were deleted.
- The nav in `mkdocs.yml` always references the file *without* the language suffix (e.g., `Features/search.md`) — the i18n plugin handles routing automatically

### Writing links
- Always link to the source file with a relative path that includes `.md` and no language suffix, e.g. `[Documents](../Features/documents.md)`. Bare targets like `(linksharing)` or `(articles)` are left unresolved by MkDocs and break.
- Paths are relative to the *current file's folder*: from `Getting Started/` a feature page is `../Features/x.md`; from `Features/Articles/` it is `../x.md`.
- Anchors are generated from the heading text in that language, so German pages need German slugs: `insights.md#expertenantworten`, not `#expert-answers`. Umlauts are dropped (`Hinzufügen` → `hinzufugen`).
- Spaces in paths are written as `%20` (`../Admin%20Documentation/client_spaces.md`).

### The nav must be manually maintained
The `nav:` section in `mkdocs.yml` does **not** auto-discover files. If you create a new page, you **must** also add it to the nav or it will not appear on the site. Always check `mkdocs.yml` when adding or renaming pages.

### MkDocs Material features used
- `admonition` — the `!!! note`, `!!! tip`, `!!! info` callout boxes
- `pymdownx.details` — collapsible `??? info` dropdowns
- `pymdownx.superfences` + Mermaid — diagrams
- `glightbox` — image lightboxing
- `toc` — auto table of contents with anchor permalinks
- `pymdownx.emoji` — emoji via `:emoji_name:` syntax

### Images
Images are hosted on Imgur (e.g., `https://i.imgur.com/XXXXX.png`). When referencing images, always use the `<p align="center"><img src="..." width="80%"></p>` pattern already used throughout the docs, unless there's a strong reason not to.

### Build, deploy and verify
- Every push to `main` deploys to production: `.github/workflows/ci.yml` runs `mkdocs gh-deploy --force` to the `gh-pages` branch. Work on a branch and open a PR; never push directly to `main`.
- CI runs on `ubuntu-24.04` (pinned: `ubuntu-latest` is 26.04, which has no Python 3.9) and does **not** read `requirements.txt`; it installs its own pinned versions on Python 3.9: `mkdocs-material==8.5.11`, `mkdocs-static-i18n==0.53`, `mkdocs-glightbox==0.3.1`, `mkdocs-material-extensions==1.1.1`. Keep `requirements.txt` and `ci.yml` in sync if you change either.
- Don't bump mkdocs-material to 9.x (e.g. the Dependabot PR) without also migrating the emoji config to `material.extensions.emoji` and upgrading mkdocs-static-i18n to 1.x — the current config breaks on 9.x. The Material `social` plugin was removed because it broke deploys on 8.5.11.
- Before committing, build locally with the CI versions (`mkdocs build`) and read the warnings. The build is not `--strict`, so broken links are only warnings and would otherwise ship silently. The only expected warning is `could not find 'de' alternate ... charts.de.md` (see below).

---

## Key Terminology

Always use these exact terms consistently:

| Term | Meaning |
|---|---|
| **Product line** | A machine, plant, or process that an organization tracks in KNOWRON. The top-level unit of organization. |
| **Control Suite** | The web application (never "web app", "dashboard", or "admin panel" as a standalone name) |
| **Native Assistant** | The mobile application (never "mobile app" or "app") |
| **Editor** | A user who can create and manage content (articles, tutorials, expert answers) |
| **Admin** | A user with full system access including user management |
| **Expert Answer** | A direct answer written by an editor in response to a user's feedback/unanswered question |
| **Article** | A short-form knowledge piece created in the Control Suite editor |
| **Tutorial** | A step-by-step guide with images/video, created in the Control Suite |
| **Document** | An uploaded file (PDF, Word, etc.) ingested into the knowledge base |
| **Logbook** | The per-machine digital record of maintenance entries, shift notes, etc. |
| **Insights** | The analytics dashboard in the Control Suite |

---

## Workflow: How to Work on This Repo

1. **Start here:** Read `CLAUDE.md` (done), then check `TODO.md` for outstanding tasks.
2. **Pick a task** from `TODO.md` and mark it `[~] In Progress`.
3. **Check `_context/`** for the relevant reference material before writing. In particular:
   - Check `feature-inventory.md` to understand the current state of the feature's docs
   - Check `style-guide.md` for tone and formatting rules
   - Check `audiences.md` if you're writing for a specific audience (sales, CS, end users)
   - **For new feature pages:** check `_context/_drafts/` for a file matching the feature name (the TODO item will have a `Draft:` field if one exists). If a draft is present, use it as your primary source of content — it contains notes from the product team that must be reflected in the page.
   - **Image placeholders:** draft files may contain comments like `<!-- IMAGE: description of what should go here -->`. Carry these through verbatim into the output `.md` file at the exact position they appear. Do not replace them with real image tags unless you have been given an actual Imgur URL. They will be swapped out for real images by the human later.
4. **Edit both language versions** when changing content. If you only update `.en.md`, flag the `.de.md` as needing translation in `TODO.md`. When writing German, follow the German glossary in `_context/style-guide.md`.
5. **Update `mkdocs.yml`** if you add or rename any page.
6. **Log your changes** in `CHANGELOG.md` with the date and a brief description.
7. **Mark the task done** in `TODO.md`.

---

## Things to Watch Out For

- Some pages are intentionally not in the nav and are reached only through links: `Admin Documentation/documents_upload_guidelines`, `what-is-knowron`, `supported-languages`, `Features/machine_details`. Don't add them to the nav unless asked.
- `charts.de.md` exists with no English counterpart (TODO-03); it's the source of the one expected build warning
- Some feature pages are thin (e.g., `partsinventory`, `adminpanel`, `pushnotifications`, `supportscreen`)
- Removed pages have no redirects, so their old URLs 404 (e.g. `/Features/extended_answers/`, `product_access_groups`, the `updates/` section). Don't link to them.
- "Subtenancy"/"Subtenant" is now **Client Spaces** everywhere
- Some `TODO.md` items name a `Draft:` file that doesn't exist in `_context/_drafts/` — if so, ask for the content rather than inventing it
- The nav mixes Control Suite and Native Assistant features in a way that could confuse readers (TODO-04)

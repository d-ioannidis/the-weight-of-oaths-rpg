# The Weight of Oaths — website starter

A creator-maintained, public player and Game Master reference site built with **MkDocs Material** and deployed to **GitHub Pages**.

## What's included

- A parchment-and-burgundy visual theme with a responsive navigation structure.
- Rules reference pages based on the supplied *Consolidated Playtest Handbook / Draft 0.7*.
- Quick-reference, character-sheet, session-record, GM and project pages.
- The v0.7 handbook PDF in `docs/downloads/`.
- A GitHub Actions workflow that builds the site and publishes it to GitHub Pages whenever you push to `main`.
- No public editing interface and no contributor/edit links in the published site.

## Before publishing

1. Create a **public** GitHub repository named `the-weight-of-oaths`.
2. Upload the contents of this folder to the repository root (including the hidden `.github` folder).
3. Edit `mkdocs.yml` and replace `YOUR-USERNAME` in `site_url`, `repo_url`, and `repo_name` with your GitHub username.
4. Commit the changes to the `main` branch.
5. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
6. Open the **Actions** tab and check that **Build and deploy site** completes successfully.
7. The Pages URL will be shown under **Settings → Pages** and in the completed deployment workflow.

GitHub Pages is available for public repositories on GitHub Free. The published site is public. Repository write access remains under your control; do not add collaborators unless you intend to give them write permissions.

## Preview locally (optional)

Python 3.11 or newer is required.

```bash
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

Open the local address printed by MkDocs (normally `http://127.0.0.1:8000`). To test the production build exactly as CI does:

```bash
mkdocs build --strict
```

The generated static website is written to `site/` (which is intentionally not committed).

## Editing the reference

Edit the Markdown files under `docs/`. Keep rules text aligned with the latest approved handbook. Update `project/version-history.md` and `resources/version-notes.md` when you release a new rules version. A push to `main` starts a new deployment automatically.

## Important project and licensing notes

- This is an **unofficial fan-made** project set in the world of *A Song of Ice and Fire*. It is not affiliated with or endorsed by George R. R. Martin, HBO, or any rights holder.
- The handbook identifies version 0.7 as a playtest draft, not a fully balanced final system. The site preserves that status.
- No `LICENSE` file is included. Decide how you want to license your original text and game materials before inviting reuse. A public GitHub repository is visible and can be forked; keeping repository write access restricted does not prevent people from reading or copying publicly visible material. A licence cannot grant rights to third-party setting material you do not own.
- Check whether any third-party setting descriptions, art, logos, screenshots, maps or quotations are appropriate to publish before adding them. This starter uses original CSS and a simple original emblem, not franchise artwork.

## MkDocs Material lifecycle note

This starter pins **Material for MkDocs 9.8.2** (the current release identified when this package was prepared). Its maintainers have announced end of life on **May 5, 2027**. The project is still usable for this launch, but plan a migration to its successor, **Zensical**, before upstream maintenance ends. See the [Material for MkDocs lifecycle notice](https://squidfunk.github.io/mkdocs-material/) and [Zensical](https://zensical.org/docs/).

## File layout

```text
.
├── .github/workflows/deploy.yml
├── docs/
│   ├── assets/
│   ├── downloads/
│   ├── game-master/
│   ├── getting-started/
│   ├── project/
│   ├── resources/
│   └── rules/
├── mkdocs.yml
└── requirements.txt
```

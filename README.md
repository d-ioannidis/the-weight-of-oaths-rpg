# The Weight of Oaths — website

A creator-maintained, public player and Game Master reference site built with **MkDocs Material** and deployed to **GitHub Pages**.

## What's included

- A parchment-and-burgundy visual theme with responsive navigation.
- Rules reference pages based on the supplied *Consolidated Playtest Handbook / Draft 0.7*.
- A spoiler-light ASOIAF world primer, regional guide, people-and-custom guide and glossary.
- A Riverlands campaign frame and creator-maintained location and house references.
- A dedicated Playtesting Workshop: character build comparison, combat encounter records, healing and injury tracking, social-conflict scenarios and a changelog.
- Quick-reference, character-sheet, session-record, GM and project pages.
- The v0.7 handbook PDF in `docs/downloads/`.
- A GitHub Actions workflow at `.github/workflows/deploy.yml` that builds and publishes the site on pushes to `main`.
- No public editing interface on the published site.

## Repository and publishing

This project is in the public repository:

- Repository: [d-ioannidis/the-weight-of-oaths-rpg](https://github.com/d-ioannidis/the-weight-of-oaths-rpg)
- Default branch: `main`
- Expected Pages URL: https://d-ioannidis.github.io/the-weight-of-oaths-rpg/

The `mkdocs.yml` file is configured for this repository and username.

To publish:

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and check the **Deploy documentation to GitHub Pages** workflow.
4. Once the workflow completes successfully, open the Pages URL above. GitHub may also show the live URL under **Settings → Pages**.

GitHub Pages is available for public repositories on GitHub Free. The published site is public. Repository write access remains under the owner's control; do not add collaborators unless you intend to give them write permissions.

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

Edit the Markdown files under `docs/`. Keep rules text aligned with the latest approved handbook. Update `project/version-history.md` and `resources/version-notes.md` when you release a new rules version. Documentation-only additions belong in `playtesting/changelog.md`. A push to `main` starts a new deployment automatically.

## Important project and licensing notes

- This is an **unofficial fan-made** project set in the world of *A Song of Ice and Fire*. It is not affiliated with or endorsed by George R. R. Martin, HBO, or any rights holder.
- The handbook identifies version 0.7 as a playtest draft, not a fully balanced final system. The site preserves that status.
- No `LICENSE` file is included. Decide how you want to license your original text and game materials before inviting reuse. A public GitHub repository is visible and can be forked; keeping repository write access restricted does not prevent people from reading or copying publicly visible material. A licence cannot grant rights to third-party setting material you do not own.
- Check whether any third-party setting descriptions, art, logos, screenshots, maps or quotations are appropriate to publish before adding them. The site uses original text and a simple original emblem, not franchise artwork.
- ASOIAF setting material is presented as short, original orientation with external references. Fan-maintained lore wikis may contain spoilers; the primer warns players to agree their spoiler boundary before browsing.

## MkDocs Material lifecycle note

This starter pins **Material for MkDocs 9.8.2**. Its maintainers have announced end of life on **May 5, 2027**. The project is still usable for this launch, but plan a migration to its successor, **Zensical**, before upstream maintenance ends. See the [Material for MkDocs lifecycle notice](https://squidfunk.github.io/mkdocs-material/) and [Zensical](https://zensical.org/docs/).

## File layout

```text
.
├── .github/workflows/deploy.yml
├── docs/
│   ├── assets/
│   ├── downloads/
│   ├── game-master/
│   ├── getting-started/
│   ├── playtesting/
│   ├── project/
│   ├── resources/
│   ├── rules/
│   └── setting/
├── mkdocs.yml
└── requirements.txt
```

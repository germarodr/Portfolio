# Getting Started

This page helps you launch and customize your documentation portal quickly.

## 1. Install dependencies

```bash
pip install -r requirements.txt
```

If you prefer a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Run locally

```bash
mkdocs serve
```

Open http://127.0.0.1:8000 and watch updates live as you edit files.

## 3. Update personal settings

Edit these values in `mkdocs.yml`:

- `site_url`
- `repo_url`
- `repo_name`
- social links
- copyright owner

## 4. Add your own content

- Create new Markdown files in `docs/`
- Add them to the `nav` section in `mkdocs.yml`

## 5. Publish to GitHub Pages

This repo includes a deploy workflow at `.github/workflows/ci.yml`.
Push to `main` and GitHub Actions will deploy to `gh-pages`.

!!! note "First deployment"

    In your GitHub repository settings, ensure Pages is configured to use
    the `gh-pages` branch if needed.

## Learning resources

- [Getting Started with Material for MkDocs (James Willett)](https://jameswillett.dev/getting-started-with-material-for-mkdocs/)
- [Material for MkDocs Official Documentation](https://squidfunk.github.io/mkdocs-material/)

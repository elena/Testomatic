# Testomatic

![PyPI version](https://img.shields.io/pypi/v/testomatic.svg)

Testomatic is an open-source PCB test jig system.

* GitHub: https://github.com/SuperHouse/testomatic/
* PyPI package: https://pypi.org/project/testomatic/
* Created by: **[Jonathan Oxer and Elena Williams](https://www.superhouse.tv/)** | GitHub https://github.com/SuperHouse | PyPI https://pypi.org/user/jonoxer/
* Free software: MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://SuperHouse.github.io/testomatic/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/testomatic.git
cd testomatic

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `testomatic`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

Testomatic was created in 2026 by Jonathan Oxer and Elena Williams.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.

# Contributing to Pocket Option API

Thanks for your interest in contributing. This project is a community-driven,
**unofficial**, async Python client for the Pocket Option WebSocket API. It is
educational tooling, not a financial product, and we expect every contribution
to respect that framing.

## Ground rules

- This project is **not affiliated with, endorsed by, or sponsored by** Pocket
  Option.
- It is **educational / development tooling**, not financial advice and not a
  guaranteed-profit bot. No contribution may present it as one.
- Do not add data that is scraped from the commercial platform outside the
  existing WebSocket protocol, and do not add features whose purpose is to
  circumvent the platform's terms of service.
- Never commit credentials, session IDs, or `.env` files.

## Before you start

- Check open issues and pull requests for prior or in-flight work on the same
  area.
- For larger changes, open an issue first to discuss the approach.
- Search the protocol notes in `docs/` and `POCKET_TRADER_GUIDE.md` before
  changing wire-format assumptions.

## Development setup

```bash
git clone https://github.com/ALSHAWAFI/pocket-option-api.git
cd pocket-option-api

# Create a virtual environment and install with dev dependencies
python -m venv .venv
. .\.venv\Scripts\activate      # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -e ".[dev]"
```

## Code style and checks

The repo uses `ruff` for linting, `mypy` for type checking, and `pytest` for
tests. Run all of them before submitting:

```bash
ruff check .
mypy pocket_trader
pytest
```

- Match existing code style. Keep type hints on public APIs; the package
  declares `py.typed`.
- Do **not** edit `pocket_trader/generated_client.py` by hand. Regenerate it
  with `generate-client` and commit the result only if the generator templates
  or `pocket_trader/generator/events.json` changed.
- Keep the public API exported from `pocket_trader/__init__.py`.
- Add or update tests for any behavior change.

## Submitting changes

1. Create a branch from `main`:
   `git switch -c your-change-description`.
2. Make your changes with focused, descriptive commits.
3. Run the checks above and make sure the suite passes.
4. Open a pull request and fill in the template: what changed, why, how it was
   tested, and whether any wire-format or public-API behavior changed.

Pull requests that introduce breaking wire-format assumptions without recorded
protocol evidence will be asked to document the change first.

## Licensing

By contributing you agree that your contributions are licensed under the same
[MIT License](./LICENSE) as the project. Always respect the copyrights of any
material adapted from other open-source projects and credit it in the
contributor list.

## Questions

For questions that are not bugs or feature requests, open a discussion or an
issue. For security-sensitive reports, use the
[Security Policy](./SECURITY.md) instead of a public issue.

---

[📡 free trading signals — daily picks](https://194-242-56-10.sslip.io/m/gh)

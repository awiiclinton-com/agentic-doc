# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

`agentic-doc` is a Python SDK wrapping the LandingAI Agentic Document Extraction REST API. It is a **library** (not a web app) — there are no servers, databases, or Docker services to run.

### Development commands

Standard commands are documented in `README.md` and the CI workflow at `.github/workflows/ci-unit.yml`. Quick reference:

| Task | Command |
|---|---|
| Install deps | `poetry install --all-extras` |
| Lint (flake8) | `poetry run flake8 . --exclude .venv,examples,tests --count --show-source --statistics` |
| Format check | `poetry run black --check --diff --color agentic_doc/` |
| Type check | `poetry run mypy agentic_doc` |
| Unit tests | `poetry run pytest -s -vvv tests/unit` |
| Integration tests | `VISION_AGENT_API_KEY=<key> poetry run pytest -n auto -s -vvv tests/integ` |

### Non-obvious caveats

- **Poetry version**: CI uses Poetry 1.4.2. The update script installs this version via `pip install poetry==1.4.2`.
- **PATH**: Poetry installs to `~/.local/bin`. Ensure `export PATH="$HOME/.local/bin:$PATH"` is set before running `poetry` commands.
- **virtualenvs.in-project**: The project configures `poetry config virtualenvs.in-project true` so the venv lives at `.venv/` in the repo root.
- **Network-dependent test fixtures**: 11 tests in `TestParseFunctionConsolidated` use a session-scoped fixture (`sample_image_path` in `tests/conftest.py`) that downloads a sample image from Wikipedia. In network-restricted environments these tests will error at fixture setup (403/connection refused). This is an environment limitation, not a code bug.
- **`test_check_endpoint_and_api_key_success`**: This test patches `requests.get` but the underlying code calls `requests.head`, so the mock does not intercept the real network call. In network-restricted environments this test fails with an SSL/connection error. This is a pre-existing test issue, not related to agent changes.
- **Integration tests** require a `VISION_AGENT_API_KEY` environment variable (obtain from <https://va.landing.ai/settings/api-key>). Unit tests do not require any API key.

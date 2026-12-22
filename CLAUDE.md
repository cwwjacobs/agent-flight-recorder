## Testing

Before running tests, set up a local environment in the repo:

    python3 -m venv .venv
    . .venv/bin/activate
    pip install -e '.[test]' || pip install pytest

Run tests with `python -m pytest`. Never install packages globally or use
--break-system-packages. If pytest cannot be installed (no network), record
the exact failed command and its output, run what can be run directly, and
label the full suite as unrun. Do not report historical pass counts as fresh.

Install the SDK, CLI and backend with `make install` before running the backend suite.

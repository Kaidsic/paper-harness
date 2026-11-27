# Tilt harness — paper backtests on GitHub Actions

A set of GitHub Actions workflows that run paper backtests ("tilts") on
recorded market data, on free GitHub-hosted runners.

## What this repo is

- **Harness only.** Each workflow downloads a payload tarball, extracts
  it, runs the backtest driver, and uploads the results as an artifact.
- The payload (the code under test, the recorded data, and the model)
  is **not in this repo**. It lives in a private repo and is pulled at
  run time with a token stored as a repository Secret
  (`PRIVATE_REPO_TOKEN`). Nothing sensitive is ever committed here.
- No secrets, no API keys, no account credentials, no live trading.
  Every run is a paper backtest on recorded data.

## How a tilt runs

1. A workflow file (`.github/workflows/tilt*.yml`) is added or updated.
   Landing it on `main` triggers the tilt exactly once.
2. The workflow downloads the payload tarballs from the private repo
   (authenticated with `PRIVATE_REPO_TOKEN`), extracts them, and runs
   the backtest driver.
3. Results are uploaded as a workflow artifact (`tilt*-results`).

## Adding a tilt

1. Build the payload tarball and upload it to the private repo
   (the workflow's download step names the paths).
2. Add the workflow file here (`.github/workflows/tilt*.yml`).
3. The tilt runs on the next push of that workflow file.

## License

MIT — see `LICENSE`.

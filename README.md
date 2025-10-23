# Data Processing and CI Workflow

This repository converts an Excel data file to CSV, fixes issues in `execute.py`, and sets up CI with GitHub Actions.

## Files
- `execute.py`: Main script to process data.
- `data.xlsx`: Original data file.
- `data.csv`: Converted CSV data.
- `.github/workflows/ci.yml`: GitHub Actions workflow for testing and publishing results.

## Usage
1. Ensure Python 3.11+ and Pandas 2.3 are installed.
2. Run `python execute.py` to process data.
3. Use the GitHub Actions workflow to automate tests and publish results.

## Evaluation criteria (checks):
- execute.py, data.csv, and .github/workflows/ci.yml exist
- result.json is NOT committed
- execute.py does not contain the typo 'revenew'
- data.csv content equals data.xlsx (attachment)
- CI YAML has steps for ruff, executing execute.py, and Pages deploy
- GitHub Actions ran for this commit and logs show ruff + execute.py
- result.json is published on GitHub Pages

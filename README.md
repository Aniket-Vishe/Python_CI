# Python Calculator (Addition)

A beginner-friendly Python project implementing addition with a `pytest` unit test and automated CI using GitHub Actions.

## Project Structure

```text
python-calculator/
├── .github/
│   └── workflows/
│       └── python-ci.yml
├── calculator.py
├── test_calculator.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Run the Calculator

```bash
python calculator.py
```

Expected output:

```text
PYTHON CALCULATOR
Addition: 15
```

## Run Tests

Install `pytest` if you haven't already:

```bash
pip install -r requirements.txt
```

Run the test suite:

```bash
pytest -v
```

## Push to GitHub

1. Create a new empty repository on GitHub.
2. Run inside the `python-calculator` folder:

```bash
git init
git add .
git commit -m "Initial commit: Python addition with pytest and GitHub Actions"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## GitHub Actions CI

Whenever code is pushed or a pull request targets `main`, `.github/workflows/python-ci.yml`:
1. Checks out the repository (`actions/checkout@v4`).
2. Sets up Python 3.13 with pip caching (`actions/setup-python@v5`).
3. Installs dependencies from `requirements.txt`.
4. Runs `pytest -v` to verify `test_addition`.

View the result under your GitHub repository's **Actions** tab → **Python CI**.

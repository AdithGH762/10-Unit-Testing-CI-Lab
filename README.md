# Experiment 10: Unit Testing and CI Using GitHub Actions

## Aim
To write unit tests for preprocessing and inference modules and automate testing using GitHub Actions for Continuous Integration (CI).

## Requirements
- Python 3.12
- VS Code
- Git and GitHub
- pytest
- GitHub Actions

## Project Structure

```text
10_Unit_Testing_CI_Lab/
│
├── preprocessing.py
├── inference.py
├── test_preprocessing.py
├── test_inference.py
├── requirements.txt
├── .gitignore
└── .github/
    └── workflows/
        └── python-ci.yml
```

## Step 1: Create Virtual Environment

```bash
python3.12 -m venv venv
source venv/bin/activate
```

## Step 2: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install pytest numpy scikit-learn
pip freeze > requirements.txt
```

## Step 3: Create Preprocessing Module

File: `preprocessing.py`

```python
def normalize(data):
    minimum = min(data)
    maximum = max(data)
    return [(x - minimum) / (maximum - minimum) for x in data]
```

This function normalizes values between 0 and 1.

## Step 4: Create Inference Module

File: `inference.py`

```python
def predict(value):
    if value > 0.5:
        return "Positive"
    else:
        return "Negative"
```

This function predicts Positive or Negative based on the input value.

## Step 5: Write Unit Tests

File: `test_preprocessing.py`

```python
from preprocessing import normalize

def test_normalize():
    data = [10, 20, 30]
    result = normalize(data)
    expected = [0.0, 0.5, 1.0]
    assert result == expected
```

File: `test_inference.py`

```python
from inference import predict

def test_positive():
    assert predict(0.8) == "Positive"

def test_negative():
    assert predict(0.2) == "Negative"
```

## Step 6: Run Unit Tests

```bash
pytest
```

Expected result:

```text
3 passed
```

## Step 7: Initialize Git

```bash
git init
git add .
git commit -m "Initial Commit"
```

Create a GitHub repository named `10-Unit-Testing-CI-Lab`.

Connect the local project:

```bash
git remote add origin https://github.com/AdithGH762/10-Unit-Testing-CI-Lab.git
git branch -M main
git push -u origin main
```

## Step 8: Configure GitHub Actions

Create the file:

`.github/workflows/python-ci.yml`

```yaml
name: Python CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Unit Tests
        run: |
          pytest
```

Push the workflow:

```bash
git add .
git commit -m "Add GitHub Actions CI"
git push
```

## Step 9: Verify GitHub Actions

1. Open the GitHub repository.
2. Select the **Actions** tab.
3. Open the Python CI Pipeline workflow.
4. Verify that the workflow runs successfully.
5. A green tick indicates that all unit tests passed.

## Step 10: Test Failure Activity

1. Introduce an incorrect expected output in `test_inference.py`.
2. Commit and push the change.
3. Open GitHub Actions and observe the failed workflow (red cross).
4. Correct the expected output.
5. Commit and push the corrected test.
6. Verify that GitHub Actions passes again (green tick).

The activity was successfully demonstrated. The incorrect test caused the CI pipeline to fail, and correcting the test made it pass.

## Final Result

Unit tests were successfully created for preprocessing and inference modules. GitHub Actions was configured to automatically execute the tests whenever changes were pushed to the main branch.

**Final verification:** 3 tests passed locally and the GitHub Actions workflow completed successfully.

## GitHub Repository

https://github.com/AdithGH762/10-Unit-Testing-CI-Lab

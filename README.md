# BKLN Candidate (Poetry)

Test repository for Python projects using **Poetry** package manager with private packages from JFrog Artifactory.

**JFrog Registry**: https://backlineai.jfrog.io/artifactory/api/pypi/backline-playground-pypi-virtual/simple

## Purpose

This repository is used to test Backline's ability to:
- Work with Python projects using the Poetry package manager
- Access private packages from JFrog Artifactory
- Detect and remediate vulnerabilities in dependencies

## Files

- `pyproject.toml` - Poetry project configuration with dependencies (includes vulnerable `urllib3==1.26.5`)
- `main.py` - Sample application using `backline-simple-logger`
- `vulnerabilities.csv` - Sample vulnerability report for testing CSV imports
- `backline_dependabot_csv_mapping_config.yaml` - Mapping configuration for CSV field mapping

## Setup

Configure Poetry to authenticate with JFrog:

```bash
poetry config http-basic.jfrog your-jfrog-username your-jfrog-api-key
```

Alternatively, set credentials via environment variables:

```bash
export POETRY_HTTP_BASIC_JFROG_USERNAME=your-jfrog-username
export POETRY_HTTP_BASIC_JFROG_PASSWORD=your-jfrog-api-key
```

## Install dependencies

```bash
poetry install
```

## Run

```bash
poetry run python main.py
```

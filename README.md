# BKLN Candidate (Poetry)

Sample project that uses `backline-simple-logger` from JFrog Artifactory with Poetry package manager.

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

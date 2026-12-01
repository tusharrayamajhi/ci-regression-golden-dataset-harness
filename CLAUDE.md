# CI/CD Automated Regression & Golden-Dataset Harness

> Role: AI Evaluation, Infrastructure & Reliability Engineer · Project 1
> Build order: 4 of 40 · Status: not started

## Goal
Build a LangSmith evaluation suite with 100+ edge-case prompts, custom deterministic assertions (JSON schema, tool-call order), and LLM-as-a-Judge scorers that fail GitHub Actions PRs on quality drops.

## Stack
LangSmith SDK, Python or TypeScript, pytest/vitest, GitHub Actions, JSON Schema

## Build plan
1. Golden dataset of 100+ cases with tags (edge, adversarial, regression)
2. Deterministic assertions: JSON schema validity, required tool-call order
3. LLM-as-a-Judge scorer with rubric and calibration set
4. GitHub Actions workflow failing the PR when score drops beyond a threshold

## Definition of done
CI fails on an intentionally degraded prompt and passes on baseline; results visible in LangSmith.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.

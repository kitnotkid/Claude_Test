# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Goal

This repository is for an **AI model comparison website**. The product vision:

1. **Model selection** — The user picks two or more currently available AI models (e.g., Claude, GPT, Gemini, Llama) they want to compare.
2. **Pros/cons research** — For each selected model, the site searches for and gathers pros and cons (strengths, weaknesses, pricing, capabilities, limitations).
3. **Comparison display** — The gathered pros and cons are displayed side by side in the website so the user can compare the models at a glance.

## Current State

The repository is a greenfield project — no code, framework, or tooling has been scaffolded yet. The tech stack has not been chosen.

When scaffolding begins:

- Choose a stack suited to a web app that performs searches per selected model and renders comparison views (e.g., a React/Next.js frontend with a small backend or API route for the search step).
- The "search for pros and cons" step needs a data source strategy — a web search API, a curated dataset, or an LLM-backed research step. Confirm the approach with the user before building it, since it affects cost, hosting, and API keys.
- Update this file with the actual build, dev-server, lint, and test commands once they exist, and document the architecture (where model selection UI, search/research logic, and comparison rendering live).

## Working Conventions

- Develop on feature branches prefixed with `claude/`; do not push to other branches without permission.
- Keep the model list current — new AI models are released frequently, so store the selectable model catalog in data/config rather than hardcoding it throughout the UI.

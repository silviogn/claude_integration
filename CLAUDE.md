# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is a learning/testing repository for Claude Code GitHub integration. It demonstrates how Claude can respond to GitHub issues and PRs via the `@claude` mention trigger.

## Running code

```bash
python3 hello.py
```

## GitHub Actions workflows

Two workflows are configured in `.github/workflows/`:

- **`claude.yml`** — Claude PR Assistant: triggers on issues (opened/assigned), issue comments, PR review comments, and PR reviews that contain `@claude`. Claude then performs whatever the comment instructs.
- **`claude-code-review.yml`** — Claude Code Review: triggers automatically on every PR (opened, synchronized, reopened, ready for review) and runs `/code-review` on the PR.

Both workflows use `anthropics/claude-code-action@v1` and authenticate via the `CLAUDE_CODE_OAUTH_TOKEN` repository secret.

## Triggering Claude via GitHub

Mention `@claude` in an issue body, issue comment, PR review, or PR review comment to have Claude act on the instruction. Example: `@claude add a function that reverses a string`.

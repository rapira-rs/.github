# Contributing to Rapira

Thanks for your interest in improving Rapira. This guide covers what we expect from a contribution
to any repository of the [rapira-rs](https://github.com/rapira-rs) organization.
A repository may ship its own `CONTRIBUTING.md` with setup steps and codebase rules — read it too.

Report issues in the repository they belong to. If you are not sure where, use the
[Rapira issue tracker](https://github.com/rapira-rs/rapira/issues).
Ask questions in [GitHub Discussions](https://github.com/orgs/rapira-rs/discussions).
The documentation lives at [rapira.rs](https://rapira.rs/docs/).

Report vulnerabilities privately as described in the
[Security Policy](https://github.com/rapira-rs/.github/blob/main/.github/SECURITY.md), never in public issues.

## Before you open a PR

- **Understand the issue first.** Read it in full, and if anything is unclear, ask in the issue _before_ implementing — not after.
- **Signal your intent.** If you plan to resolve an issue, say so in a comment first. Someone may already be working on it, or the approach may need a maintainer's confirmation before you start.

## Working with AI assistants

You are the author of the change and own every line of it — exactly as if you had written it yourself.
Review generated code before you publish it: read it, run it, and confirm it is correct.
Raw AI output opened as a PR without a human review pass is not welcome.
When AI helped on a change, feel free to credit it with an `Assisted-By:` commit trailer.

## What we look for

- Focused scope and a clear description of the change.
- Tests for new behavior.
- Green CI.
- Public API or behavior changes reflected in the docs.
- [Conventional Commits](https://www.conventionalcommits.org) titles — the changelog is built from them.

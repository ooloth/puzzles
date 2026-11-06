---
opened: 2026-11-05
status: open
resolves_into: decision
---

# What keeps the dependencies and repository settings current?

## Why it matters

**Nothing proposes an update to this repo's dependencies, so each one moves only when someone
remembers it.** The maintainer's other repos now share one standard, tracked in
[ooloth/dotfiles#251](https://github.com/ooloth/dotfiles/issues/251): update PRs arrive grouped, at
most monthly and only for releases at least 7 days old, CI checks each one, and
[tools/github/repo_settings.py](https://github.com/ooloth/dotfiles/blob/main/tools/github/repo_settings.py)
in the dotfiles repo holds the GitHub security settings to one baseline. This question brings
puzzles up to that standard, with Dependabot or whatever this project decides fills the same role.

**It shows up in production and in local runs alike**, because an update changes the lockfile and
the pinned versions that both install from.

## What would settle it

Which tool proposes updates, and for what: the packages, the CI actions
[what runs the checks on every change?](what-runs-the-checks-on-every-change.md) adds, and the Node
and pnpm versions
[what pins the toolchain versions across machines?](what-pins-the-toolchain-versions-across-machines.md)
chooses. Then how often, how long a new release waits, how updates are grouped, and what checks each
one before it merges. It follows both of those questions, because an update nothing checks is merged
on trust, and the toolchain pin is one of the things updated.

## Properties the answer is scored against

...

## Resolves into

A decision record in [../decisions/](../decisions/), and the configuration it names.

## Source

Raised 2026-11-05, when the other repos' dependency and security settings were standardised and this
repo's CI questions were still open.

## Options

...

## Findings

*Findings are working evidence, not settled fact. Nothing here binds a decision until it graduates to [../constraints.md](../constraints.md) or into a decision record.*

**The repo settings already match the baseline.** On 2026-11-05 `repo_settings.py --check puzzles`
reported no differences: Dependabot alerts and security updates on, a read-only default workflow
token, private vulnerability reporting on, and actions required to be pinned to a full commit SHA.

*Measured — `uv run tools/github/repo_settings.py --check puzzles` in the dotfiles repo, run
2026-11-05.*

**A security alert has opened no update.** Alert 1 (`zod`, direct, high, fixed in 4.6.6) opened on
2026-11-03 with security updates on, and by 2026-11-05 Dependabot had neither run nor opened a PR.
GitHub lists pnpm v7 to v12 as supported, so the pnpm version is not the obvious cause. Whatever
answers this has to explain the silence or replace what caused it.

*Measured — the Dependabot alerts API, the repo's Actions runs (none named Dependabot Updates) and
its pull requests (none), read 2026-11-05. The pnpm support range is Sourced — GitHub's Dependabot
page on supported ecosystems, read 2026-11-05.*

**[ADR-0027](../decisions/0027-a-dependencys-stewardship-matters-in-proportion-to-what-replacing-it-costs.md)
prices the choice of tool.** Moving from one update tool to another is a config file, so its
stewardship counts for little.

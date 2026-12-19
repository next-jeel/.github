# Contributing

These organization-wide defaults apply across NEXT JEEL repositories unless a repository defines stricter local rules.

## Workflow

1. Start from an up-to-date `main` branch and create a focused topic branch.
2. Keep each pull request scoped to a single purpose; separate refactors from behavior changes.
3. Open a pull request referencing the relevant issue (use `Closes #<issue>` in the PR description when the PR resolves it).
4. Ensure all required checks pass and all review comments are resolved before merging.
5. Squash-merge pull requests so `main` stays linear and readable.

## Branch naming

Use lowercase kebab-case branches prefixed by change type:

```text
<type>/<issue-number>-<short-kebab-title>
```

Common types: `feat`, `fix`, `chore`, `refactor`, `perf`, `docs`, `test`, `ci`.

Automated dependency branches (such as `renovate/*`) are exempt.

## Commit messages and PR titles

Follow [Conventional Commits](https://www.conventionalcommits.org):

```text
<type>(<scope>): <imperative subject>
```

- Supported types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, `content`.
- Keep the subject concise (72 characters or fewer), in the imperative mood, with no trailing period.
- Because pull requests are squash-merged, the PR title becomes the commit message on `main` and must follow Conventional Commits.

## Pull request checklist

- Fill in the pull request template with a clear summary and concrete verification steps.
- Run the repository's local checks (lint, typecheck, build, and tests) before requesting review.
- Include before/after screenshots for user-facing UI changes (both RTL and LTR where applicable).
- Confirm no secrets, credentials, `.env` files, or customer data appear in the diff.

## Dependencies and security

- Keep dependencies pinned and lockfiles authoritative (install with `npm ci` or the repository's frozen lockfile command).
- Automated dependency updates (Renovate) enforce a release-age cool-down window for routine updates, while security vulnerability alerts are prioritized immediately without automerge.
- Pin third-party GitHub Actions by full commit SHA with a version comment and grant minimal workflow `permissions:`.
- Report suspected vulnerabilities privately following [SECURITY.md](SECURITY.md) rather than through issues or pull requests.

# Contributing to Envision Construction

Thanks for your interest in contributing. This file applies to **all repositories** in the [Envision-Construction](https://github.com/Envision-Construction) organization unless a repo has its own `CONTRIBUTING.md` that overrides it.

## Ways to contribute

- **Report a bug** — open an issue using the Bug Report template
- **Propose a feature** — open an issue using the Feature Request template
- **Submit a pull request** — see below
- **Improve documentation** — docs PRs are always welcome

## Pull request workflow

1. **Fork & branch.** Branch names: `feat/<slug>`, `fix/<slug>`, `docs/<slug>`, `refactor/<slug>`, `chore/<slug>`.
2. **Make your change.** Keep PRs focused — one logical change per PR.
3. **Write tests.** All non-trivial changes require test coverage. Target ≥80%.
4. **Run local checks:**
   - Python: `ruff check . && ruff format --check . && pytest`
   - TypeScript: `npm run lint && npm run typecheck && npm test`
   - Swift: `swift build && swift test`
5. **Commit style.** Conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `perf:`, `ci:`.
6. **Open a PR against `main`.** Fill in the PR template. Link related issues.
7. **Address review feedback.** CI must pass. Squash-merge when approved.

## Code standards

- **Immutability first** — create new objects, don't mutate.
- **Small files / small functions** — 200–400 LOC per file, <50 LOC per function typical.
- **Explicit error handling** — never silently swallow exceptions.
- **Input validation at boundaries** — fail fast at system edges.
- **No secrets in code** — use env vars or Google Secret Manager. PRs containing secrets will be closed and the secret rotated.

## Security

Never file a public issue for a security vulnerability. See [SECURITY.md](./SECURITY.md) for the private disclosure process.

## Licensing

By contributing, you agree that your contributions are licensed under the same license as the repository. Most Envision repositories are proprietary unless a `LICENSE` file indicates otherwise.

## Questions?

Open a [discussion](https://github.com/orgs/Envision-Construction/discussions) or email [engineering@envisionconstruction.com](mailto:engineering@envisionconstruction.com).

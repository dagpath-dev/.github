# Contributing to Dagpath

Thanks for wanting to help. This guide applies to every repository in the organization unless a repository has its own.

## Before you start

- Look for an existing issue first. For anything bigger than a small fix, open an issue and talk it through before writing code.
- Be kind. All participation is covered by the [Code of Conduct](CODE_OF_CONDUCT.md).
- Security problems do not go in public issues. See [SECURITY.md](SECURITY.md).

## Workflow

1. Fork the repository (or create a branch if you have write access).
2. Branch from `main` with a short name: `feat/critical-path`, `fix/sync-cursor`, `docs/readme`.
3. Make small, focused changes. One pull request, one purpose.
4. Add or update tests. A change without tests needs a reason.
5. Open a pull request and fill in the template. The CI must be green before review.

## Commits

We use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`. Example: `feat(sync): reject mutations with HLC ahead of server time`.

## Code

- Follow the conventions in the repository's README and the existing code around your change.
- Do not add a dependency without saying why in the pull request.
- Never commit secrets, tokens or personal data.

## License

Dagpath is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). By submitting a contribution you agree that it is licensed under the same terms (section 5 of the license).

# Contributing to IT-Stack

## Getting Started

1. Fork the repository you want to contribute to
2. Create a feature branch: `git checkout -b feature/my-feature develop`
3. Make changes following the coding standards below
4. Ensure all lab tests pass: `make test`
5. Submit a pull request to the `develop` branch

## Coding Standards

- Follow existing code style in each repository
- Write tests for all new functionality (unit + lab test)
- Update documentation when changing behavior
- No secrets or credentials in commits

## Lab Test Requirement

All pull requests must include or pass the relevant lab tests.
Run `./tests/labs/test-lab-01.sh` through the affected lab level.

## Commit Messages

Format: `type(scope): short description`
Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`
Example: `feat(keycloak): add SAML client for SuiteCRM`

## Branch Strategy

```
main       ← production-ready, protected
develop    ← integration branch, target for PRs
feature/*  ← new features (branch from develop)
bugfix/*   ← bug fixes (branch from develop)
hotfix/*   ← emergency fixes (branch from main)
```

## Questions?

Open an issue with the label `question` in the relevant repository.

For full contribution guidelines, see the [it-stack-docs CONTRIBUTING.md](https://github.com/it-stack-dev/it-stack-docs/blob/main/CONTRIBUTING.md).

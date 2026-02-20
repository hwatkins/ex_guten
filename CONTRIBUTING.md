# Contributing to ExGuten

Thanks for your interest in contributing! Here are a few guidelines to help things go smoothly.

## Getting Started

```bash
git clone https://github.com/hwatkins/ex_guten.git
cd ex_guten
mix deps.get
mix test
```

## Submitting Changes

1. Fork the repository and create a feature branch from `master`.
2. Make your changes in small, focused commits.
3. Ensure all tests pass: `mix test`
4. Ensure code is formatted: `mix format`
5. Open a pull request against `master`.

## Pull Request Guidelines

- **One concern per PR.** Bug fix, feature, or refactor — not all three at once.
- **Include tests** for any new functionality or bug fixes.
- **Follow existing code style.** Run `mix format` before committing.
- **Write clear commit messages.** A short summary line, then a blank line, then detail if needed.

## Reporting Issues

- Check existing issues before opening a new one.
- Include a minimal reproduction case when reporting bugs.
- Mention your Elixir and OTP versions (`elixir --version`).

## Code of Conduct

Be kind, be respectful. Toxic behaviour will not be tolerated.

## Questions?

Open an issue with the `question` label if something is unclear.
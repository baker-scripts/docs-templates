# Contributing

## Development

Run `pre-commit install` once per clone to install the commit and push hooks.

- Commit hooks run markdownlint, ShellCheck, yamllint, and the other lint checks, matching CI.
- Push hooks build the Plex guide, matching CI.
- Run everything with `pre-commit run --all-files --hook-stage pre-push`.

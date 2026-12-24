# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.**
- **Keep your pull request small and about one subject.** That makes it easier to review.
- **The title of the pull request is a [conventional commit]**, such as
  `fix: fix the return type of GetCarriers`. We squash a pull request into one commit.
  The release tooling reads the title to make the release and the changelog.
- **Run the tests before you open the pull request.** A pull request with a failed test is
  not reviewed.
- **Report a security vulnerability in private.** Send an email to security@myparcel.nl, and do
  not open a public issue.
- **Please write in English**, so that everyone can understand it. An issue in Dutch is fine
  too.

## Set up the project

You need:

- Node.js 24, version 24.21 or later
- pnpm 12, version 12.11 or later
- No Volta on your machine. Its `yarn` does not go through corepack, so the `packageManager`
  field in `package.json` does not stop it.

Fork this repository, clone it to your machine and install the dependencies:

```shell
pnpm install
```

Build the package with `pnpm build`.

Enable ESLint in your editor. `.eslintrc.cjs` holds the ESLint config.

## Run the tests

```shell
pnpm run typecheck
pnpm test:coverage
```

Codecov checks the coverage of a pull request, and `codecov.yml` holds the target. A new
file gets its tests in `<filename>.spec.ts` in the same directory.

## Using Claude

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary

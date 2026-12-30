# PayPal Developer Tools

Homebrew formulae for PayPal Developer Tools.

## Available formulae

| Formula | Command | Description |
| --- | --- | --- |
| [`developer-cli`](Formula/developer-cli.rb) | `paypal` | PayPal Developer Tools |

## Requirements

- macOS on Apple Silicon or Intel
- [Homebrew](https://brew.sh/)

Homebrew installs Node.js as a dependency. You do not need to install Node.js or npm separately.

## Install

```sh
brew install paypal/tools/developer-cli
```

The formula installs the published `@paypal/developer-cli` npm package and makes the `paypal` command available.

Verify the installation and explore the commands:

```sh
paypal version
paypal help
```

## Upgrade

Update a Homebrew installation through Homebrew:

```sh
brew update
brew upgrade paypal/tools/developer-cli
```

## Uninstall

```sh
brew uninstall paypal/tools/developer-cli
```

## Updating developer-cli

A workflow opens a PR when npm tags a new `@paypal/developer-cli` version as `latest`. It checks every 6 hours, or you can run `gh workflow run bump-developer-cli.yml`. Merge a bump PR only after its `macOS install/test/audit` status has passed on the PR's latest commit.

If something goes wrong:

- **Status stuck at pending** (no macOS runner after 20 attempts): run `gh workflow run bump-developer-cli.yml -f test_sha=<PR head commit>` to start the macOS test again.
- **Status failed:** open the run linked from the status. If you push a fix to the PR branch, test the new commit the same way with `test_sha`.
- **Bump PR closed without merging:** the workflow won't open another PR for that version. Reopen the closed PR (restore its branch first if it was deleted), or wait for the next release.

## License

This repository is licensed under [Apache 2.0](LICENSE).

The PayPal Developer CLI is licensed under Apache 2.0.

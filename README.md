# homebrew-formulae

Homebrew tap for Stark macOS tools.

## Requirements

- macOS 26 or later (for the active formulae)
- Apple silicon
- [Homebrew](https://brew.sh)

## Quick start

Tap this repository, then install a formula and start its background service:

```sh
brew tap starkwm/formulae
brew install starkwm/formulae/swm
brew services start swm
```

To build the latest `main` commit instead of a tagged release, pass `--HEAD`:

```sh
brew install --HEAD starkwm/formulae/swm
```

After upgrading a formula, restart its service (and re-grant Accessibility permission if the tool requires it, as macOS ties permission to the versioned Cellar binary):

```sh
brew upgrade swm
brew services restart swm
```

## Formulae

| Formula | Description | Repository |
| --- | --- | --- |
| `swm` | Stark Window Manager for macOS | [starkwm/swm](https://github.com/starkwm/swm) |
| `skbd@2` | Stark Key Bind Daemon for macOS (installs `skbd`) | [starkwm/skbd](https://github.com/starkwm/skbd) |
| `sbar` | Stark Bar for macOS | [starkwm/sbar](https://github.com/starkwm/sbar) |
| `sborders` | Stark Borders for macOS | [starkwm/sborders](https://github.com/starkwm/sborders) |
| `stags` | Stark Window Tags for macOS | [starkwm/stags](https://github.com/starkwm/stags) |

For `skbd@2`, use `skbd@2` when managing the Homebrew service (`brew services start skbd@2`).

## Casks

The `stark` and `stark@tip` casks are retained for the archived [Stark](https://github.com/starkwm/stark) application. New installations should use `swm` instead.

## License

BSD 3-Clause. See [LICENSE](LICENSE).

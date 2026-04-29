# homebrew-auto-low-power-macos

[![Latest Release](https://img.shields.io/github/v/release/wang-yzh/auto-low-power-macos?label=latest%20release)](https://github.com/wang-yzh/auto-low-power-macos/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-0f766e)](https://github.com/wang-yzh/auto-low-power-macos)

Homebrew tap for the Auto Low Power macOS project:

- https://github.com/wang-yzh/auto-low-power-macos

This tap provides the `auto-low-power-macos` formula.

## Install

```bash
brew tap wang-yzh/auto-low-power-macos
brew install auto-low-power-macos
sudo auto-low-power-install
```

Install with a custom threshold:

```bash
sudo AUTO_LOW_POWER_THRESHOLD=30 auto-low-power-install
```

Enable verbose debug logging during install:

```bash
sudo AUTO_LOW_POWER_DEBUG=1 auto-low-power-install
```

## Upgrade

```bash
brew update
brew upgrade auto-low-power-macos
sudo auto-low-power-install
```

The final `sudo auto-low-power-install` step re-installs the updated daemon into `/Library`.

## Uninstall

```bash
sudo auto-low-power-uninstall
brew uninstall auto-low-power-macos
```

Remove the tap itself:

```bash
brew untap wang-yzh/auto-low-power-macos
```

## Notes

- The Homebrew formula installs the project files into Homebrew's prefix.
- The actual macOS daemon is installed only when you run `sudo auto-low-power-install`.
- Release notes and source code live in the main project repository:
  `wang-yzh/auto-low-power-macos`

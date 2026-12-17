# Installation

`setapp-cli` needs [Setapp](https://setapp.com) installed and signed in, on macOS 12 or later.

## Homebrew (recommended)

```sh
brew install maximlevey/tap/setapp-cli
```

Installed this way, `setapp-cli` comes with Setapp 3.52.3, which it needs on [Setapp 3.53.0 and later](Setapp-3.53.0-and-later), and `brew upgrade` keeps it up to date.

## Releases page

Download `setapp-cli-<version>-macos-universal.tar.gz` from the [latest release](https://github.com/maximlevey/setapp-cli/releases/latest), then put `setapp-cli` in a folder on your `PATH`:

```sh
tar -xzf setapp-cli-*-macos-universal.tar.gz
mkdir -p ~/.local/bin
install -m 755 setapp-cli ~/.local/bin/setapp-cli
```

If `~/.local/bin` isn't on your `PATH`, add `export PATH="$HOME/.local/bin:$PATH"` to your shell profile.

## Build from source

See [Building](Building). `make install` builds a universal binary and installs it to `~/.local/bin/setapp-cli`.

## Uninstall

```sh
setapp-cli uninstall
```

This removes `setapp-cli` and the files it keeps on your Mac. Setapp and its apps aren't changed. It asks first; add `--force` to skip the question.

If Homebrew installed it, finish with:

```sh
brew uninstall setapp-cli
brew cleanup --scrub setapp-cli
```

The second command removes Homebrew's cached download of Setapp 3.52.3. Plain `brew cleanup` keeps it.

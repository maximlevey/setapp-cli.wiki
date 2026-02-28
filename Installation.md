# Installation

## Requirements

- macOS 12 or later
- [Setapp](https://setapp.com) installed and running

## Release binary (recommended)

```sh
curl -fsSL https://raw.githubusercontent.com/maximlevey/setapp-cli/main/install.sh | bash
```

This downloads the latest release binary and installs it to `/usr/local/bin`.

To install to a different location:

```sh
curl -fsSL https://raw.githubusercontent.com/maximlevey/setapp-cli/main/install.sh | bash -s -- ~/bin
```

## Build from source

Requires Xcode Command Line Tools (`xcode-select --install`).

```sh
git clone https://github.com/maximlevey/setapp-cli.git && cd setapp-cli
make install
```

`make install` builds a universal binary and installs it to `/usr/local/bin`. Use `sudo make install` if you don't have write access to that directory.

## Uninstall

```sh
rm -f /usr/local/bin/setapp-cli
```

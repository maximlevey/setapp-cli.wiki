# setapp-cli

Install and manage [Setapp](https://setapp.com) apps from the command line.

`setapp-cli` talks to Setapp's own background service to install and uninstall apps, so you can script them. Save your apps to an AppList, keep it in your dotfiles, and restore them on a new Mac, like a Homebrew Brewfile.

## Quick start

```sh
# Install setapp-cli
brew install maximlevey/tap/setapp-cli

# Install a Setapp app
setapp-cli install Proxyman

# Save your installed apps to ~/.setapp/AppList
setapp-cli bundle dump

# Restore them on a new Mac
setapp-cli bundle install
```

## Pages

- **[Installation](Installation)**: Homebrew, the releases page, building from source, uninstalling
- **[Usage](Usage)**: commands, options and output
- **[AppLists](AppLists)**: saving and restoring your apps
- **[How it works](How-it-works)**: architecture and internals
- **[Setapp 3.53.0 and later](Setapp-3.53.0-and-later)**: how `setapp-cli` works with newer Setapp versions
- **[Troubleshooting](Troubleshooting)**: common issues and fixes
- **[Building](Building)**: building, testing and contributing

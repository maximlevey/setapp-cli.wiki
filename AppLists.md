# AppLists

An AppList is a plain-text list of Setapp app names, one per line. It does the same job as a Homebrew Brewfile: save it to your dotfiles, then restore your apps on any Mac.

## Format

```
# Run `setapp-cli bundle install` to install these on a new Mac.

Proxyman
CleanShot X
Bartender 5
iStat Menus    # inline comments are fine
```

- One app name per line, as it appears in Setapp (case doesn't matter)
- `#` starts a comment, on its own line or after a name
- Blank lines are ignored

## Location

The default AppList is `~/.setapp/AppList`. Use another with `--file` (or `-f`) on any `bundle` command, or by setting `SETAPP_APP_LIST_FILE`.

## Typical workflow

### Initial setup

```sh
# Save your current apps
setapp-cli bundle dump --file ~/dotfiles/AppList
```

### New Mac

```sh
# Restore your apps
setapp-cli bundle install --file ~/dotfiles/AppList
```

### Ongoing maintenance

```sh
# Check if anything is missing
setapp-cli bundle check --verbose

# See which installed apps aren't in the AppList, then uninstall them
setapp-cli bundle cleanup
setapp-cli bundle cleanup --force

# Update the AppList after installing new apps
setapp-cli bundle dump --force
```

# Usage

```
setapp-cli <command> [options]
```

Run `setapp-cli help <command>` for detailed help on any command.

## Managing apps

### Search the catalogue

```sh
setapp-cli search markdown
setapp-cli search markdown --desc            # show each app's tagline
setapp-cli search notes --category work      # develop, optimize, work, create or ai
setapp-cli search notes --not-installed
```

Installed apps are marked with a green ✔.

### List installed apps

```sh
setapp-cli list
```

### Install an app

```sh
setapp-cli install Proxyman
setapp-cli install Proxyman --replace   # then remove the non-Setapp copy from /Applications
```

App names aren't case-sensitive.

### Remove an app

```sh
setapp-cli remove Proxyman
```

### Reinstall an app

Uninstalls then reinstalls the app in a single step.

```sh
setapp-cli reinstall Proxyman
```

### Find apps Setapp also offers

List apps in `/Applications` or `~/Applications` that are also available through Setapp:

```sh
setapp-cli check
```

Install Setapp's versions of them:

```sh
setapp-cli check --install
```

## AppList commands

The `bundle` commands work with an AppList, a plain-text list of app names. See [AppLists](AppLists) for the format and a typical workflow.

```sh
setapp-cli bundle dump        # write your installed apps to the AppList
setapp-cli bundle install     # install everything in the AppList
setapp-cli bundle list        # list the apps in the AppList
setapp-cli bundle check       # check everything in the AppList is installed
setapp-cli bundle cleanup     # list installed apps that aren't in the AppList
setapp-cli bundle edit        # open the AppList in $EDITOR
```

Like Homebrew's `brew bundle`:

- `bundle dump` won't overwrite an existing AppList unless you add `--force`.
- `bundle cleanup` only lists what it would uninstall. Add `--force` to uninstall them.
- `bundle check` exits with 1 if anything is missing. Add `--verbose` to list what.
- `bundle install` exits with 1 if any app failed to install.

Every `bundle` command takes `--file` (or `-f`) for an AppList other than `~/.setapp/AppList`.

## Uninstalling setapp-cli

```sh
setapp-cli uninstall
```

See [Installation](Installation#uninstall).

## Output

- `==>` headlines, with the main step of a command in green
- warnings and errors on stderr, with a yellow `Warning:` or red `Error:` label
- lists in columns on a terminal, and one per line when piped

Headlines are cut to the terminal's width unless you pass `--verbose`.

## Global options

| Flag | Description |
| --- | --- |
| `-v`, `--verbose` | Verbose output |
| `-d`, `--debug` | Debug output on stderr |
| `--setapp-path <path>` | Location of Setapp.app, if `setapp-cli` can't find it |
| `--version` | Show the version |
| `-h`, `--help` | Show help |

## Environment variables

| Variable | Description |
| --- | --- |
| `SETAPP_APP_PATH` | Location of Setapp.app, like `--setapp-path` |
| `SETAPP_APP_LIST_FILE` | AppList to use instead of `~/.setapp/AppList` |
| `SETAPP_DEBUG=1` | Debug output, like `--debug` |
| `SETAPP_AGENT_SOURCE` | Another URL or local path for Setapp 3.52.3's archive. See [Setapp 3.53.0 and later](Setapp-3.53.0-and-later) |
| `NO_COLOR`, `SETAPP_NO_COLOR` | Turn colour off |
| `SETAPP_COLOR` | Use colour even when output isn't a terminal |
| `SETAPP_NO_EMOJI` | Show installed apps as `(installed)` instead of ✔ |

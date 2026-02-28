# Usage

```
setapp-cli <subcommand> [options]
```

## Managing apps

### List installed apps

```sh
setapp-cli list
```

### Install an app

```sh
setapp-cli install Proxyman
```

### Remove an app

```sh
setapp-cli remove Proxyman
```

### Reinstall an app

Removes then reinstalls the app in a single step.

```sh
setapp-cli reinstall Proxyman
```

### Check for available apps

Find locally installed apps (in `/Applications`) that are also available through Setapp:

```sh
setapp-cli check
```

Find and install them:

```sh
setapp-cli check --install
```

## Bundle commands

Bundle commands manage a plain-text file of app names. See [Bundle files](Bundle-files) for details on the file format.

### Save installed apps

```sh
# Save to the default bundle (~/.setapp/bundle)
setapp-cli dump

# Save to a specific file
setapp-cli dump --file ~/dotfiles/setapp.bundle
```

`dump` can also be accessed as `setapp-cli bundle dump`.

### Install from a bundle

```sh
# Install from the default bundle
setapp-cli bundle install

# Install from a specific file
setapp-cli bundle install --file ~/dotfiles/setapp.bundle
```

### List bundle contents

```sh
setapp-cli bundle list
```

### Check bundle against installed apps

Exits with code 1 if any apps in the bundle are not installed:

```sh
setapp-cli bundle check
```

### Remove apps not in the bundle

Uninstalls any Setapp apps that are installed but not listed in the bundle file:

```sh
setapp-cli bundle cleanup
```

### Edit the bundle file

Opens the bundle file in `$EDITOR` (or the default app if `$EDITOR` is unset):

```sh
setapp-cli bundle edit
```

### Custom bundle path

All bundle commands accept `--file` (or `-f`) to specify a file other than the default `~/.setapp/bundle`:

```sh
setapp-cli bundle install --file ~/dotfiles/setapp.bundle
setapp-cli bundle check -f ~/dotfiles/setapp.bundle
```

## Global options

| Flag | Description |
| --- | --- |
| `-v`, `--verbose` | Verbose output |
| `-d`, `--debug` | Debug output (sets `SETAPP_DEBUG=1`) |
| `--version` | Show version |
| `-h`, `--help` | Show help |

Run `setapp-cli help <subcommand>` for detailed help on any command.

# Troubleshooting

## Setapp must be running

The XPC service is hosted by Setapp's LaunchAgent. If Setapp isn't running, commands will fail with a connection error.

**Fix:** Open Setapp.app, or check that the LaunchAgent is loaded:

```sh
launchctl list | grep setapp
```

## App not found in Setapp catalogue

The app name must match its name in Setapp, though case doesn't matter. Names may include version numbers (e.g. `Bartender 5`, not `Bartender`).

**Fix:** Run `setapp-cli search <text>` to find the exact name.

## Setapp did not respond

This can happen if Setapp is busy or the network is slow (Setapp may need to download the app).

**Fix:** Try the command again. If it persists, restart Setapp.

## Setapp refused the connection

Setapp 3.53.0 and later only accept requests from Setapp's own apps. `setapp-cli` works around this with the agent from Setapp 3.52.3; see [Setapp 3.53.0 and later](Setapp-3.53.0-and-later). If that fails too, run `setapp-cli diag` and include its output in an [issue](https://github.com/maximlevey/setapp-cli/issues).

## Build fails

The most common cause is missing Xcode Command Line Tools.

**Fix:**

```sh
xcode-select --install
```

Building a universal binary (`make build`) requires full Xcode. If you only have Command Line Tools, the build will fail with an error about `xcbuild`.

## Debug output

For detailed diagnostics, run any command with the `--debug` flag:

```sh
setapp-cli install Proxyman --debug
```

Or set the environment variable:

```sh
SETAPP_DEBUG=1 setapp-cli install Proxyman
```

This prints debug information to stderr, including XPC connection details and framework loading status.

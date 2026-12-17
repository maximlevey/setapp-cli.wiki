# Setapp 3.53.0 and later

From version 3.53.0, Setapp only accepts install and remove requests from its own apps (see [issue 5](https://github.com/maximlevey/setapp-cli/issues/5)). To keep working with these versions, `setapp-cli` borrows the background agent from Setapp 3.52.3, the last version without that check.

## Where the agent comes from

- `setapp-cli` keeps Setapp 3.52.3's archive (about 110 MB) and, when the agent is needed, unpacks it to the temporary folder and checks it's signed by Setapp. If macOS clears the temporary folder, it's unpacked again.
- Installed with Homebrew, the formula downloads the archive from Setapp's own servers, checks its SHA-256, and keeps it inside setapp-cli's own install. `brew uninstall setapp-cli` removes it.
- Downloaded from the releases page or built from source, the first time it's needed, `setapp-cli` downloads the archive itself, checks its SHA-256, and keeps it in `~/Library/Application Support/setapp-cli/sidecar/`.

`setapp-cli` tries Setapp's download server first, then the storage behind it, then a copy of the same file saved on the [Wayback Machine](https://web.archive.org/web/20261216223833/https://dl.devmate.com/com.setapp.DesktopClient/146/1778598233/Setapp-146.zip). Every copy must match the same checksum. If none of them work, set `SETAPP_AGENT_SOURCE` to another URL or to a local copy of `Setapp-146.zip`.

## While a command runs

- While a command installs or removes apps, Setapp's agent is stopped and the 3.52.3 agent takes its place. It uses the same account, so you stay signed in. When the command ends, Setapp's own agent starts again, usually within a few seconds. If a command is killed before it can do that, the next `setapp-cli` command does it.
- The 3.52.3 agent rewrites Setapp's app catalog in its older format, which drops details newer versions show, such as each app's privacy policy. `setapp-cli` keeps a copy of the catalog while the older agent runs and puts it back afterwards.
- Only one `setapp-cli` command uses the agent at a time. Another command that installs or removes apps waits for the first to finish.
- Setapp.app itself isn't changed and keeps updating as usual. The Setapp window may briefly lose its connection while a command runs.
- `list`, `search`, `check` and the read-only `bundle` commands don't use the agent and are unaffected.

## Removing it

`setapp-cli uninstall` removes the archive and everything else `setapp-cli` keeps. To remove only a downloaded archive, delete `~/Library/Application Support/setapp-cli`. Nothing else is left behind once a command finishes.

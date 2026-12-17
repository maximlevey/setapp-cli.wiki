# Building

## Requirements

- macOS 12 or later
- Xcode or Xcode Command Line Tools (a universal `make build` needs full Xcode)
- [Setapp](https://setapp.com) installed, to run it: its framework is loaded at runtime from Setapp's app bundle

## Make targets

```sh
make build        # Build the universal release binary
make install      # Build and install to ~/.local/bin (override with BIN_DIR=)
make uninstall    # Remove the installed binary
make lint         # Run SwiftLint and SwiftFormat
make test         # Run functional tests (--read-only to skip XPC tests)
make clean        # Remove build artifacts
make help         # Show available targets
```

## Development build

```sh
swift build
```

The debug binary is placed in `.build/debug/setapp-cli`. The CLI finds the current user's Setapp framework folder at startup, so downloaded binaries don't need a framework path embedded by the builder.

## Testing

```sh
swift test
./Tests/Scripts/test-framework-loading.sh
```

`swift test` runs the unit tests. The framework-loading script is a regression test that doesn't need Setapp or an account. It covers transitive frameworks, sibling dylibs, paths with spaces, and preserving arguments across the startup relaunch.

Before opening a pull request, run `swift test` and `make lint` (needs [SwiftLint](https://github.com/realm/SwiftLint) and [SwiftFormat](https://github.com/nicklockwood/SwiftFormat)).

## Project structure

```
setapp-cli/
├── Sources/
│   ├── SetappCLI/          # Main app target
│   │   ├── Commands/       # Argument parser commands
│   │   ├── Extensions/     # URL, FileManager helpers
│   │   ├── Helpers/        # Printer, SetappDetector, Database, XPCService, AppListFile, SidecarAgent
│   │   ├── Model/          # SetappApp, SetappError
│   │   └── Protocols/      # Abstractions the tests replace with mocks
│   └── CBridge/            # ObjC bridging header for XPC interop
├── Tests/                  # Unit tests and the framework-loading script
├── Info.plist              # Embedded into binary at compile time
├── Makefile
└── Package.swift
```

# Spicetify CLI — Project Guidelines

Command-line tool to customize the official Spotify client. Supports Windows, macOS, and Linux.

## Architecture

The project has two distinct layers:

### Go CLI (`src/`, `spicetify.go`)

- **Entry point**: `spicetify.go` — manual argument parsing (no CLI framework), splits flags from commands, dispatches to `src/cmd/`
- **`src/cmd/`** — One file per command (`apply.go`, `backup.go`, `config.go`, etc.). Commands are either *chainable* (backup → apply → restore) or *unchainable* (config, color, path)
- **`src/apply/`** — Modifies Spotify JS files via regex-based replacements to inject extensions, custom apps, and themes
- **`src/backup/`** — Copies and extracts original Spotify `.spa` files (zip archives)
- **`src/preprocess/`** — Patches Spotify JS (disable sentry, logging, RTL). Version-aware — checks Spotify version before applying patches
- **`src/status/`** — Detects Spotify state (`STOCK`, `APPLIED`, `MIXED`, `INVALID`) and backup validity
- **`src/utils/`** — Shared utilities: config (INI via `go-ini`), file ops, regex helpers, cross-platform paths, colored output (pterm)

### JavaScript (`Extensions/`, `CustomApps/`, `jsHelper/`)

- **Extensions** — IIFEs with header comments (`// NAME:`, `// AUTHOR:`, etc.). Must poll for `Spicetify.*` APIs before initializing
- **CustomApps** — Self-contained folders with `index.js` (exports `render()`), `manifest.json` (multilingual names, inline SVG icons), and supporting modules
- **jsHelper** — Injected wrappers (`spicetifyWrapper.js` creates `window.Spicetify`, `expFeatures.js`, `homeConfig.js`, `sidebarConfig.js`)
- **Type definitions**: `globals.d.ts` declares the full `Spicetify` namespace API

## Build and Test

```sh
# Build (no Makefile — direct go build)
go build -o spicetify        # Linux/macOS
go build -o spicetify.exe    # Windows

# Run
./spicetify <command> [flags]

# Lint JavaScript (Biome)
npx @biomejs/biome check .
```

There is no test suite. Validate changes by building and running commands against a Spotify installation.

## Code Style

### Go

- Standard `gofmt` formatting
- Imports: stdlib first, then external packages, alphabetically
- One domain per file in `src/cmd/`
- Error handling: `utils.Fatal(err)` for critical errors, not error returns in command handlers
- Cross-platform code uses build tags (`isAdmin/unix.go`, `isAdmin/windows.go`) and `runtime.GOOS` checks

### JavaScript

- Biome formatter: **tabs**, line width 150, ES5 trailing commas
- Extensions use IIFE pattern with retry polling: `if (!Spicetify.API) { setTimeout(fn, 300); return; }`
- CustomApps use `Spicetify.React` / `react.createElement` (no JSX transpilation)
- Settings stored in `localStorage` with app-prefixed keys

## Conventions

- **Config file**: `config-xpui.ini` — INI format with sections `[Setting]`, `[Preprocesses]`, `[AdditionalOptions]`, `[Patch]`, `[Backup]`. Parsed via `go-ini` with `IgnoreContinuation` and `IgnoreInlineComment`
- **Spotify modification**: Regex-based find-and-replace in bundled JS files (`xpui.js`, `index.html`). Use `utils.Replace()`, `utils.ReplaceOnce()`, and callback-based replacement functions
- **Cross-platform paths**: Always use `filepath.Join()`. Platform detection via `runtime.GOOS`. Path expansion via `utils.ReplaceEnvVarsInString()`
- **Spinner UI**: `spinner, _ := utils.Spinner.Start(msg)` → `spinner.Success()` or `spinner.Fail()`
- **Theme CSS variables**: `--spice-*` custom properties with `--spice-rgb-*` variants for opacity
- **CustomApp manifests**: `name` is a multilingual object (50+ locales), icons are inline SVG

## Key Files

| Path | Purpose |
|------|---------|
| `spicetify.go` | CLI entry point, flag/command parsing |
| `src/cmd/cmd.go` | Init config, paths, and settings |
| `src/utils/config.go` | INI config layout and defaults |
| `src/utils/utils.go` | File ops, regex helpers, version detection |
| `src/apply/apply.go` | Core Spotify modification logic |
| `globals.d.ts` | Spicetify TypeScript API definitions |
| `jsHelper/spicetifyWrapper.js` | Creates `window.Spicetify` runtime API |
| `css-map.json` | CSS class mapping for Spotify UI elements |

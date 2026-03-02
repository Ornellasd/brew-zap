# brew-zap 🧹

A tiny shell script that **fully removes a Homebrew cask** — uninstalling it, zapping all leftover files, and untapping its source tap in one shot.

## Why?

`brew uninstall --cask --zap` removes the app and its associated files, but leaves the source tap around. `brew-zap` cleans up the tap too, leaving your system completely spotless.

## Usage

```bash
./brew-zap <cask-name>
```

**Example:**

```bash
./brew-zap firefox
```

This will:
1. Uninstall the cask and zap all associated files/directories
2. Detect the source tap (e.g. `homebrew/cask`)
3. Untap it if found

## Installation

Copy the script somewhere on your `$PATH` and make it executable:

```bash
cp brew-zap /usr/local/bin/brew-zap
chmod +x /usr/local/bin/brew-zap
```

Then run it from anywhere:

```bash
brew-zap <cask-name>
```

## Requirements

- [Homebrew](https://brew.sh)
- `bash`, `awk`, `sed` (standard on macOS)

## License

MIT

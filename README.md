# sync-ext

A command-line tool that batch-syncs subdirectories from a source tree to a destination based on file extension, using `rsync` under the hood. Built for macOS.

Designed for workflows where media files (recordings, captures, renders) accumulate in per-session subdirectories and need to be offloaded to an external or network drive — preserving timestamps, permissions, and directory structure.

## How it works

`sync-ext` scans the immediate subdirectories of a source path for top-level files matching a target extension (`.ts` by default). When a subdirectory qualifies — meaning it contains at least one matching file — its **entire contents** are synced to the corresponding path on the destination using `rsync` in archive mode.

After syncing, source subdirectories may be removed according to a configurable deletion policy. Directories are never deleted after a failed `rsync` transfer. The source root itself is never removed.

Hidden subdirectories (dotfiles) are skipped.

## Installation

Copy `sync-ext` to a directory on your `$PATH`:

```bash
cp sync-ext ~/.local/bin/sync-ext
chmod +x ~/.local/bin/sync-ext
```

Or, if you prefer a system-wide install:

```bash
sudo cp sync-ext /usr/local/bin/sync-ext
sudo chmod +x /usr/local/bin/sync-ext
```

### Requirements

- macOS (tested on macOS 13+)
- `rsync` (ships with macOS)
- Bash 3.2+ (ships with macOS)

## Usage

```
sync-ext <src> <dst> [options]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `<src>`  | Source directory containing subdirectories to sync. |
| `<dst>`  | Destination directory to sync into. |

### Options

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--ext <ext>` | `-X` | `ts` | File extension to target (without dot). |
| `--mode <mode>` | `-M` | `move` | Transfer mode: `move` (remove originals) or `copy` (keep originals). |
| `--dry-run` | | | Show what would happen without moving or deleting anything. |
| `--delete-dir <policy>` | `-D` | `empty` | When to delete a source subdirectory after syncing (see below). |
| `--log <path>` | | `~/Library/Logs/sync-ext.log` | Custom log file path. |
| `--verbose` | `-v` | | Print log entries to terminal. Enables `rsync --progress`. |
| `--version` | `-V` | | Show version and author information. |
| `--help` | `-h` | | Show help message. |

### Deletion policies (`--delete-dir`)

Controls when a source subdirectory is removed after a successful sync. Ignored in `copy` mode.

| Policy | Behavior |
|--------|----------|
| `always` | Delete the source subdirectory regardless of remaining files. |
| `empty` | Delete only if no files remain at all. **(default)** |
| `ext` | Delete only if no top-level files matching the target extension remain. |

## Examples

Move `.ts` recordings to an external drive (default behavior):

```bash
sync-ext ~/Media/recordings "/Volumes/ExternalDrive/recordings"
```

Copy `.mp4` files instead of moving:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" --ext mp4 -M copy
```

Preview what would happen without touching anything:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" --dry-run -v
```

Move with aggressive cleanup — delete source dirs even if non-target files remain:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" -D always
```

## Logging

All operations are logged to `~/Library/Logs/sync-ext.log` by default. The log uses ISO 8601 timestamps with tab-delimited fields, making it compatible with **macOS Console.app** for live streaming and filtering.

Log entries include:

- Session start/end with full configuration
- Per-file transfer details (written by `rsync`'s native `--log-file`)
- Directory-level decisions: sync, delete, skip, keep
- Errors and failed transfers

Override the log path with `--log`:

```bash
sync-ext ~/Media/recordings /Volumes/Backup/recordings --log /tmp/sync-ext-debug.log
```

## Safety features

- **Path overlap detection** — refuses to run if source and destination resolve to the same directory, or if one is nested inside the other.
- **No deletion after failed rsync** — if `rsync` exits with a non-zero code, the source directory is preserved regardless of deletion policy.
- **Copy mode disables deletion** — `--delete-dir` is ignored when `--mode copy` is set.
- **Source root preserved** — the top-level source directory is never removed, only its subdirectories.
- **Dry-run simulation** — `--dry-run` accurately predicts post-transfer deletion decisions by simulating the filesystem state after sync.

## License

[MIT](LICENSE)

## Author

Miquel Brazil

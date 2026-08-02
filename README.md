# sync-ext

A command-line tool that batch-syncs subdirectories from a source tree to a destination based on file extension, using `rsync` under the hood. Built for macOS.

Designed for workflows where media files (recordings, captures, renders) accumulate in per-session subdirectories and need to be offloaded to an external or network drive — preserving timestamps, permissions, and directory structure.

## How it works

`sync-ext` scans the immediate subdirectories of a source path for top-level files matching the target extensions (`.ts` by default). When a subdirectory qualifies — meaning it contains at least one matching file — its **entire contents** are synced to the corresponding path on the destination using `rsync` in archive mode.

After syncing, source subdirectories may be removed according to a configurable deletion policy. Directories are never deleted after a failed `rsync` transfer. The source root itself is never removed.

Hidden subdirectories (dotfiles) are skipped.

Optionally, loose files sitting directly in the source root can be grouped into per-performer folders on the destination — see [Grouping loose root files](#grouping-loose-root-files).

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
| `--ext <list>` | `-X` | `ts` | Comma-separated file extensions to target, without dots (e.g. `mp4,mkv,ts`). |
| `--mode <mode>` | `-M` | `move` | Transfer mode: `move` (remove originals) or `copy` (keep originals). |
| `--dry-run` | | | Show what would happen without moving or deleting anything. |
| `--delete-dir <policy>` | `-D` | `empty` | When to delete a source subdirectory after syncing (see below). |
| `--root-files <mode>` | `-R` | `skip` | How to handle loose files in the source root: `skip` or `group`. |
| `--root-ext <list>` | | same as `--ext` | Extensions for the root pass only. Requires `--root-files group`. |
| `--performer-pattern <ere>` | `-P` | `^(.+)_[0-9]{8}_[0-9]{4}_` | POSIX ERE used to parse the performer from a filename. Capture group 1 is the performer. |
| `--log <path>` | | `~/Library/Logs/sync-ext.log` | Custom log file path. |
| `--verbose` | `-v` | | Print log entries to terminal. Enables `rsync --progress`. |
| `--version` | `-V` | | Show version and author information. |
| `--help` | `-h` | | Show help message. |

### Deletion policies (`--delete-dir`)

Controls when a source subdirectory is removed after a successful sync. Ignored in `copy` mode, and never applied to the root-file pass.

| Policy | Behavior |
|--------|----------|
| `always` | Delete the source subdirectory regardless of remaining files. |
| `empty` | Delete only if no files remain at all. **(default)** |
| `ext` | Delete only if no top-level files matching a target extension remain. |

## Grouping loose root files

By default (`--root-files skip`) files sitting directly in the source root are ignored entirely — only subdirectories are processed. With `--root-files group`, those loose files are sorted into per-performer folders on the destination, created on demand:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" --ext mp4 --root-files group --dry-run
```

Given a file named `d_ryan2_14082024_0742_male_examplesite.mp4`, the performer is `d_ryan2` and the file is synced to `<dst>/d_ryan2/`.

### How the performer name is parsed

The default pattern anchors on the **last** `_DDMMYYYY_HHMM_` timestamp pair in the filename and takes everything to its left. Anchoring on the timestamp — rather than on underscore position or the first token — is what makes awkward names parse correctly:

| Filename | Performer | Why simpler splitting fails |
|----------|-----------|------------------------------|
| `d_ryan2_14082024_0742_male_examplesite.mp4` | `d_ryan2` | performer contains an underscore |
| `capt____nemo_13082024_0158_male_examplesite.mp4` | `capt____nemo` | run of underscores yields empty fields |
| `seabird_1974_26092024_1914_male_examplesite.mp4` | `seabird_1974` | performer ends in a 4-digit number |
| `42skyline_26042023_1855_male_examplesite.mp4` | `42skyline` | performer starts with digits |
| `the_quiet_gardener_01052024_0352_male_examplesite.mp4` | `the_quiet_gardener` | three-token performer name |

For a different naming convention, supply your own POSIX extended regular expression with `--performer-pattern`. Capture group 1 is used as the performer, and the pattern is matched against the full filename including its extension:

```bash
# Files named like "foo-2024-05-01.mp4"
sync-ext ~/in /Volumes/Backup -X mp4 -R group --performer-pattern '^([a-z]+)-'
```

An invalid expression is rejected before any files are touched.

### Destination folders

If a folder matching the performer already exists on the destination with different capitalization, that folder is **reused as-is** — a file parsing to `d_ryan2` lands in an existing `D_Ryan2/`. Destination folders are never renamed.

A performer with files in both a subdirectory *and* the source root ends up with a single merged folder: the subdirectory pass runs first, and the root pass then reuses the folder it created.

### Duplicate downloads

A file named `<base> (N).<ext>` is treated as a duplicate download and handled as follows:

| Situation | Behavior |
|-----------|----------|
| A same-size `<base>.<ext>` exists in the source root or the target destination folder | Skipped and left in the source root. Counted as a duplicate. |
| No such twin exists anywhere | Synced with the ` (N)` suffix **stripped**. The rename is logged. |
| A twin exists but differs in size | Synced verbatim with ` (N)` intact — never overwrites content that differs. |

If two `(N)` files would both be renamed to the same target in one run, only the first is renamed; the rest are synced verbatim so nothing is silently clobbered.

### Unparseable files

Files whose performer cannot be parsed are left in the source root, logged, and reported in the summary. They are never moved or quarantined. **The source root directory itself is never removed**, and the root pass never deletes any directory.

## Examples

Move `.ts` recordings to an external drive (default behavior):

```bash
sync-ext ~/Media/recordings "/Volumes/ExternalDrive/recordings"
```

Copy `.mp4` files instead of moving:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" --ext mp4 -M copy
```

Target several extensions at once:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" --ext mp4,mkv,ts
```

Preview how loose root files would be grouped by performer:

```bash
sync-ext ~/Media/recordings "/Volumes/Backup/recordings" -X mp4 -R group --dry-run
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
- **Root files are never deleted as a group** — the root-file pass never removes a directory, and `--delete-dir` does not apply to it.
- **Unparseable files stay put** — a loose file whose performer cannot be parsed is left in the source root and reported, never moved or quarantined.
- **Destination folders are never renamed** — an existing folder matching case-insensitively is reused exactly as it is on disk.
- **Duplicates are never silently overwritten** — a `(N)` file is only renamed to its clean name when nothing with that name exists; otherwise it is skipped or synced verbatim.
- **Extension validation** — glob metacharacters in `--ext` / `--root-ext` are rejected rather than silently matching more files than intended.
- **Dry-run simulation** — `--dry-run` accurately predicts post-transfer deletion decisions by simulating the filesystem state after sync.

## License

[MIT](LICENSE)

## Author

Miquel Brazil

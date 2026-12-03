# VSCopy 1.20 – User Manual

VSCopy is a file system plugin (WFX) for Total Commander. It shows Windows
Volume Shadow Copies (restore points) as read-only folders. From there you
can copy out single files and folders, find earlier versions of a file and
deleted files, and create new restore points with a name of your choice.

## Requirements

- Windows Vista to Windows 11, Total Commander 32 or 64 bit
- Total Commander runs **as Administrator**
- System Protection is enabled for at least one drive
  (Control Panel > System > System Protection)

## Installation and access

Open the ZIP archive in Total Commander and confirm the installation.
Access via Network Neighborhood (`\\\`) > **VSCopy** or with the command
`cd \\\VSCopy`.

## The start page

| Entry | Content |
|---|---|
| `[Create restore point]` | Enter creates a new restore point (see below) |
| `#Deleted` | Deleted files and folders of a given folder |
| `#Latest` | The newest snapshot of a drive |
| `#Versions` | Earlier versions of a given file |
| `C`, `D` … | One folder per drive that has shadow copies |

`#Deleted`, `#Latest` and `#Versions` first list the drives. Their content
always refers to a path on the real drive. The quickest way to reach them
is a button used from a normal panel (see **Buttons**).

If Total Commander runs without administrator rights, the start page only
contains the file `PLEASE_RUN_AS_ADMIN.txt` (shield icon). Enter on it
starts Total Commander as Administrator in a new window, directly in
VSCopy (Windows User Account Control prompt). The current window stays open. F3 shows the hint
text.

## Drive folders: browsing snapshots

```
\\\VSCopy\C\2026-11-20_08-15-00\Users\...
```

Each drive contains one folder per snapshot, named after its creation time
in local time (`YYYY-MM-DD_hh-mm-ss`), newest first. Below it is the
complete folder tree of the drive at that point in time.

- **F5** copies files and folders to a normal folder.
- **F3** views a file, **Enter** opens it with the associated program
  (from a temporary copy).
- Move, rename, delete and edit are not possible.

## #Latest – newest snapshot

```
\\\VSCopy\#Latest\C\Users\...
```

Equals the newest snapshot of the drive without knowing its timestamp. The
path stays the same when new snapshots are added.

## #Versions – earlier versions of a file

```
\\\VSCopy\#Versions\C\Users\...\Report.docx
```

- `#Versions\C` shows the drive's **current** folder tree. Folders open as
  usual.
- **Enter on a file** opens its version list.
- The list contains every **different** earlier version from all snapshots,
  named after the newest snapshot that holds this version:
  `Report (2026-11-20_08-15-00).docx`.
- Versions with the same size and modification date appear once. A version
  identical to today's file does not appear.
- An empty list means: no snapshot holds a different version.
- The path also works for files that no longer exist today.

## #Deleted – deleted files and folders

```
\\\VSCopy\#Deleted\C\Users\...\Documents
```

- Shows all entries that exist in at least one snapshot **in exactly this
  folder** but are missing on the drive today.
- If an entry exists in several snapshots, the newest one is used.
- Existing subfolders are not listed. `#Deleted\C` therefore only shows
  what was deleted directly in the root of C:.
- Deleted subfolders are listed and can be opened.

## Buttons

For your own buttons in the button bar (right-click the bar > Change >
Append): the **Command** field contains `cd`, the path goes into the
**Parameters** field. Total Commander replaces placeholders such as `%P`
only in the Parameters field.

| Command | Parameters | Action |
|---|---|---|
| `cd` | `\\\VSCopy` | Open VSCopy |
| `cd` | `\\\VSCopy\#Latest\%P` | Open the current folder in the newest snapshot |
| `cd` | `\\\VSCopy\#Versions\%P%N` | Show versions of the file under the cursor |
| `cd` | `\\\VSCopy\#Deleted\%P` | Show deleted entries of the current folder |
| `cd` | `\\\VSCopy\C` | Open the snapshot list of drive C: |

`%P` is the path of the current folder (e.g. `C:\Users\`), `%N` the file
name under the cursor. The buttons are used from a normal panel.

In a `.bar` file a button looks like this:

```ini
cmd1=cd
param1=\\\VSCopy\#Versions\%P%N
menu1=Show versions of the file under the cursor
```

## Creating a restore point

Three ways:

1. **Enter** on `[Create restore point]` on the start page
2. Right-click **VSCopy** in Network Neighborhood > **Properties**
3. In Total Commander's **command line** while VSCopy is open:
   `rp Name` or `restorepoint Name` (names with spaces may be quoted).
   Without a name, the prompt appears.

Process:

- Prompt for the name (description). Default:
  `Manual restore point (VSCopy)`.
- By default Windows creates at most one restore point per 24 hours and
  skips further ones without notice. If the last one is younger, VSCopy
  asks whether to lift this limit for this one restore point. VSCopy then
  sets the registry value `SystemRestorePointCreationFrequency`
  (`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore`) to 0
  for this operation and restores the previous state afterwards.
- Creation takes a few seconds to over a minute. Meanwhile the entry reads
  `[Creating restore point - please wait]`; Total Commander remains usable.
- Afterwards a message appears and the panel is reread. The new snapshot
  is at the top of the drive folder.

## Columns

On first start VSCopy adds the column view `[CustomFields_VSCopy]` to
`wincmd.ini`. It loads automatically when VSCopy is opened and shows size,
date and the column **VSCStatus / Description**.

Plugin fields (column content `[=<fs>.FieldName]`):

| Field | Content | Filled for |
|---|---|---|
| `VSCStatus` | `New`, `Modified`, `Unchanged` compared to the previous snapshot | Entries inside a snapshot (not the oldest one) |
| `RestoreDescription` | Name of the matching restore point | Snapshot folders |
| `SourceSnapshot` | Snapshot the entry comes from | `#Versions`, `#Deleted` |
| `DevicePath` | Device path, e.g. `\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy6\Users` | Snapshot folders and everything inside, `#Versions`, `#Deleted` |
| `ShadowCopyID` | ID of the shadow copy | Snapshot folders |
| `OriginalVolume` | Source volume (`\\?\Volume{…}\`) | Snapshot folders |
| `OriginatingMachine` | Computer that created the snapshot | Snapshot folders |

`VSCStatus` in detail:

- **File:** `New` = not present in the previous snapshot; `Modified` = size
  or modification date differ; `Unchanged` = both identical.
- **Folder:** `Modified` if entries were added or removed directly inside
  it. Changes in deeper subfolders do not count.

Adjusting the view: Configuration > Options > Custom columns, column set
for the file system `VSCopy`.

## Language

Texts and column values come from `VSCPlugin.lng`. The section matching
Total Commander's language is used (`[eng]`, `[deu]`, `[dan]`, `[rus]`,
`[ukr]`); missing entries appear in English.

## Troubleshooting

| Observation | Cause |
|---|---|
| Start page only shows `PLEASE_RUN_AS_ADMIN.txt` | Total Commander runs without administrator rights |
| Start page only shows `[Create restore point]` | No shadow copies exist (check with `vssadmin list shadows` in an administrator command prompt) |
| Error message when creating | System Protection is not enabled for any drive |

Log: create a file `VSCDebug.ini` next to the plugin and restart Total
Commander:

```ini
[Debug]
Enabled=1
```

The log is then written to `VSCPlugin_debug.log` in the same folder.

## Files

| File | Content |
|---|---|
| `VSCPlugin.wfx` | Plugin for Total Commander 32 bit |
| `VSCPlugin.wfx64` | Plugin for Total Commander 64 bit |
| `VSCPlugin.lng` | Language file |
| `VSCPlugin_Setup.ini` | Created on first start; remembers the installed column view |

## License

MIT License, © 2026 Native2904

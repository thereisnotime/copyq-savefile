# copyq-savefile

CopyQ commands for saving clipboard entries to files with timestamped filenames.

Right-click any item in CopyQ and save it to disk — text, HTML, or images. Files are named with a timestamp so nothing gets overwritten.

## Features

- **Save** — instantly saves to default folder, no prompts
- **Save to custom location** — pick where to save via dialog
- **Configure** — set your default save folder

Filenames are `{sha}_{timestamp}.{ext}` — e.g. `a78a1db3_14-30-45_10.03.2026.txt`. The first 8 characters are a SHA-256 hash of the content, followed by the timestamp with seconds. If a file with the same hash already exists, it skips the save and notifies you that the paste is already on disk.

Supports text (`.txt`), HTML (`.html`), and images (`.png`, `.jpg`, `.gif`, `.bmp`, `.svg`). The format is auto-detected from the clipboard item.

## Requirements

- CopyQ **9.0+**

## Install

### Option 1: GUI

1. Copy the contents of `savefile-commands.ini` to your clipboard
2. Open CopyQ → press **F6** (Command dialog)
3. Click **Paste Commands**
4. Click **OK**

### Option 2: CLI

```bash
curl -s https://raw.githubusercontent.com/thereisnotime/copyq-savefile/master/savefile-commands.ini | \
  copyq eval 'var nc = importCommands(input()); var e = commands(); for (var i = 0; i < nc.length; i++) e.push(nc[i]); setCommands(e);'
```

### Option 3: Load from file

```bash
git clone https://github.com/thereisnotime/copyq-savefile.git
cat copyq-savefile/savefile-commands.ini | \
  copyq eval 'var nc = importCommands(input()); var e = commands(); for (var i = 0; i < nc.length; i++) e.push(nc[i]); setCommands(e);'
```

## Configuration

The default save folder is `~/Documents/Pastes` (created automatically if it doesn't exist). You can change it anytime via the right-click menu: **Save to File → Configure...**

Settings are stored using CopyQ's `settings()` API under the `savefile/` namespace.

## Update

Remove old commands first, then install the new version:

```bash
copyq eval 'var c = commands(); var keep = []; for (var i = 0; i < c.length; i++) { if (String(c[i].name).indexOf("Save to File") < 0) keep.push(c[i]); } setCommands(keep);' && \
curl -s https://raw.githubusercontent.com/thereisnotime/copyq-savefile/master/savefile-commands.ini | \
  copyq eval 'var nc = importCommands(input()); var e = commands(); for (var i = 0; i < nc.length; i++) e.push(nc[i]); setCommands(e);'
```

Your configuration (default folder) is preserved since it's stored separately via `settings()`.

## Uninstall

### CLI

```bash
copyq eval 'var c = commands(); var keep = []; for (var i = 0; i < c.length; i++) { if (String(c[i].name).indexOf("Save to File") < 0) keep.push(c[i]); } setCommands(keep);'
```

### GUI

Open CopyQ → **F6** → select and delete all commands starting with "Save to File|".

## More CopyQ plugins

- [copyq-wastebin](https://github.com/thereisnotime/copyq-wastebin) — share clipboard items via a Wastebin paste service
- [copyq-qrcode](https://github.com/thereisnotime/copyq-qrcode) — generate QR codes from clipboard text

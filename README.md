# claudecode-screenshot

A Claude Code plugin that lets you drag to select a screen region, annotate it with freehand drawing, and load the result directly into the conversation.

## Install via Claude Code

```
/plugin install claudecode-screenshot@claude-plugins-official
```

Or browse for it in `/plugin > Discover`.

## Manual install

```bash
git clone https://github.com/yancx1998/claudecode-screenshot
mkdir -p ~/.claude/commands
cp claudecode-screenshot/commands/screenshot.md ~/.claude/commands/screenshot.md
```

The Python screenshot tool is self-bootstrapping — it will be written to `~/.claude/screenshot_tool.py` automatically on first use.

## Usage

Type `/screenshot` in Claude Code. A fullscreen overlay appears over your screen — drag to select the region you want to capture. An annotation window opens where you can draw, highlight, or circle items. Click **Done**; the annotated screenshot loads into the conversation.

## Requirements

- Python 3 with tkinter (standard library)
- `pip install pillow` (required for screen capture)
- Linux fallback: `sudo apt install scrot` (if Pillow ImageGrab fails)

## Linux

The script auto-sets `DISPLAY=:0` if running in an SSH session with a physical display available.

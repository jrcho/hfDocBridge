![1779356646954](image/README/1779356646954.png)![1779356649192](image/README/1779356649192.png)# hfDocBridge

Clipboard-based document bridge for Word, HWP, and Markdown.

`hfDocBridge` is a local clipboard bridge for moving document selections between Microsoft Word, Hancom HWP, and Markdown.

It is not a math-only converter. It is intended to preserve document selections as much as practical, including text, headings, lists, tables, equations, and images. Markdown is still a text format, so images require separate file references. This version does not manage bundled image files for Markdown output.

## Run And Distribute

Copy `hfDocBridge.exe` to any convenient location and run it. A desktop folder, work folder, or personal tools folder is fine.

The app is designed to stay open next to Word or HWP while you copy, convert, and paste document selections.

## Requirements

The full workflow requires:

- Microsoft Word: used to save Word selections as DOCX and to create Word-friendly clipboard formats.
- Hancom HWP: used to copy HWP selections and provide `DOCX Format` clipboard data.
- Pandoc: used to convert between Markdown and DOCX.

Pandoc can be downloaded from the official installation page:

```text
https://pandoc.org/installing.html
```

On Windows, the Pandoc installer is the simplest option. The official installer installs Pandoc and adds the `pandoc` executable location to `PATH`.

If the app cannot find Pandoc automatically, open `Settings` with the `...` button and set the `pandoc.exe` path manually.

## Third-Party Tool And License Notice

This app runs Pandoc as an external program for Markdown/DOCX conversion. Pandoc is not bundled with this app unless a separate distribution explicitly says so. The app calls the user-installed `pandoc.exe`.

Pandoc is governed by the Pandoc project's own license. See the official Pandoc repository and distribution documents for Pandoc copyright and license information.

```text
https://github.com/jgm/pandoc
https://pandoc.org/installing.html
```

Settings are stored under the user account:

```text
%APPDATA%/hfDocBridge/settings.json
```

## Clipboard Concept

This app does not directly exchange files. It reads the current clipboard content, converts it, and writes the converted result back to the clipboard.

The clipboard contains the result of the latest copy or conversion operation. Older clipboard content is replaced. However, one copy operation can place the same content on the clipboard in multiple formats at the same time.

For example, copying from Word may place `Text`, `RTF`, `HTML`, and Office-specific formats on the clipboard. Copying plain text from a text editor afterward replaces those Word formats with the new `Text` content.

## Status Line

The status line at the bottom of the main window shows the major clipboard formats recognized by the app.

```text
Clipboard: Text
Clipboard: RTF + Text
Clipboard: HWP-ready
Clipboard: HWP-ready + Text
Clipboard: no supported data
```

`HWP-ready` does not mean a normal Word DOCX paste format. It means the clipboard contains `DOCX Format` data that HWP can paste, or that this app can use for HWP-side conversion.

Hover over the status line to see which conversion groups are enabled.

```text
Clipboard: Text | enabled: MD, Word
Clipboard: HWP-ready | DOCX Format data for HWP paste/conversion | enabled: HWP
```

The status line is a summary of the formats this app uses for conversion decisions, not a complete list of all clipboard formats.

## Button Enable Conditions

Buttons are enabled only when the current clipboard contains usable data.

| Button | Required clipboard data |
| --- | --- |
| `MD ? Word` | Non-empty `Text` |
| `MD ? HWP` | Non-empty `Text` |
| `Word ? MD` | Non-empty `Text` or `RTF` |
| `Word ? HWP` | Non-empty `Text` or `RTF` |
| `HWP ? MD` | `DOCX Format` |
| `HWP ? Word` | `DOCX Format` |

Clipboard state is refreshed both from Windows clipboard update messages and from a 500 ms timer. If you copy something in another app while `hfDocBridge` is open, the buttons and status line update automatically.

## Scope And Limits

Word/HWP-to-Word/HWP paths use DOCX and native application clipboard formats, so text, tables, images, and equations can often be preserved well.

Markdown output is plain text. Text, headings, lists, tables, and equations can be represented as Markdown, but images are not embedded directly in the Markdown text. Pandoc may create references such as `media/...`, but this app only places the Markdown text on the clipboard and does not manage the referenced image files.

Markdown-to-Word/HWP paths convert Markdown text to DOCX through Pandoc before placing the result on the clipboard. Markdown tables and equations can convert well. Images are meaningful only when the Markdown references image files that Pandoc can access.

For Hyfeast-authored Markdown, use `$...$` for inline math and `$$...$$` for display math. On Markdown-to-Word/HWP input, `hfDocBridge` also accepts `\(...\)` and `\[...\]` as compatibility delimiters and normalizes them to the Hyfeast Markdown form before running Pandoc.

## Basic Workflows

### Markdown To Word

1. Copy Markdown text.
2. Confirm that the status line shows `Clipboard: Text`.
3. Click `MD ? Word`.
4. Paste into Word.

After success, the clipboard contains Word-generated formats. The status line usually becomes something like `Clipboard: RTF + Text`.

If the Markdown content is large, the app automatically switches from clipboard conversion to saving a DOCX file.

Current automatic file-export thresholds:

- More than 12,000 Markdown characters
- More than 30 display math blocks

### Markdown To HWP

1. Copy Markdown text.
2. Click `MD ? HWP`.
3. Paste into HWP.

After success, the clipboard contains `DOCX Format` data for HWP paste. The status line usually shows `Clipboard: HWP-ready` or `Clipboard: HWP-ready + Text`.

### Word To Markdown

1. Select content in Word and press `Ctrl+C`.
2. Confirm that the status line shows something like `Clipboard: RTF + Text`.
3. Click `Word ? MD`.
4. Markdown text is placed on the clipboard.

After success, the clipboard is replaced with Markdown plain text. The status line becomes `Clipboard: Text`.

### Word To HWP

1. Select content in Word and press `Ctrl+C`.
2. Click `Word ? HWP`.
3. Paste into HWP.

After success, the clipboard contains `DOCX Format` data for HWP paste. The status line becomes `Clipboard: HWP-ready`.

### HWP To Markdown

1. Select content in HWP and press `Ctrl+C`.
2. Confirm that the status line includes `HWP-ready`.
3. Click `HWP ? MD`.
4. Markdown text is placed on the clipboard.

After success, the previous `DOCX Format` data is gone and only Markdown plain text remains. To run `HWP ? Word` afterward, copy the selection from HWP again.

### HWP To Word

1. Select content in HWP and press `Ctrl+C`.
2. Confirm that the status line includes `HWP-ready`.
3. Click `HWP ? Word`.
4. Paste into Word.

After success, the clipboard contains Word-generated formats.

## Hotkeys

Default hotkeys:

| Function | Default hotkey |
| --- | --- |
| `MD ? Word` | `Ctrl+Alt+M` |
| `MD ? HWP` | `Ctrl+Alt+H` |
| `Word ? MD` | `Ctrl+Alt+W` |
| `Word ? HWP` | `Ctrl+Alt+Shift+H` |
| `HWP ? MD` | `Ctrl+Alt+D` |
| `HWP ? Word` | `Ctrl+Alt+Shift+W` |

Hotkeys can be changed in `Settings`. When a hotkey is used, the app first copies the current selection from the active window and then runs the selected conversion.

## Common Confusions

- `HWP-ready` means data prepared for HWP paste. It does not mean a format that Word will paste directly.
- After `HWP ? MD`, `DOCX Format` is no longer on the clipboard. The final clipboard content is Markdown `Text`.
- After `MD ? Word`, the original Markdown text is replaced by Word-generated clipboard formats.
- If `Text` is present, both `MD ? ...` and `Word ? ...` buttons may be enabled because plain text can also be pasted into Word.
- Clipboard formats do not accumulate. The latest copy or conversion operation replaces the clipboard with a new set of formats.

## Troubleshooting

- If a button is disabled, check the status line first.
- If `HWP ? ...` buttons are disabled, copy the selection from HWP again.
- If `MD ? ...` buttons are disabled, make sure Markdown text is on the clipboard.
- If a Pandoc error appears, set the `pandoc.exe` path again in `Settings`.
- If Word or HWP is not installed, conversions in the corresponding direction may fail.
- HWP-related conversions depend on the HWP version or edition exposing compatible `DOCX Format` clipboard data. If that data is missing or different, HWP conversions may be disabled or may fail.

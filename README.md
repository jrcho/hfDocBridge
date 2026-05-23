# hfDocBridge

Clipboard bridge for Microsoft Word, Hancom HWP, and Markdown.

`hfDocBridge` converts the current clipboard selection and puts the converted result back on the clipboard. It is not a math-only converter. Keep it open next to Word or HWP, copy a selection, click a conversion button, then paste the result.

## Quick Start

1. Install the required apps:
   - Microsoft Word
   - Hancom HWP
   - Pandoc: `https://pandoc.org/installing.html`
2. Run `hfDocBridge.exe` from any convenient folder.
3. On first launch, Windows SmartScreen may show `Windows protected your PC` or `Unknown publisher`. Click `More info`, then `Run anyway`.
4. Copy content from Word, HWP, or a Markdown editor.
5. Click the matching conversion button and paste the result.

If Pandoc is not found automatically, open `Settings` with the `...` button and set the `pandoc.exe` path.

## Buttons

| Button | Use when clipboard contains | Result |
| --- | --- | --- |
| `MD -> Word` | Markdown text | Word-ready clipboard |
| `MD -> HWP` | Markdown text | HWP-ready clipboard |
| `Word -> MD` | Word selection | Markdown text on clipboard |
| `Word -> HWP` | Word selection | HWP-ready clipboard |
| `HWP -> MD` | HWP selection | Markdown text on clipboard |
| `HWP -> Word` | HWP selection | Word-ready clipboard |

The status line shows what `hfDocBridge` currently recognizes, such as `Clipboard: Text`, `Clipboard: RTF + Text`, `Clipboard: HWP-ready`, or `Clipboard: no supported data`. If a button is disabled, copy the source selection again and check the status line.

## Markdown Notes

- Official Hyfeast Markdown math uses `$...$` for inline math and `$$...$$` for display math.
- Markdown-to-Word/HWP also accepts `\(...\)` and `\[...\]` as compatibility math delimiters.
- Every fenced code block is preserved as code, regardless of the label after the opening fence. Labels such as `inp`, `math`, `python`, or any other string do not make the block a Word equation.
- To create a Word equation, use `$...$`, `$$...$$`, `\(...\)`, or `\[...\]`, not a fenced code block.
- Markdown output is plain text. Images are not bundled; image references only work when the referenced files are available to Pandoc.
- Very large Markdown input may be exported as a DOCX file instead of being placed directly on the clipboard.

## Hotkeys

| Function | Default hotkey |
| --- | --- |
| `MD -> Word` | `Ctrl+Alt+M` |
| `MD -> HWP` | `Ctrl+Alt+H` |
| `Word -> MD` | `Ctrl+Alt+W` |
| `Word -> HWP` | `Ctrl+Alt+Shift+H` |
| `HWP -> MD` | `Ctrl+Alt+D` |
| `HWP -> Word` | `Ctrl+Alt+Shift+W` |

Hotkeys can be changed in `Settings`. When a hotkey is used, the app first copies the active selection and then runs the selected conversion.

## Troubleshooting

- Button disabled: copy the source content again and check the status line.
- `MD -> ...` disabled: make sure Markdown text is on the clipboard.
- `HWP -> ...` disabled: copy the selection from HWP again. HWP must provide compatible `DOCX Format` clipboard data.
- Pandoc error: set the `pandoc.exe` path in `Settings`.
- Word or HWP error: make sure the required app is installed and not blocked by a modal dialog.

## Third-Party Notice

`hfDocBridge` calls the user-installed Pandoc executable for Markdown/DOCX conversion. Pandoc is free and open-source software, but it is not bundled unless a separate distribution explicitly says so. See:

```text
https://github.com/jgm/pandoc
https://pandoc.org/installing.html
```

Settings are stored under `%APPDATA%/hfDocBridge/settings.json`.

## Feedback

For bug reports or improvement suggestions, contact `jrcho2012@gmail.com`.

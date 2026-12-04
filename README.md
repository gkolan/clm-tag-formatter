# CLM Tag Formatter

A free formatter and validator for **DocuSign CLM** Word templates. Paste a template (or drop the .docx) and get it back indented, color-matched and checked: every `<# ... #>` merge tag (DocGen tags like Repeat, Conditional, Content, TableRow, Suppress and TrackedContent) is validated against DocuSign's documentation, including the XPath in `Select` and `Test`.

**[Open the CLM Tag Formatter](https://gkolan.github.io/clm-tag-formatter/)**

[![CLM Tag Formatter: indented, color-matched DocuSign CLM merge tags](social-card.png)](https://gkolan.github.io/clm-tag-formatter/)

**Runs locally.** There is no server; the page's Content Security Policy (`connect-src 'none'`) stops it from sending data anywhere, and it works offline once open.

## What it does

- **Formats.** Indents by block (Repeat, Group, Conditional, TrackedContent) without moving any tag to a different line, since tag placement in Word paragraphs matters to CLM. Fixes the curly quotes and odd spaces Word adds, and tells you what it fixed.
- **Checks.** Unknown tags and attributes (with case hints), missing required attributes, wrong true/false values, invalid XPath, unclosed or crossed blocks, and TagRefs that point nowhere.
- **Fixes.** One-click fixes for the clear cases, and **Fix all**. Ctrl+Z undoes them.
- **Shows structure.** Block pairs share a color. Hover a tag, or step through tags with the arrow keys, to see its partner, the line or table column a Suppress tag removes, and the loop its Select reads from.
- **Checks against sample data.** Paste sample XML from your workflow and every Select is run in the context CLM would use. Selects that find nothing are flagged, often with "did you mean" hints.
- **Reads .docx files.** Drop a Word file on the template box: it checks that table tags sit in real Word tables and that SuppressListItem sits in a list.
- **Copies cleanly.** Copy clean, or click a tag or line number, to get plain text ready to paste back into Word: no indentation, colors or line numbers.

Light and dark themes (it follows your system by default), keyboard accessible, and text contrast checked against WCAG 2 AA.

## Files

| File | What it is |
|---|---|
| [`index.html`](index.html) | The whole tool in one file. No build step, no dependencies. |
| [`test.html`](test.html) | Tests. Serve the folder and open it; the page title turns PASS or FAIL. |
| [`CLM-WORD-MERGE-TAGS.md`](CLM-WORD-MERGE-TAGS.md) | Reference for every documented CLM Word merge tag, with links to the DocuSign support articles. |

## Run it locally

Open `index.html` in a browser. To run the tests, serve the folder, because the test page loads the tool in a frame:

```
python -m http.server 8765
```

Then open http://localhost:8765/test.html.

## Notes

Made by [Gautam Kolan](https://gautamkolan.com). Not affiliated with DocuSign. Tag rules come from DocuSign's public CLM documentation; check anything critical against your own CLM environment.

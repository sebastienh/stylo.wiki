# Plugins and Export

Stylo is organized around plugins for export, style editing, tags, and audio
tools.

## Export Plugins

Stylo can export selected files from the current editor panel to:

- plain text
- Markdown
- HTML
- Word
- PDF

The export command works on the files currently selected in the active editor
panel. This makes it possible to export one file, a group of files, or another
combination represented by the panel selection.

## Style Editor Plugin

The Style Editor plugin manages document styles and stylesheets.

It provides:

- a styles list
- a style inspector
- stylesheet editing
- issue reporting for stylesheet source
- explicit application of pending style changes

Stylo styles are stored with the document, so style changes can travel with the
`.stylo` file.

## Tags Plugin

The Tags plugin visualizes Markdown attributes as tags. It can show attributes
by key or by value, select tags, highlight matching text in the editor, and move
between matches.

Example Markdown attribute:

```markdown
{status=revised}
This paragraph has a status tag.
```

Example class tag:

```markdown
{.revised}
This paragraph has a class tag.
```

In value mode, both examples can appear together as `revised`.

## Audio Plugin

The Audio plugin associates recordings with text files. Each file can have
multiple recordings, and recordings can be named, selected, played, paused, and
deleted.

The audio tools are designed for note-taking workflows where writing and
recording need to happen at the same time. Keyboard shortcuts allow recording
and playback control without leaving the editor.

Common actions:

- start or stop a recording
- add another recording to the current file
- play or pause a selected recording
- jump backward or forward during playback
- rename or delete recordings

## Plugin Projects

The source repository includes project directories for:

- `HtmlExportPlugin`
- `MarkdownExportPlugin`
- `PdfExportPlugin`
- `TextExportPlugin`
- `WordExportPlugin`
- `StyloAudioPlugin`
- `StyleEditorPlugin`
- `TagsPlugin`

Prebuilt plugin bundles are not required in the public source tree.

# Getting Started

Stylo is a Markdown editor for macOS. It focuses on writing in a multi-file
document, styling Markdown source with CSS, and exporting selected files to
common output formats.

## Documents

Stylo uses the `.stylo` document format. On disk, a `.stylo` document is a
directory package. In Finder, macOS presents it as a single document file.

A document can contain groups, directories, and text files. The file outline
lets you organize those items while editor panels show the selected text files.

## Document Window

A document window is organized into three main areas:

1. Navigator area
2. Content area
3. Utility tools area

The navigator is where files and tools are selected. The content area contains
one or more editor panels. The utility tools area appears when a plugin exposes
tools that belong next to the document.

## Navigator

The navigator controls the document structure and the current tool. It contains
the files outline, tool selectors, and controls for showing panels.

Use the files outline to:

- create groups, directories, and files
- rename items
- move files or directories by dragging them
- select which files are shown in the current editor panel

## Editor Panels

Stylo can show multiple editor panels at the same time. Each panel has its own
selection, title, and navigation history.

An editor panel can:

- show one or more selected text files
- add a new editor under the current file
- move backward or forward through its selection history
- be renamed or closed

## File Editor

Each file editor shows the text source for one file. The toolbar provides audio
controls for that file and a file information popup with details such as name,
path, statistics, and reading-time estimates.

Double-clicking the file title lets you rename it from the editor.

## Focus Mode

Focus mode helps isolate the part of the text being edited. Supported focus
levels are:

- sentence
- paragraph
- block

In focus mode, the current element can remain visually prominent while the rest
of the document fades according to the active style.

## Tags and Highlights

Stylo supports Markdown attributes that can be used as tags:

```markdown
{.needs-rework}
This paragraph still needs editing.
```

These attributes can be styled with CSS and surfaced through the Tags plugin for
navigation and highlighting.

## Export

Stylo can export selected files from the current editor panel to:

- plain text
- Markdown
- HTML
- Word
- PDF

Open the export preview from the File menu, choose the destination format, then
save from the export title bar.

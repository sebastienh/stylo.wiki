# Stylo Wiki

Stylo is a macOS Markdown writing and document-editing application with
CSS-driven editor styles, multi-file documents, export plugins, tags, and audio
tools.

This wiki is based on the bundled help documentation stored in the repository at
`Stylo/Documentation/documentation-en.stylo`.

## Start Here

- [[Getting Started|Getting-Started]]
- [[Markdown Reference|Markdown-Reference]]
- [[Styling with CSS|Styling-with-CSS]]
- [[Plugins and Export|Plugins-and-Export]]
- [[Keyboard Shortcuts|Keyboard-Shortcuts]]
- [[Contributor Guide|Contributor-Guide]]
- [[Documentation Sources|Documentation-Sources]]

## What Stylo Is

Stylo edits Markdown documents and stores them in the native `.stylo` package
format. A `.stylo` document is a directory presented by macOS as a single file,
which lets the document carry Markdown source files, style definitions, and
related resources together.

The editor uses CommonMark-flavored Markdown, adds GitHub-style tables and
strikethrough, and includes Markdown attributes for tagging or styling sections
of text without falling back to raw HTML.

Stylo styles Markdown source text with a lightweight CSS engine. Styles can
define light and dark appearances, target Markdown tokens through pseudo
elements, and react to editor states such as focus, fade, highlight, and flash.

## Source Repository

- Repository: https://github.com/sebastienh/stylo
- License: MIT
- Main workspace: `Writer.xcworkspace`

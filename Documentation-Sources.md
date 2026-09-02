# Documentation Sources

The bundled help source lives at:

`Stylo/Documentation/documentation-en.stylo`

That document contains Markdown files used to generate the app help and web
documentation.

## Main Source Areas

- `about/` - notes about documentation generation
- `stylo/` - app overview, document window, navigator, editor panels, files, and
  common user actions
- `markdown/` - Markdown syntax reference and Stylo-specific Markdown
  attributes
- `css/` - Stylo CSS reference, selectors, properties, cascading, variables, and
  pseudo elements
- `styles/` - style editor workflows and stylesheet editing
- `tags/` - tags plugin documentation
- `audio/` - audio recording and playback tools
- `acknowledgments/` - license and bundled asset acknowledgments

## Generated Help

Generated HTML help is stored under:

`Stylo/Documentation/html`

The repository currently keeps generated help output because it is part of the
existing app bundle workflow. A future cleanup can make source documentation and
generated documentation easier to distinguish.

## Updating Help

The old project notes describe a manual help update process:

1. Export Markdown files to `*-original.html`.
2. Copy the generated body into the corresponding help HTML file.
3. Adjust links from source-document paths to app-help paths.
4. Regenerate the Apple Help search index with `hiutil`.

This process should be documented more precisely before large documentation
changes are made.

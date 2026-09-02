# Contributor Guide

This repository is a clean open-source snapshot of the Stylo codebase. It keeps
the original multi-project Xcode layout so the app remains buildable while
cleanup happens incrementally.

## Build Setup

1. Clone the repository.
2. Open `Writer.xcworkspace` in Xcode.
3. Let Xcode resolve Swift package dependencies.
4. Select the app, help, framework, or test scheme you want to work on.
5. Build with `Product > Build`.

The current repository has iCloud capabilities disabled. Xcode may still ask
you to select a signing team for local development.

## Shared Schemes

The workspace currently includes shared schemes for:

- `Nodio`
- `NodioHelp`
- `StyloHelp`
- selected framework and test targets

Some older schemes may exist only as local user schemes. Recreating or sharing
missing public schemes is a good future cleanup task.

## Repository Layout

- `Stylo/` - main application source, resources, tests, and bundled help
- `WriterCommon/` - shared editor and document behavior
- `StyloCoreMac/` - macOS editor UI support
- `Common/` - shared utility and model code
- `Markdown/` - Markdown parser and renderer
- `Web/` - CSS, HTML, DOM, and rendering support
- plugin directories - export, style editor, tags, and audio plugins
- `Resources/`, `design/`, `google-fonts/` - build and documentation assets

## Dependencies

Swift package dependencies are pinned in
`Writer.xcworkspace/xcshareddata/swiftpm/Package.resolved`.

The current package set includes:

- Stencil
- PathKit
- Spectre
- SwiftProtobuf
- PromiseKit

## Contribution Guidelines

- Keep pull requests focused on one issue or cleanup area.
- Avoid broad Xcode project rewrites unless that is the explicit task.
- Do not commit personal signing material, provisioning profiles, or local Xcode
  user data.
- Do not commit generated build products or prebuilt plugin bundles.
- Preserve the existing project layout unless the change is specifically about
  repository organization.
- Build the relevant scheme before opening a pull request.

## Known Cleanup Areas

- Public scheme sharing for fresh clones.
- Separating generated help output from source help files.
- Reviewing large bundled assets and fonts.
- Removing legacy out-of-tree workspace references through Xcode-managed edits.
- Adding continuous integration once command-line build assumptions are cleaned
  up.

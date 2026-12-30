# OneScript Gallery

The official source of the OneScript Gallery. OneScript reads [`source.json`](source.json) from the default branch and lists its projects.

Each project's zip is published as a GitHub Release with the tag `<id>@<version>`. Its screenshots live under `projects/<id>/images/`.

To publish a new version:

1. Create a release with the tag `<id>@<version>` and attach `<id>-<version>.zip`.
2. Update the project's `version` and `downloadURL` in `source.json`.

GitHub caches `source.json` for about five minutes, so changes don't appear in the app immediately.

To make your own source, see [Project sources](https://onescript.define.to/docs/project-source).

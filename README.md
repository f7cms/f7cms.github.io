# f7cms.github.io

Public files for F7CMS, served by GitHub Pages at <https://f7cms.github.io/>.

- `schema/v1.json`: JSON Schema for `f7cms.config.json` (`schemaVersion: 1`). Templates reference it
  with `"$schema": "https://f7cms.github.io/schema/v1.json"`.
- `templates/<type>.json`: releases of a paid (private) template, read by F7CMS to offer template updates without
  asking its server (ADR 0003): `repo`, `versions` (newest first), `unversioned` (the release sites from before
  template versions were made from) and `changelog` (the template's `CHANGELOG.md`). Updated with every release.

# Changelog

Version = tag.

## Unreleased

- Changed (fsf wave + program file; AI-assisted by Claude Sonnet 5.5): the program file is `program.toml` (format fsp/1, hand-written: the program, the module ranges, the frontend); the frontend file takes the header fsf/1 (format, name, extends, title, style; the engine default applies). Removed, nothing reads them any more: `scaffold.toml`, `packaging/layout/`, `packaging/help.toml` (if present), the empty `catalog/settings.toml` (if present), `.github/workflows/windows.yml` (it ran the retired blueprint check) and `release.yml` (built from the removed scaffold; a new release workflow comes with `fs-ci package`, no tag before it). `check.yml` runs with the blueprint check off.

- The tool pin of the manifest (`[ci] release`) and the callers `check`, `windows` and `release` are raised from f99a18f2 to 69cdaed4; the generated packaging files carry the new manifest hash. No form or text changed. Written with AI help (Claude Sonnet 5.5).
- First version (G1, written with the help of Claude Sonnet 5.5): the 2D gallery as a zero-code description over the module picture: `forms/G1-tiles.toml` (block `tile-grid` over the pictures), texts en and de, interim `[[message]]` rows, blueprint. Not run against the real host yet.

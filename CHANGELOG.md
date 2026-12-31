# Changelog

Version = tag.

## Unreleased

- Changed (fsf wave; AI-assisted by Claude Sonnet 5.5): the frontend file takes the header fsf/1 (format, name, extends, title, style; no schema, kind, id or exec key; the engine default applies). The body is unchanged.

- The tool pin of the manifest (`[ci] release`) and the callers `check`, `windows` and `release` are raised from f99a18f2 to 69cdaed4; the generated packaging files carry the new manifest hash. No form or text changed. Written with AI help (Claude Sonnet 5.5).
- First version (G1, written with the help of Claude Sonnet 5.5): the 2D gallery as a zero-code description over the module picture: `forms/G1-tiles.toml` (block `tile-grid` over the pictures), texts en and de, interim `[[message]]` rows, blueprint. Not run against the real host yet.

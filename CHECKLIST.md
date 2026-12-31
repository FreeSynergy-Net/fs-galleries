# Checklist fs-galleries

The program is a description over `fs-module-picture` (rule 12): no code here, ever. Slice G1 = the 2D gallery (tiles), read only.

- [x] 2026-12-22 Run G1 with `fs-starter --description . --sample-data --picture FILE.png` and look at it (done: opens, a gallery of tiles with the host's generated sample rows; `navigation = "single"`, not `none`)
- [ ] The module picture declares the forms `rows` and `single-record` only; the block `tile-grid` takes the form `tiles@^1.1.0`: the module (or the host's shelf) must offer `tiles` for the kind Picture (owner: module picture, card at fs-module-picture)
- [ ] Sample data: the module picture ships its sample works as data (`picture.sample`); the host's shelf serves them (host 0.3.0, C5); then drop the `[sample]` seed here
- [ ] Until the files adapter / the host's `content()` path exists, works show without their image: say so on the page (empty-state text), never a placeholder drawn as if it were the image
- [ ] Open one picture large (the block `lightbox`, or a single-picture block `picture-view`: components, owner C14); the tile `activate` then opens it
- [ ] 3D: the viewer COMES FROM BEVY, wrapped as a component with extension points, never forked (CLAUDE.md 10); watch the wgpu line of Bevy against our Blinc UI; decide the component first, then a second frontend of this program for 3D and other kinds (user decision 21.12.2026)
- [ ] Other kinds beside pictures (drawings, textures, models): the module of each kind declares its `tiles` form; this program lists what the catalog offers
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys; delete them when the host reads the text objects of `texts/` (owner: forms)
- [ ] The program opens as the command `fs-galleries` (the starter reads `program.toml`)
- [ ] The program icon goes into the icon set by freedesktop name, never into this repo

Prepared with the help of an AI assistant (Claude).
- [ ] 3D kind `Model` (cut ideas/CUT-galleries-3d-viewer.md, advisor 4 answers 22.12.): a kind sheet, `Model extends MediaObject` (released, fs-types), served by the host; its OWN module repo (leaning `fs-module-model`, name from c7's family words, ask c7/Strategy first), created only when its first sheet exists. The `scene` block (C14) builds the `scene.model` node from the content reference; the engine loads it through content(); the runner binary `fs-scene-runner` is C8's (waits for the E3 transport contract); then the second frontend `galleries-3d` here
- [ ] 22.12. fs-module-model (own repo, first sheet `Model`; then the kind `Character` = Model + facet `rigged@1` + a repertoire of move NAMES with fallbacks through the data repo `fs-data-moves`; plan ideas/CUT-3d-games-and-makers.md, slice G2); waits for the sealed runner release and the Model sheet; the Character facets `rigged@1`/`spatial-places@1` names are checked by c7

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Later / parked (9)
- [ ] Build the 3D viewer as the second 3D program after fs-figures, named fs-galleries if it shows 2D and 3D too; collect the reference dossiers first.
- [ ] 01.01. Packaging/release: no release workflow and no windows gate now (the generated ones read the removed scaffold or ran the retired blueprint check): a release workflow comes with `fs-ci package` (the spec check wants program.toml as a plain file with the package's name and version); no tag before it exists. The legal-path gate for Windows comes with the data mode of the shared check.

# WorldBuilder experience schema

This Omega package defines the offline object table shared with [experience templates](https://github.com/WorldBuilderEngine/experience_template_library). The host owns storage and interns names, actions, assets and strings. No network or allocator is required.

Run the five comparison tests with `omega build --compare-tests build.omg`. The package name is `experience_schema`.

* [world.omg](world.omg) defines objects, one-based parent and boot slots, and deterministic event edges. Parents precede children and share their coordinate space. Nonzero names are unique per table. World coordinates are thousandths of a unit with positive Y up. Screen rectangles start at the upper left in logical pixels, with positive Y down.
* [properties.omg](properties.omg) assigns contiguous zero-based field slots. Tags 0–16 keep their compiled layout meanings. Scalar words hold raw bits, including narrow signed values. Collections reference externally owned spans. Callers must check pool bounds before reading them.
* [assets.omg](assets.omg) trims ASCII whitespace from optional `bundle:path` references and maps interned identifiers to bounded byte ranges. Paths are names only. Hosts must enforce filesystem policy independently.
* [scene.omg](scene.omg) encodes a single object table. Use the returned byte count, or discard the destination on zero. Decode into scratch and publish only the prefix reported by `Decoded::Ready`.

## Scene format 1

The version and object count precede the rows. Each row stores name, parent slot, content tag, payload, flags, X, Y, width and height. Omega compact binary encodes unsigned values and signed coordinates. Flag bit 0 indicates visibility and bit 1 selects screen coordinates. Tags 1–5 mean orthographic camera scale, sprite asset, label text, hotspot action and panel color respectively. Unknown tags, invalid flags, malformed sizes and trailing bytes fail decoding. Property pools, state machines and asset data travel separately.

## Migration boundary

The [legacy crate](https://github.com/WorldBuilderEngine/experience_schema/tree/a226f68313648ce125f4e45e010199c7f5e8ace4) remains available for existing Cargo consumers. This is a breaking package change. The offline table does not read the old Prost/JSON envelope or implement hosted publisher metadata, proof annotations, API dispatch catalogs, cursor sets or 3D cameras. The player still builds its own scenes. An importer would need to supply the referenced tables.

The [published fixture](fixtures/published_experience_contract/v1) and [browse examples](examples/anonymous_browse_play_v1) retain their historical wire shapes. CI checks fixture consistency. The former Cargo publication, cross-service normalization and live route checks are retired. Run the Omega comparisons locally.

# Game demo asset coverage

The marketplace now covers the asset classes needed for a small gameplay demo without bundling
third-party content. Provider skills download files and return attribution-aware
`AssetDescriptor` values; engine and DCC skills remain responsible for import.

| Demo need | Marketplace coverage | Notes |
| --- | --- | --- |
| Props, environments, characters | Kenney, Quaternius, Poly Haven, Objaverse, Sketchfab, Poly Pizza | Prefer CC0 providers for the fastest demo path. Poly Pizza is experimental and requires an API key. |
| PBR materials and HDRIs | Poly Haven, ambientCG | Both offer CC0 content. |
| Animated character packs | Quaternius, Kenney, OpenGame Game Character Database | Pack contents vary; inspect before download. OpenGame allows shipping and promoting your own game, but prohibits redistributing the asset files or bundling them into packs, libraries, templates, or tools; keep acquisition project-local. |
| HUD and inventory icons | Game Icons | CC BY 3.0; retain the returned author credit. |
| UI fonts | Google Fonts | The downloaded family license is saved beside the font. |
| Music and sound effects | Mixkit | Accept only items explicitly marked with the Free License. |
| Cutscenes and background video | Pexels Video, Mixkit | Pexels needs an API key. |
| Import and format fixtures | Khronos glTF Sample Assets | Intended for pipeline validation, not final art direction. |
| Engine extensions | Godot Asset Store, Blender Extensions | Add-ons are code; review their own license and trust before installation. |
| City PCG vectors | OpenStreetMap City, Overture City | Bounded GeoJSON for roads, buildings, land cover, water, and infrastructure. |

## Demo smoke path

1. Install `dcc-asset-kenney`, `dcc-asset-quaternius`, `dcc-asset-polyhaven`,
   `dcc-asset-game-icons`, `dcc-asset-google-fonts`, and `dcc-asset-mixkit-free-media`.
2. Search before downloading, and keep the selected result's source and license fields.
3. Download one environment pack, one animated character pack, one material or HDRI, one icon,
   one font, and one sound effect.
4. Validate every returned `AssetDescriptor`, then hand it to the target DCC or engine importer.
5. Export a credits file from the descriptors before sharing the demo.

`dcc-asset-kenney` is installable directly for Godot, Unreal, and Unity because
its provider contract is engine-neutral. It only searches, downloads, and
returns a validated descriptor; engine import remains owned by the selected
adapter. Do not create an engine-specific asset-download Skill for this path.

The currently pinned Poly Pizza provider normalizes recognized CC-BY licenses
to CC-BY-4.0. Verify each model's license at its source and correct any
exported credits before use; the descriptor alone may not preserve the source
license version. Check the catalog's source pin when evaluating an update.

## Sources intentionally not automated

- [Freesound](https://freesound.org/docs/api/terms_of_use.html): free API access is limited to
  non-commercial use, so it is not a safe default marketplace provider.
- [OpenGameArt](https://opengameart.org/content/faq): individual assets use different licenses;
  some impose attribution, share-alike, GPL, or DRM constraints. A future provider needs strict
  per-item filtering and cannot label the whole catalog simply as free.
- Mixamo: no supported public download API was found. Keep it as a user-driven workflow unless an
  official automation contract becomes available.
- OpenGame Game Character Database: public read-only metadata discovery is supported by
  `dcc-asset-opengame-characters`, and its [license](https://github.com/opengamehq/game-character-database/blob/main/LICENSE.md)
  permits shipping and promoting your own game (including commercial or browser games, plus that
  game's videos, screenshots, and store pages), while prohibiting redistribution of the files or
  catalog data themselves and any inclusion in asset packs, libraries, templates, starter kits,
  plugins, tools, or datasets. Keep acquired files project-local to the user's game, and use
  independently authored or redistributable fixtures for this repository's public demo clips or
  package assets.

This list is deliberately policy-based: a resource being free to download is not enough. A new
provider must expose a stable machine interface and enough license data to build a valid descriptor.

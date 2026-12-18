# Project+ developer glossary

One name per concept in new code, comments and docs. The project-wide rules are in
`agents/extension-team/shared/NAMING_AND_CONCEPTS.md` (QPSC monorepo); this file adds the terms
specific to this extension and lists the names that must not change. Everything below was read
from the code; when the code changes, change this file in the same commit. Design and behavior
are in `docs/developer-guide.md`.

## Terms

| Concept | Use | Where |
|---|---|---|
| Row | a value in the tree: a group (`GroupRow`) or an image (`ImageRow`) | `model/Row` |
| Entry info | an immutable snapshot of what the tree needs from one project entry, taken off the JavaFX thread | `model/EntryInfo` |
| Grouping key / level | one metadata key or built-in field the tree groups by; the levels are ordered, outermost first | `model/GroupingKey`, `model/GroupingSpec` |
| Field | a metadata key or built-in field shown under an image's name | `model/DisplayProfile` |
| Profile | a named display setup: grouping levels, expansion, fields, thumbnail size, indicator style | `model/DisplayProfile`, `model/ProfileStore` |
| Indicator | the edge or badge on a thumbnail that says what an image's saved data holds | `ui/EntryTreeCell`, `ui/Hatch`, `ui/Bumps`, `ui/IndicatorLegendDialog` |
| Object presence | counts per object type in an image's saved data, read from QuPath's `summary.json` | `core/ObjectPresence`, `core/SummaryReader` |
| Name rule / rule set | one rule that shortens displayed names (hide a prefix, hide text, hide the extension, keep pieces); the project's ordered rules | `model/names/NameRule`, `model/names/NameRuleSet` |
| Short name / full name | the name after the rules / the entry's real name; rules never rename an image | `model/names/ShortName` |
| Kept rule | a stored rule this build cannot read; it is kept and written back unchanged | `model/names/KeptRule` |
| Checkbox mode / bulk job | ticking several images and running one of three jobs: remove entries, clear saved data, export GeoJSON | `ui/BulkCommands`, `core/BulkJobs` |
| Export manifest | the provenance record a GeoJSON export writes beside its files | `core/ExportManifest` |
| Live / saved source | whether an exported image came from the viewer with unsaved changes (`live-unsaved`) or from its saved data (`saved`) | `ExportManifest.SOURCE_*` |

## Look-alikes that stay separate

| Pair | Difference |
|---|---|
| grouping key / field | both name a metadata key or built-in field; a grouping key builds the tree, a field is only shown |
| profile (per user) / project profile key | profiles live in the user's `profiles.json`; a project stores only the name of the profile last used with it |
| remove entry / clear saved data / move file to trash | three different deletions with their own confirmations; never merge their code paths |

## Never change

Contracts with saved preferences, files on users' disks, and keys inside users' projects. Add
to them; do not rename or remove.

- **Preference keys** in `preferences/ProjectTabPlusPreferences` with the prefix
  `projecttabplus.`: `hideBuiltInProjectTab`, `useCustomHighlightColor`,
  `currentImageHighlightColor`, `selectTabOnStartup`, `clearerToggleButtons`, `lastProfile`,
  `export.folder`, `export.compress`, `export.prettyPrint`, `export.excludeMeasurements`.
  `projectThumbnailSize` is QuPath's own key and is read on purpose.
- **Project metadata keys**: `_PROJECT_TAB_PLUS_PROFILE`, `_PROJECT_TAB_PLUS_NAME_RULES`
  (`ProjectTabPlusPane`), and QuPath's `_SORT_KEY`, which is read to follow the built-in tab's
  sort.
- **Profiles file** `<QuPath user dir>/project-tab-plus/profiles.json` (`ProfileStore`):
  `version`, `profiles`, and per profile `name`, `grouping`, `expandOnLoad`, `fields`,
  `thumbnailSize`, `indicators`. The stored values are the `ExpandOnLoad` tokens and the
  constant names of `ThumbnailSize` and `IndicatorStyle`. The profile name `Default` is
  reserved.
- **Name rules JSON** (`NameRulesJson`, stored under the project key above and pasted between
  projects): `version`, `enabled`, `rules`; per rule `kind`, `on`, and by kind `text`,
  `ignoreCase`, `double`, `separator`, `keep`, `pieces`, `last`, `later`. The kinds are
  `prefix`, `hideText`, `hideExtension`, `keepPieces`. An unknown kind is kept, not dropped.
- **Export manifest** `export-manifest.json`: `qupathVersion`, `extensionVersion`, `timestamp`,
  `folder`, `compress`, `prettyPrint`, `excludeMeasurements`, `masked`, `files`; per file
  `entryId`, `fileName`, `imageName`, `source`, `objectCount`; the source values `saved` and
  `live-unsaved`. Exported files are `.geojson`, named by `core/ExportNaming`.
- **CSS style class** `project-tab-plus` and the `.ptp-` class prefix, which the bundled
  stylesheets select on.

There is no scripting API class and no measurement is written.

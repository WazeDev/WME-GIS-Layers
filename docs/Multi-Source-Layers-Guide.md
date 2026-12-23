# Guide: Multi-Source Layers

> **Status:** Beta. Included in `WME-GIS-Layers.js`.

A **layer** is one checkbox in the GIS Layers tab. Until now, one sheet row was one layer. With multi-source layers, several rows that share the same `id` become one checkbox that can draw several data feeds ("sources"), each with its own URL, filter, style, and zoom range.

Typical uses:

- One toggle for parcels from one service plus address points from another.
- Two layers from the same service, such as civic addresses and parcels (different layer numbers).
- The same roads from one service, split by class with different colors (same `url`, different `where` and `style`).

---

## Quick Example

| Row | `id`          | `name`              | `url`                       | `where`           | `style` | `visibleAtZoom` |
| --- | ------------- | ------------------- | --------------------------- | ----------------- | ------- | --------------- |
| 1   | `us-ca-roads` | `California Roads`  | `.../Roads/FeatureServer/0` | `CLASS = 'Major'` | `roads` | 14              |
| 2   | `us-ca-roads` | `California Roads`  | `.../Roads/FeatureServer/0` | `CLASS = 'Local'` | `roads` | 16              |

Result: one checkbox, `California Roads`. It fetches two sources. Major roads show from zoom 14 and local roads from zoom 16.

---

## The Rules at a Glance

1. Rows with the same `id` belong to the same checkbox. Rows with a new `id` start a new layer.
2. The **first row** for an `id` that is enabled, allowed for the user, and in the loaded subdivision decides the layer-level fields. Every later row only adds a source.
3. Each row contributes **source fields**: its own URL, filter, labels, style, and zoom settings.
4. A row with `enabled` other than `1` is **dropped on its own**. The rest of the layer is unaffected.
5. Permissions (`restrictTo`) are checked **per row**. A row the user can't access is skipped.
6. The checkbox color shows the **status** of the layer: green, amber, or red. Map colors come from each source's **style**.

---

## 1. The First Row

The first enabled row (as defined in rule 2) sets the **layer-level** fields. These belong to the checkbox as a whole:

| Field              | Where it comes from             | Notes                                                                   |
| ------------------ | ------------------------------- | ----------------------------------------------------------------------- |
| `id`               | Must match on every row         | The checkbox key. Settings, saved visibility, and groups use it.        |
| `name`             | First enabled row               | Shown in the UI.                                                        |
| `country`, `subL1` | First enabled row               | Decides which region the layer appears in.                              |
| `subL2`            | First enabled row               | Used to check whether the layer is in the current view.                 |
| `enabled`          | Per row                         | A row with `enabled` other than `1` is dropped. Only its source is lost. |
| `restrictTo`       | First enabled row that passes   | See [Permissions](#2-permissions).                                      |
| `oneTimeAlert`     | First enabled row               | Shown once when the layer is enabled.                                   |

Source fields are different: each row keeps its own copy of these, so they can differ between rows:

`url`, `where`, `labelFields`, `processLabel`, `style`, `visibleAtZoom`, `labelsVisibleAtZoom`

Platform (`ArcGIS`, `SocrataV2`, `SocrataV3`, `Other`) and `hostname` are also detected per row from its URL.

**Keep these the same on every row with one `id`:**

- `country` and `subL1`. The layer is placed in the subdivision of its first row. Mixing subdivisions under one `id` is not supported: a row for another subdivision joins the existing layer and shows under that layer's checkbox.
- `subL2`. Only the first enabled row's value is used when deciding whether the layer is in view.

**Retiring a source.** Set that row's `enabled` to something other than `1`. The other sources keep working, and the name still comes from the first remaining enabled row.

**Duplicate feeds are skipped.** If two rows have the same `url`, `where`, `style`, and `labelFields`, only the first is kept.

**Order matters.** The first enabled row sets the layer's name and settings. Put the row you want as the name first.

---

## 2. Permissions

`restrictTo` is checked on each row, as in a normal layer (see [How-to-add-new-layers](How-to-add-new-layers.md#restrictto-optional)).

- A row the user is **not** allowed to see is **skipped**. Its source is never fetched.
- The layer appears if **at least one** of its rows is allowed.
- The layer's `restrictTo` is taken from the **first allowed row**.

**Example:** `id = us-ca-parcels`

| Row | `restrictTo` | A rank 3 user sees | A rank 5 user (not an AM) sees |
| --- | ------------ | ------------------ | ------------------ |
| 1   | `R5+AM`      | Row 1 skipped      | Row 1 skipped         |
| 2   | (blank)      | Row 2 used         | Row 2 used         |

The rank 3 user and the rank 5 non-AM user each get a one-source layer with row 2's data. A rank 5 area manager gets both sources, because `R5+AM` also requires area manager status.

If no row is allowed, the layer is not shown at all.

---

## 3. Zoom and Offset

Zoom is set per row, so each source has its own range:

- **Layer visibility:** the layer is available when the map zoom meets **any** source's `visibleAtZoom`.
- **Source fetching:** each source is fetched only when the map zoom meets **its own** `visibleAtZoom`.
- **Labels:** each source uses its own `labelsVisibleAtZoom`.
- **Clearing:** if a source falls outside its zoom range while the layer stays on, that source's features are removed from the map. Other sources are not affected.

The **zoom slider** and the **offset** in the layer's settings are per-layer overrides. They apply to **all** sources of the layer, replacing each row's `visibleAtZoom`.

---

## 4. Colors

There are two kinds of color. Keep them separate:

### Checkbox label color (status)

The checkbox label color reports how the layer's most recent fetch went. It is decided per source, then rolled up to the layer.

| Color | Meaning |
| ----- | ------- |
| Default | Fetched, with no features and no failures. Also the color before the first fetch. |
| **Green** (`#00a009`) | Every source succeeded, and at least one returned features. |
| **Amber** (`#e08a00`) | Some sources failed and at least one succeeded. The layer still draws its working sources. |
| **Red** | Every source failed. |

The tooltip lists each failed source, for example `Source 2 (county.example.gov): HTTP 503`.

Rules:

- **Amber, not red, when one source fails.** One dead county server turns the checkbox amber, and the other sources keep drawing. Red means nothing for that layer is working.
- **Colors are reset at the start of each fetch** for the layers being fetched. A label shows the result of the latest fetch only.
- Errors that count as failures: HTTP errors, API errors, JSON parse errors, network errors, timeouts, and a missing Socrata App Token.
- The console log names the failing layer and source URL.

### Feature color (style)

Each source draws with its own `style`:

- A preset name from `LAYER_STYLES`, such as `parcels`, `points`, `cities`, or `forests_parks`.
- A JSON style definition for custom looks. See [Style-guide](Style-guide.md).
- `roads` draws the source on the road layer.

Two sources in one layer can look different. For example, major roads can be red and local roads gray, both under the same checkbox.

---

## 5. Lifecycle

| Action | What happens |
| ------ | ------------ |
| Turn the layer on | Each allowed source is fetched and drawn in its style. |
| Pan or zoom | Each source is refetched when in range. Sources out of range are cleared. |
| Refresh one source | Only that source's features are replaced. Others stay drawn. |
| Turn the layer off | All sources of the layer are cleared. |
| Reload the page | Saved visibility, zoom override, offset, and layer groups still apply to the layer `id`. |

---

## 6. Troubleshooting

| Symptom | Likely cause |
| ------- | ------------ |
| Layer missing | Every row with this `id` is disabled (`enabled` not `1`), restricted for this user, or in a different subdivision from the first enabled row. |
| One source never draws | Its zoom is above the current zoom, its `url` is blank, or it is restricted. |
| Checkbox amber | Some sources failed. Hover for the failing source and its error. |
| Checkbox red | Every source failed. Hover for the errors, then check the console. |
| Source draws in the wrong style | The row's `style` is blank or misspelled. Blank falls back to the default style. |
| Layer shows only one source's data | The other rows are duplicates (same `url`, `where`, `style`, `labelFields`), so they were skipped. Or they are restricted for this user. |
| Two sources show the same point twice, each with a label | Expected. Points are de-duplicated within each source only. |

---

## 7. Limits

- All rows for one `id` should be in the same country, subdivision, and `subL2`. `subL2` is layer-level, so a statewide source and a county source in one layer share one "in view" check. See [Keep these the same](#1-the-first-row).
- Name, `oneTimeAlert`, `restrictTo` (fallback), `subL2`, and `country`/`subL1` come from the first enabled, allowed row only. "Allowed" is per user, so different users can get different names.
- The zoom slider and offset apply to every source.
- Points are de-duplicated within each source only. Features from different sources at the same spot are both drawn.
- User-selectable filters are not yet supported. Phase 2 will offer sheet-defined presets only. Free text is not planned for now.

---

## Checklist for Adding a Multi-Source Layer

- [ ] Every row has the same `id`, `country`, and `subL1`.
- [ ] The first enabled row has the `name` you want shown.
- [ ] Each row has `enabled` = `1` (or it is dropped on its own).
- [ ] Each row has its own `url`, and a `where` if it filters.
- [ ] Each row has a `style` (or leave blank for the default).
- [ ] Each row has a `visibleAtZoom` that suits it.
- [ ] Each row's `restrictTo` is set as intended. A restricted row is skipped.
- [ ] Each source's URL returns GIS data when opened.
- [ ] Turn the layer on and expect green. Break one URL and expect amber. Break all of them and expect red.

# Guide: Multi-Source Layers

> **Status:** Experimental. This describes the test copy `WME-GIS-Layers-multisource.user.js`. It has been syntax-checked but not yet tested in WME.

A **layer** is one checkbox in the GIS Layers tab. Until now, one sheet row was one layer. With multi-source layers, several rows that share the same `id` become one checkbox that can draw several data feeds ("sources"), each with its own URL, filter, style, and zoom range.

Typical uses:

- One toggle for parcels from one service plus address points from another.
- The same roads from one service, split by class with different colors (same `url`, different `where` and `style`).

---

## Quick Example

| Row | `id`          | `name`              | `url`                     | `where`            | `style`   | `visibleAtZoom` |
| --- | ------------- | ------------------- | ------------------------- | ------------------ | --------- | --------------- |
| 1   | `us-ca-roads` | `California Roads`  | `.../Roads/FeatureServer/0` | `CLASS = 'Major'`  | `roads`   | 14              |
| 2   | `us-ca-roads` | `California Roads`  | `.../Roads/FeatureServer/0` | `CLASS = 'Local'`  | `roads`   | 16              |

Result: one checkbox, `California Roads`. It fetches two sources. Major roads show from zoom 14 and local roads from zoom 16.

---

## The Rules at a Glance

1. Rows with the same `id` belong to the same checkbox. Rows with a new `id` start a new layer.
2. The **first row** for an `id` decides the layer-level fields. Every later row only adds a source.
3. Each row contributes **source fields**: its own URL, filter, labels, style, and zoom settings.
4. Permissions (`restrictTo`) are checked **per row**. A row the user can't access is skipped.
5. Checkbox color shows the **status** of the layer. Map colors come from each source's **style**.

---

## 1. The First Row

The first row sets the **layer-level** fields. These belong to the checkbox as a whole:

| Field           | Where it comes from            | Notes                                                                 |
| --------------- | ------------------------------ | --------------------------------------------------------------------- |
| `id`            | Must match on every row        | The checkbox key. Settings, saved visibility, and groups use it.     |
| `name`          | First row                      | Shown in the UI.                                                      |
| `country`, `subL1` | First row                   | Decides which region the layer appears in.                            |
| `subL2`         | First row                      | Used to check whether the layer is in the current view.               |
| `enabled`       | Per row, first one that passes | Rows with `enabled` other than `1` are skipped.                       |
| `restrictTo`    | First row that passes          | See [Permissions](#2-permissions).                                    |
| `oneTimeAlert`  | First row                      | Shown once when the layer is enabled.                                 |

Source fields are different: each row keeps its own copy of these, so they can differ between rows:

`url`, `where`, `labelFields`, `processLabel`, `style`, `visibleAtZoom`, `labelsVisibleAtZoom`

Platform (`ArcGIS`, `SocrataV2`, `SocrataV3`, `Other`) and `hostname` are also detected per row from its URL.

**Keep these the same on every row with one `id`:**

- `country` and `subL1`. The layer is placed by its first row, so a row for another subdivision is not shown in its own place.
- `subL2`. Only the first row's value is used when deciding whether the layer is in view.

**Duplicate feeds are skipped.** If two rows have the same `url`, `where`, `style`, and `labelFields`, only the first is kept.

**Order matters.** Put the row you want as the layer's name and settings first.

---

## 2. Permissions

`restrictTo` is checked on each row, as in a normal layer (see [How-to-add-new-layers](How-to-add-new-layers.md#restrictto-optional)).

- A row the user is **not** allowed to see is **skipped**. Its source is never fetched.
- The layer appears if **at least one** of its rows is allowed.
- The layer's `restrictTo` is taken from the **first allowed row**.

**Example:** `id = us-ca-parcels`

| Row | `restrictTo` | A rank 3 user sees | A rank 5 user sees |
| --- | ------------ | ------------------ | ------------------ |
| 1   | `R5+AM`      | Row 1 skipped      | Row 1 used         |
| 2   | (blank)      | Row 2 used         | Row 2 used         |

The rank 3 user gets a one-source layer with row 2's data. The rank 5 user gets both sources.

If no row is allowed, the layer is not shown at all.

---

## 3. Zoom

Zoom is set per row, so each source has its own range:

- **Layer visibility:** the layer is available when the map zoom meets **any** source's `visibleAtZoom`.
- **Source fetching:** each source is fetched only when the map zoom meets **its own** `visibleAtZoom`.
- **Labels:** each source uses its own `labelsVisibleAtZoom`.
- **Clearing:** if a source falls outside its zoom range while the layer stays on, that source's features are removed from the map. Other sources are not affected.

The **zoom slider** in the layer's settings is a per-layer override. It applies to **all** sources of the layer, replacing each row's `visibleAtZoom`.

---

## 4. Colors

There are two kinds of color. Keep them separate:

### Checkbox label color (status)

The checkbox label color reports how the layer's fetch went.

| Color | Meaning |
| ----- | ------- |
| Default | No fetch has set a color yet. |
| **Green** (`#00a009`) | At least one source returned features. |
| **Red** | At least one source failed. The tooltip shows the error. |

Colors are **not reset** between fetches. A label keeps its last color until a later fetch of that layer sets a different one. So a layer that returned features and then returned none stays green.

Rules for mixed results:

- **Red wins.** If one source fails and another succeeds, the label is red after that fetch completes.
- Errors that set red include HTTP errors, API errors, JSON parse errors, network errors, timeouts, and a missing Socrata App Token.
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
| Reload the page | Saved visibility, zoom override, and layer groups still apply to the layer `id`. |

---

## 6. Troubleshooting

| Symptom | Likely cause |
| ------- | ------------ |
| Layer missing | Every row with this `id` is disabled (`enabled` not `1`), restricted for this user, or in a different subdivision from the first row. |
| One source never draws | Its zoom is above the current zoom, its `url` is blank, or it is restricted. |
| Checkbox red | Check the tooltip, then the console. It names the failing source URL. |
| Source draws in the wrong style | The row's `style` is blank or misspelled. Blank falls back to the default style. |
| Layer shows only one source's data | The other rows are duplicates (same `url`, `where`, `style`, `labelFields`), so they were skipped. Or they are restricted for this user. |

---

## 7. Limits

- All rows for one `id` should be in the same country and subdivision.
- Name, `enabled`, `restrictTo`, `oneTimeAlert`, and `subL2` come from the first row only.
- The zoom slider overrides `visibleAtZoom` for every source.
- User-selectable filters are not yet supported. They are planned as phase 2. See [Multi-Source-Layers-Proposal](Multi-Source-Layers-Proposal.md).

---

## Checklist for Adding a Multi-Source Layer

- [ ] Every row has the same `id`, `country`, and `subL1`.
- [ ] The first row has the `name` you want shown.
- [ ] Every row has `enabled` = `1` (or it is skipped).
- [ ] Each row has its own `url`, and a `where` if it filters.
- [ ] Each row has a `style` (or leave blank for the default).
- [ ] Each row has a `visibleAtZoom` that suits it.
- [ ] Each row's `restrictTo` is set as intended. A restricted row is skipped.
- [ ] Each source's URL returns GIS data when opened.
- [ ] Turn the layer on and check for green, then break one URL to confirm red.

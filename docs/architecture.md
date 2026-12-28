# Architecture

The whole app is one file, `index.html` (HTML + CSS + vanilla JS), plus the droid photos in `images/droids/`. No build, no dependencies, no framework. It runs by opening the file or through GitHub Pages.

## Layout

```
index.html
├── <style>        theme variables, tabs, inputs, result box, tables, credits
├── <main>
│   ├── topbar     link to the Rebirth Calculator, theme toggle
│   ├── tabs       Standard | Scourge | Credits
│   ├── #panel-standard
│   ├── #panel-scourge
│   └── #panel-credits
└── <script>
    ├── RECIPES            shared data (single source of truth)
    ├── shared logic       searchKey, normalize, countOf, recipeAccepts, highlightMask, readSlots, setResult, renderRows
    ├── droid picker       searchDroids, addPicker (used by the 6 component fields)
    ├── theme              dark/light toggle
    ├── tabs               show/hide panels
    ├── Standard tab       renderStandard
    └── Variant tab        TIERS, resolveVariant, explainVariant, renderScourge
```

## Single source of truth: `RECIPES`

```js
{ name: "WHL-EX", rarity: "Rare", type: "Worker", components: ["ARG", "MOUSE", "MOUSE"] }
```

Both tabs use the same recipes; the Variant tab only adds the variant of each slot. So there is no second recipe list. The Variant tab reuses `RECIPES` and adds a variant layer on top.

`ALL_COMPONENTS` is derived from `RECIPES` (unique, sorted). It feeds the droid picker and input validation, so adding a recipe automatically adds its components.

`COMPONENT_INFO` holds the rarity and type of each component, shown in the picker.

## Droid picker

`addPicker(input, names, id)` gives a field its own list, following the ARIA combobox pattern: focus stays in the field, arrows move, Enter picks, Escape closes. It replaced the native `<datalist>`, which each browser draws differently and which works badly on phones. It is the same component used by the [Rebirth Calculator](https://github.com/story-games/droid-tycoon-rebirth-calculator); keep both in step.

## Droid photos

`photo(name)` returns the `<img>` of a droid. The file name is the droid name in lowercase, with hyphens instead of spaces: B1 HEAVY is `images/droids/b1-heavy.webp` (128×128). `zoomPhoto(name)` wraps it in a button that opens the photo viewer (`<dialog>`), which downloads the larger file from `images/droids-large/` only then. In the picker a click on the photo still picks the droid. The same files are used by the Rebirth Calculator, which documents their source.

## Shared logic

| Function | Responsibility |
|---|---|
| `searchKey(text)` | Uppercase letters and digits only, used to compare names. `"Bal-Core"` → `"BALCORE"`. |
| `normalize(v)` | The component's official name, ignoring case, spaces and hyphens. `" b1  heavy"` → `"B1 HEAVY"`. |
| `countOf(list)` | Turn a list into a count map. `["ARG","ARG"]` → `{ ARG: 2 }`. |
| `recipeAccepts(recipe, selected)` | True if the recipe contains **at least** the selected components, counting duplicates. |
| `highlightMask(recipe, selected)` | Which recipe cells to highlight. Each selected component consumes one matching cell, so `ARG` highlights only one of two `ARG` cells. |
| `readSlots(inputs)` | Read and normalize inputs; mark unknown components as `invalid` (red border). |
| `setResult(el, …)` | Fill the result box (label, value, note, photo of the droid) and set its color class. |
| `renderRows(tbody, recipes, selected, slotVariants?)` | Render the recipe table. `slotVariants` is the optional list of variants of each slot, which the Variant tab uses to show the cheapest Scourge layout. |
| `variantTag(v)`, `rarityTag(r)` | A variant or a rarity as a colored tag. Same colors as the Rebirth Calculator; keep both in step. |

## Rendering flow

Both tabs follow the same cycle on every `input`/`change` event:

1. Read the slots (`readSlots`).
2. Filter `RECIPES` with `recipeAccepts`.
3. Decide the result state and call `setResult`.
4. Re-render the table with the matches (or all recipes when nothing is selected).

There is no state object; the DOM inputs are the state. Each render recomputes everything from scratch, which is trivial for 28 recipes.

## Theme

Dark is the default: its colors live in `:root`, and `:root[data-theme="light"]` overrides them. The toggle sets `data-theme` on `<html>` and saves the choice in `localStorage` (`theme`). A small script in `<head>` applies it before the first paint, so there is no flash. New colors must be variables defined for both themes.

## Result states (CSS classes)

| Class | Color | Meaning |
|---|---|---|
| _(none)_ | neutral | Waiting for input / partial match. |
| `match` | green | A valid fusion result. |
| `random` | red | Combination not in any recipe → random result in-game. |
| `fail` | red | Variant tab: a Scourge was in the input but another variant won. |

## Adding a recipe

Add one object to `RECIPES`. Both tabs, the picker and validation pick it up automatically. If it uses a new component, add that component to `COMPONENT_INFO` too. Every new droid also needs its photo in `images/droids/` and `images/droids-large/`.

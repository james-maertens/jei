# Multiblock structures

JEI can show how to build a multiblock: a 3D preview, one layer at a time if you want, and the blocks it needs. JEI knows no multiblocks itself. Each mod describes its own in a JSON asset.

| Great Hall · 256 × 64 × 256 | Layer 1 · 256 × 256 |
|---|---|
| ![Great Hall with the simplified label](images/large-hall.png) | ![The full floor on layer one](images/large-floor.png) |

The hall has **194,312 blocks**. The overview merges nearby blocks to fit Marrow's 100,000-block scene limit. Click **All layers** to see the floor at full detail. The material totals stay the same. [See the rendering code and test cases below](#large-structures).

## Using it

- Press `R` or `U` on the controller, or `U` on any block of the structure.
- If the controller also has a crafting recipe, select **Multiblock Structure** in the top row of tabs.
- Drag with the left button to rotate, drag with the right button to pan, and scroll over the preview to zoom. Dragging stops the automatic rotation.
- Click the layer button to advance, right-click to go back, or scroll over the button. Hold Shift to jump ten layers. Stepping past the top returns to the overview.
- The blocks below the preview are normal JEI slots: hover, click, `R` and `U` all work.

## Reading a layer

The Primitive Blast Furnace needs **32 firebricks and one controller**. Build two hollow rings, replace the front middle brick of the third ring with the controller, then cover the top with nine bricks.

![The same furnace built in the world](images/multiblock-world.png)

![The four layers of the furnace, bottom to top](images/multiblock-layers.png)

Here is how the third layer maps to the JSON. The first string is the north edge. Its middle character puts the controller at `(x=1, y=2, z=0)` in zero-based coordinates.

```text
             west → east
north   B C B    "BCB"   C = controller
        B   B    "B B"   leave the centre empty
south   B B B    "BBB"   B = firebricks
```

## Adding structures

Ship one UTF-8 JSON asset at `marrow:jei/multiblocks/<namespace>`, where `<namespace>` is a namespace with at least one item in the JEI list:

```json
{"multiblocks":[{
  "id": "gtceu:primitive_blast_furnace",
  "title": "Primitive Blast Furnace",
  "controller": "gtceu:primitive_blast_furnace",
  "key": {
    "B": "gtceu:firebricks",
    "C": "gtceu:primitive_blast_furnace[facing=north,lit=false]"
  },
  "layers": [
    ["BBB", "B B", "BBB"],
    ["BBB", "B B", "BBB"],
    ["BCB", "B B", "BBB"],
    ["BBB", "BBB", "BBB"]
  ]
}]}
```

| Field | Meaning |
|---|---|
| `id` | Unique ID. A second structure with the same ID is ignored. |
| `title` | Name on the page. Defaults to `id`. |
| `controller` | Item whose `R` lookup opens the page. |
| `key` | One character to one block state. Properties in `[...]` only affect the preview. |
| `layers` | Bottom to top. Rows run north to south, characters west to east. A space is empty. |

Use single-byte ASCII symbols and rectangular layers of equal size. The preview starts on the north side. The loader accepts up to **256 blocks per edge**, **1,000,000 occupied positions per structure**, **1,024 structures** across the catalog and **64 MiB per namespace asset**. Empty spaces count toward dimensions and file size only.

A structure only describes the building. The recipes the multiblock runs are an ordinary category, with the controller as its catalyst in `marrow:jei/category_meta/<namespace>`. `U` on the controller then shows both:

![Recipes of the Primitive Blast Furnace](images/multiblock-recipes.png)

In the mod's Blood pack builder, register the JSON string before finishing the pack:

```blood
clot.add_asset("marrow:jei/multiblocks/gtceu", json)
```

## How it works

1. **Load.** After recipes and category metadata, `jei_load_multiblock_assets` reads the asset of every namespace in the catalog.
2. **Index.** Each structure becomes one entry in the `jei:multiblock` category with its blocks as ingredients, so `U` needs no special code. It has no outputs, so recipe trees and bookmark totals never treat building a structure as a way to craft its controller. `R` on the controller goes through `jmb_find_recipe` instead. The category exists only when a structure loaded.
3. **Upload.** `jmb_prepare_scenes` runs before the HUD is drawn. It sends the blocks of the chosen layer to the GPU once, again when the layer changes, and frees them when the page closes.
4. **Draw.** `jmb_draw_card` draws the page and places the scene with `marrow.Ui.block_scene`. Drags, zooms and layer clicks come back as `JeiGuiSdkAction` values like every other JEI click.

```mermaid
flowchart LR
    A[JSON layers] --> B[Occupied cells]
    B --> C[Count by item]
    C --> D[Uses and material slots]
    B --> E{Selected view}
    E -->|All| F[Fit scene budget]
    E -->|One layer| G[Exact slice]
    F --> H[Retained GPU scene]
    G --> H
    H --> I[JEI preview]
```

| Follow the code | What to look for |
|---|---|
| [Parser](../multiblock.blood#L187) → [material counts](../multiblock.blood#L260) | Each symbol is resolved once. States of the same item share a count. |
| [Registration](../multiblock.blood#L288) → [controller lookup](../multiblock.blood#L405) | A custom recipe has an empty output list. The controller lookup adds it to R results. |
| [HUD hook](../hooks.blood#L9015) → [scene preparation](../multiblock.blood#L562) | The first frame identifies the visible recipe. The next uploads its scene. |
| [Camera actions](../multiblock.blood#L593) → [card drawing](../multiblock.blood#L681) | A new angle, pan or zoom reuses the uploaded blocks. |

## Large structures

These are cropped screenshots from Minecraft 26.4.1. The four large examples are test structures, separate from the playable furnace.

| Giant Stargate · 63 × 66 × 11 | Reactor Complex · 101 × 50 × 101 |
|---|---|
| ![Tall purple ring and base](images/large-gate.png) | ![Reactor with eight towers and a three-row material list](images/large-reactor.png) |

![Hollow cube, 128 blocks per edge](images/large-cube.png)

The hollow cube has `128³ − 126³ = 96,776` blocks. It fits in one scene. The Great Hall at the top exceeds that budget. [The uploader](../multiblock.blood#L530) first skips cells surrounded on all six sides. If necessary, [the scene builder](../multiblock.blood#L480) keeps the first eligible block in each 2 × 2 × 2 region, then tries larger regions until the scene fits:

```blood
while blocks.len() > marrow.BLOCK_SCENE_MAX_BLOCKS {
    detail *= 2u32
    blocks = jmb_scene_blocks(st.multiblocks[idx], ids.view_of(), grid.view_of(), layer, detail)
}
```

Small features can disappear in a simplified view. Enclosed cells can also be hidden behind transparent blocks. Use an individual layer to check placement: even the largest slice has only `256 × 256 = 65,536` positions. [The tests](../multiblock_tests.blood#L224) check that 125,000 solid blocks retain their count while only 14,408 shell blocks are uploaded, and that selecting a layer restores full detail.

### Reproduce the screenshots

Copy the three `.blood.txt` files from the [test fixture](../tests/e2e/large-structures/) into a separate `mbbigtest` mod folder in a **staged copy** of the Star Technology pack, removing `.txt`. The [generator](../tests/e2e/large-structures/lib.blood.txt#L107) uses Star Technology's `kubejs` casings and registers the asset under that namespace. Fuse the staged pack with this fork. Run from the JEI checkout with Marrow's client libraries configured:

```sh
marrow mc-driver --mc 26.4.1 --clot big.clot --scenario tests/e2e/large-structures/scenario.json --headless --out-dir captures
```

For manual checks, press R on a lodestone, beacon, target or observer respectively for the gate, reactor, cube or hall. Select the structure tab. The scenario assumes a fresh survival inventory at 1280 × 720 and GUI scale 2.

References: [Marrow's JEI guide](https://marrowmc.com/docs/coming-from-jei/), [headless client controls](https://marrowmc.com/docs/agents/), [Marrow 0.3.19 scene limits](https://github.com/MarrowMC/marrow/blob/v0.3.19/packages/sdk/block_scene.blood#L53), [Blood language guide](https://github.com/anomalyco/blood/blob/v0.0.25/docs/guide/README.md).

## Limits

- Each position is one fixed block. "Any of these blocks" and variable sizes are not supported.
- The list fits up to three rows, depending on screen space and count width. An overflow label reports additional item types.
- Marrow draws scenes above all other UI. The preview is hidden behind the config screen and cut short when a tooltip flips up into it.

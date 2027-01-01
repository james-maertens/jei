# Multiblock structures

JEI can show how to build a multiblock: a 3D preview, one layer at a time if you want, and the blocks it needs. JEI knows no multiblocks itself. Each mod describes its own in a JSON asset.

![The structure page of a Primitive Blast Furnace](images/multiblock-page.png)

## Using it

- Press `R` or `U` on the controller, or `U` on any block of the structure.
- Drag the preview to turn it and scroll to zoom. It turns slowly until you drag it.
- Click the layer button for the next layer, right-click it for the previous one.
- The blocks below the preview are normal JEI slots: hover, click, `R` and `U` all work.

The furnace built from that page:

![The same furnace built in the world](images/multiblock-world.png)

![The four layers of the furnace, bottom to top](images/multiblock-layers.png)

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

All layers must have the same size, at most 64 blocks along each edge. A structure that breaks a rule is skipped and the others still load. The preview starts on the north side, so face the controller north.

A structure only describes the building. The recipes the multiblock runs are an ordinary category, with the controller as its catalyst in `marrow:jei/category_meta/<namespace>`. `U` on the controller then shows both:

![Recipes of the Primitive Blast Furnace](images/multiblock-recipes.png)

From Blood, add it with `clot.add_asset("marrow:jei/multiblocks/gtceu", json)`.

## How it works

1. **Load.** After recipes and category metadata, `jei_load_multiblock_assets` reads the asset of every namespace in the catalog.
2. **Index.** Each structure becomes one entry in the `jei:multiblock` category with its blocks as ingredients, so `U` needs no special code. It has no outputs, so recipe trees and bookmark totals never treat building a structure as a way to craft its controller. `R` on the controller goes through `jmb_find_recipe` instead. The category exists only when a structure loaded.
3. **Upload.** `jmb_prepare_scenes` runs before the HUD is drawn. It sends the blocks of the chosen layer to the GPU once, again when the layer changes, and frees them when the page closes.
4. **Draw.** `jmb_draw_card` draws the page and places the scene with `marrow.Ui.block_scene`. Drags, zooms and layer clicks come back as `JeiGuiSdkAction` values like every other JEI click.

The code is in `multiblock.blood` and its tests are in `multiblock_tests.blood`.

## Limits

- Each position is one fixed block. "Any of these blocks" and variable sizes are not supported.
- The block list shows the first 16 different blocks.
- Marrow draws scenes above all other UI. The preview is hidden behind the config screen and cut short when a tooltip flips up into it.
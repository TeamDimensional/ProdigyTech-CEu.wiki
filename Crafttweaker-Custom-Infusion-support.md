## Adding an infusion

Each infusion has:
- A list of machines it works in, the options are `solderer` and `atomic_reshaper`, multiple can be added
- A list of items that the infusion works with, with how much they provide (default 1)
- A list of possible renames of the infusion, each one being a multiplier on top of the previous one
- An infusion ID, which has to be > 2, because 1 and 2 are already used by Gold and Primordium. The ID is also used to render the infusion, for which a custom version of the file `assets/prodigytech/textures/gui/infusions.png` has to be loaded into the pack.

```zs
import mods.prodigytech.infusion;

infusion.addInfusion("diamond", 3, "pack_infusion.diamond")
    .addMachine("solderer")
    .addItem(<item:minecraft:obsidian>)
    .addItem(<item:minecraft:diamond>, 10)
    .addUnlocalizedName("pack_infusion.diamond_block", 90)
    .register();
```

## Modifying an existing infusion

Works the same way, but `getInfusion(...).clear()` should be used instead. The name and infusion ID cannot be configured.
```zs
infusion.getInfusion("gold")
    .clear()
    .addMachine("solderer")
    .addItem(<item:minecraft:iron_ingot>)
    .addItem(<item:minecraft:gold_ingot>, 3);
```

## Adding recipes with new infusions

This supports Solderer and Atomic Reshaper.
```zs
import mods.prodigytech.solderer;
solderer.addRecipe(<item:minecraft:nether_star>, <item:minecraft:clay>, "diamond", 15);
```
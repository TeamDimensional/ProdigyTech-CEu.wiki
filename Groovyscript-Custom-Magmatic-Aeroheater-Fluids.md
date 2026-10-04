# Magmatic Aeroheater (Prodigy Tech)

## Description

Generates Hot Air from an input fluid placed underneath. Optionally has a chance to consume the fluid every tick, turning it into an output BlockState.

## Identifier

The identifier `mods.prodigytech.magmatic_aeroheater` will be used as the default on this page.

### All Identifiers

Any of these can be used to refer to this compat:

```groovy:no-line-numbers {4}
mods.prodigytech.magmaticaeroheater
mods.prodigytech.magmaticAeroheater
mods.prodigytech.MagmaticAeroheater
mods.prodigytech.magmatic_aeroheater/* Used as page default */
mods.prodigytech_ceu.magmaticaeroheater
mods.prodigytech_ceu.magmaticAeroheater
mods.prodigytech_ceu.MagmaticAeroheater
mods.prodigytech_ceu.magmatic_aeroheater
```

## Adding Recipes

### Recipe Builder

Just like other recipe types, the Magmatic Aeroheater also uses a recipe builder.

---

- Create the Recipe Builder.

    ```groovy:no-line-numbers
    mods.prodigytech.magmatic_aeroheater.builder()
    ```

---

- `FluidStackList`. Sets the fluid inputs of the recipe. Requires exactly 1.

    ```groovy:no-line-numbers
    fluidInput(FluidStack)
    fluidInput(FluidStack...)
    fluidInput(Collection<FluidStack>)
    ```

- `HeatingProfile.Builder`. Configures how quickly Aeroheater will cool down once the fluid is removed (default 1 C per 8 ticks). Can be used multiple times to configure cooling speeds at different temperature points. Requires less than or equal to 1.

    ```groovy:no-line-numbers
    cooling(int)
    cooling(int, int)
    ```

- `HeatingProfile.Builder`. Configures how quickly Aeroheater will heat up (default 1 C per 4 ticks), and how far this fluid can heat it up. Can be used multiple times to configure heating speeds at different temperature points. Requires exactly 1.

    ```groovy:no-line-numbers
    heating(int)
    heating(int, int)
    ```

- `IBlockState`. Sets the block that will replace the fluid after the recipe is done.

    ```groovy:no-line-numbers
    outputBlock(IBlockState)
    ```

- `int`. Sets the amount of ticks Magmatic Aeroheater will still heat up after the fluid is consumed. Requires greater than or equal to 0 and only has an effect if the recipe has an output block. (Default `0`).

    ```groovy:no-line-numbers
    residualHeat(int)
    ```

- `float`. Sets the chance to consume the fluid every second. Requires greater than 0 and only has an effect if the recipe has an output block. (Default `0.0f`).

    ```groovy:no-line-numbers
    consumptionChance(float)
    ```

---

### Examples

```groovy:no-line-numbers
mods.prodigytech.magmatic_aeroheater.builder()
    .fluid(fluid('water'))
    .heating(200)
    .register()


mods.prodigytech.magmatic_aeroheater.builder()
    .fluid(fluid('lava'))
    .heating(300)
    .cooling(300, 1)
    .outputBlock(blockstate('minecraft:obsidian'))
    .consumptionChance(0.1f)
    .residualHeat(100)
    .register()
```

## Removing Recipes

- Removes a recipe:

    ```groovy:no-line-numbers
    mods.prodigytech.magmatic_aeroheater.remove(FluidStack)
    ```

### Example
```groovy:no-line-numbers
mods.prodigytech.magmatic_aeroheater.remove(fluid('lava'))
```
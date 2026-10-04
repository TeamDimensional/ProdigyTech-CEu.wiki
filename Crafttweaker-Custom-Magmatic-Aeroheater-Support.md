## Adding a recipe

Each recipe has to either be permanent, or transforming.

Permanent recipes only need an input fluid to be added. Transforming recipes also need the output block, consumption chance, and residual heat.

Each recipe can have a heating and cooling profile, which can be defined by the profile or a number, in which case the default profile is used. The profile consists of points, where every point defines the maximum temperature, and how many ticks it takes to go up +1 C below that temperature. For example,

```zs
import mods.prodigytech.heating_profile;
val example = heating_profile().point(100, 1).point(200, 10).build();
```

This profile will heat up to 100 C in 3.5 seconds (100 - 70 ticks), then heat up to 200 C in 50 seconds (10 ticks per C, for 100 degrees).

The default heating profile is 1 degree per 4 ticks, the default cooling profile is 1 degree per 8 ticks.

```zs
import mods.prodigytech.magmatic_aeroheater;
import mods.prodigytech.heating_profile;

magmatic_aeroheater.add(<fluid:lava>, heating_profile().point(100, 1).build());
magmatic_aeroheater.add(<fluid:water>, 300, heating_profile().point(300, 1).build(), <blockstate:minecraft:packed_ice>, 0.1, 100);
```

## Removing a recipe
```zs
import mods.prodigytech.magmatic_aeroheater;

magmatic_aeroheater.remove(<fluid:lava>);
```

## Notes

The recipes can only be viewed in JEI, which is disabled by default, and should be enabled with a config option if desired.
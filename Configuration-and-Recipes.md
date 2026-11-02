# Configuration And Recipes

Edit `config/basesteam.cfg` with the process stopped. Shared `recipe_mode` lives in `config/basepower.cfg`; see [Power recipe modes](https://github.com/MinecraftModDevelopmentMods/basePower/wiki/Configuration-and-Recipes). Minecraft 1.10.2 has no later recipe-book unlock system.

| Steam option | Default |
| --- | --- |
| `options.musket_damage` | 20, range 0-100 |
| `options.musket_reload_time` | 100 ticks, range 20-300 |
| `options.musket_allowed` | `true` |
| `options.fluid_fuel_values` | `oil=5000;fuel=25000`, burn ticks per bucket |

Fuel entries use registry names, not translated names. Explicit values override the shared crude fallback. Both MMD crude oils otherwise work equally; the water tank is not the fuel tank.

## Workshop Patterns

Rows top to bottom; dot means empty. Names refer to Ore Dictionary materials.

- Steam pipe: `bbb/.../bbb`, six brass ingots make six pipes.
- Governor, Normal: `.i./sss/bib`, `i=iron nugget`, `s=wooden stick`, `b=brass ingot`.
- Governor, Tech/Apocalyptic: `.g./rrr/bgb`, `g=sprocket`, `r=rod`, `b=brass ingot`.
- Drill bit: `.g./.s./dsd`, `g=sprocket`, `s=steel ingot`, `d=diamond`.
- Steam track: shapeless steam pipe + steel frame.
- Steam tank: `cgc/cpc/ccc`, `c=copper plate`, `g=governor`, `p=steam pipe`.
- Steam switch: `.l./pfp`, `l=lever`, `p=steam pipe`, `f=steel frame`.

## Standard Machine Frame

One working part uses `gXg/pfp`. Two parts use `.Y./gXg/pfp`. Here `g=governor`, `p=iron plate`, `f=steel frame`, and X/Y are:

| Machine | X | Y, when present |
| --- | --- | --- |
| Coal boiler | Steam conduit | - |
| Electric boiler | Wire | Bucket |
| Geothermal boiler | Steam conduit | Obsidian |
| Oil boiler | Furnace | Bucket |
| Blast furnace | Furnace | - |
| Crusher | Piston | Steel block |
| Drill | Steam drill bit | - |
| Elevator | Piston | Sprocket |
| Pump | Piston | Bucket |
| Distiller | Bucket | Bucket |

Normal also offers the diamond-pickaxe drill alternative. Apocalyptic adds salvage routes and omits musket crafting. Exact recipes and integration conditions are in the [current source](https://github.com/MinecraftModDevelopmentMods/baseSteam/blob/6de026571a9567c7a89c91608c4adb04bf6fa894/src/main/java/zone/moddev/mc/basesteam/init/Recipes.java).

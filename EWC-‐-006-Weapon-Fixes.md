# Weapon Fixes

The fixes for a weapon are defined in a table.
It contains a list of [Fix Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-005-Fix-Definitions).

```lua
weapon_template_name = {
    -- ...
},
```

## Example

Changing the scale of magazines and as well as scale and position of bayonets on the bolter.

```lua
bolter_p1_m1 = {
    {attachment_slot = "magazine",
        requirements = {
            magazine = {
                has = autopistol_magazines,
            },
        },
        fix = {
            offset = {
                position = vector3_box(0, 0, 0),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(1, 1.8, 1),
            },
        },
    },
    {attachment_slot = "bayonet",
        requirements = {
            bayonet = {
                has = rippergun_bayonets,
            },
        },
        fix = {
            offset = {
                position = vector3_box(0, .28, .01),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(.4, .4, .4),
                node = 1,
            },
        },
    },
},
```
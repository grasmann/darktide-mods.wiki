# Weapon Attachment Slots

Custom attachment slots for a weapon are defined in a table with sub-tables for each attachment slot.
The attachment slot sub-tables are [Attachment Slot Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-2-Attachment-Definitions).

```lua
weapon_template_name = {
    attachment_slot = {
        parent_slot = parent_slot_name,
        default_path = master_items_key,
        -- Integrated fix defining offset
        fix = {
            offset = {
                position = vector3_box(.05, .24, .1),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(1, 1, 1),
                node = 1,
            },
        },
    },
},
```

## Example

Adding a flashlight and muzzle attachment slot for the bolter.

```lua
bolter_p1_m1 = {
    flashlight = {
        parent_slot = "receiver",
        default_path = _item_empty_trinket,
        fix = {
            offset = {
                position = vector3_box(.05, .24, .1),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(1, 1, 1),
                node = 1,
            },
        },
    },
    muzzle = {
        parent_slot = "barrel",
        default_path = _item_empty_trinket,
        fix = {
            offset = {
                position = vector3_box(0, .13, 0),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(1.75, 1.75, 1.75),
                node = 1,
            },
        },
    },
},
```
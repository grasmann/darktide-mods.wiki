# Plugin Definition

In order to be loaded an extended weapon customization plugin needs to implement a table with the specific name `extended_weapon_customization_plugin`.

```lua
mod.extended_weapon_customization_plugin = {
    attachment_slots = {
        -- Weapon attachment slots
    },
    attachments = {
        -- Weapon attachments
    },
    fixes = {
        -- Weapon fixes
    },
    kitbashs = {
        -- Kitbash list
    },
}
```

### Attachment Definitions

Attachments are defined for specific weapons.
See [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-2-Attachment-Definitions) for more info.

```lua
attachment_name = {
    replacement_path = master_items_key,
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
},
```

### Weapon Attachments

See [Weapon Attachments](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-3-Weapon-Attachments) for more info.

```lua
autogun_p1_m1 = {
    barrel = {
        autogun_rifle_barrel_01 = {
            replacement_path = _item_ranged.."/barrels/autogun_rifle_barrel_01",
            icon_render_unit_rotation_offset = {90, -20, 90 - 30},
            icon_render_camera_position_offset = {-.175, -2, 0},
        },
    },
},
```
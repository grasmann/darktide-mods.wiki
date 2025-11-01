# Plugin Definition

In order to be loaded an extended weapon customization plugin needs to implement a table with the specific name `extended_weapon_customization_plugin`.

```lua
mod.extended_weapon_customization_plugin = {
    attachment_slots = {
        -- List of weapon attachment slots.
    },
    attachments = {
        -- List of weapon attachments.
    },
    fixes = {
        -- List of weapon fixes.
    },
    kitbashs = {
        -- List of kitbash definitions.
    },
    hide_attachment_slots_in_menu = {
        -- List of hidden attachment slots.
    },
    flashlight_templates = {
        -- List of flashlight templates.
    },
    packages_to_load = {
        -- List of packages.
    },
    gibbing_settings = {
        -- List of damage type gibbing settings
    },
}
```

***

## Weapon Attachments

See [Weapon Attachments](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-003-Weapon-Attachments) for more info.

```lua
weapon_template_name = {
    attachment_slot = {
        -- List of attachment definitions
    },
},
```

### Attachment Definitions

See [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions) for more info.
###
See [Master Items Dump](https://github.com/grasmann/darktide-mods/blob/main/master_items.json) for more info.

```lua
attachment_name = {
    replacement_path = master_items_key,
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
},
```

### Example

```lua
autogun_p1_m1 = {
    barrel = {
        autogun_rifle_barrel_01 = {
            replacement_path = _item_ranged.."/barrels/autogun_rifle_barrel_01",
            icon_render_unit_rotation_offset = {90, -20, 90 - 30},
            icon_render_camera_position_offset = {-.175, -2, 0},
        },
        -- ...
    },
    receiver = {
        autogun_rifle_receiver_01 = {
            replacement_path = _item_ranged.."/recievers/autogun_rifle_receiver_01",
            icon_render_unit_rotation_offset = {90, 0, 45},
            icon_render_camera_position_offset = {-.175, -2, .25},
        },
        -- ...
    },
},
```

***

## Weapon Attachment Slots

See [Weapon Attachment Slots](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-008-Weapon-Attachment-Slots) for more info.

```lua
weapon_template_name = {
    attachment_slot = {
        -- Attachment slot definition.
    },
},
```

### Attachment Slot Definitions

See [Attachment Slot Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-007-Attachment-Slot-Definitions) for more info.

```lua
attachment_slot = {
    parent_slot = parent_slot_name,
    default_path = master_items_key,
},
```

### Example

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

***

## Weapon Fixes

See [Weapon Fixes](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-006-Weapon-Fixes) for more info.

```lua
weapon_template_name = {
    -- List of fix definitions.
},
```

### Fix Definitions

See [Fix Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-005-Fix-Definitions) for more info.

```lua
{
    attachment_slot = target_attachment_slot,
    requirements = {
        -- Requirement definition.
    },
    fix = {
        -- Fix definition.
    },
},
```

### Example

```lua
{
    attachment_slot = "barrel",
    requirements = {
        receiver = {
            has = braced_receivers,
        },
        barrel = {
            missing = braced_barrels,
        }
    },
    fix = {
        offset = {
            position = vector3_box(0, 0, .0325),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
```

## Kitbash

Kitbash items are completely custom attachments with their own attachment structure.

### Kitbash definitions

```lua
local _item = "content/items/weapons/player"
local _item_ranged = _item.."/ranged"
local _item_melee = _item.."/melee"

kitbashs = {
    -- List of kitbash definitions.
    [_item_ranged.."/some_group/attachment_name"] = {
        -- [...]
    },
    [_item_ranged.."/some_group/other_attachment_name"] = {
        -- [...]
    },
},
```

See [Kitbash Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-021-Kitbash-Definitions) and [Kitbash Attachment Structure](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-022-Kitbash-Attachment-Structure)

***

## Flashlight templates

Flashlight templates describe the settings of a weapon attached light source.

### Flashlight template definitions

```lua
flashlight_templates = {
    template_name = {
        -- Template
    },
    other_template_name = {
        -- Other template
    },
},
```

See: [Flashlight templates](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-010-Flashlight-templates#flashlight-templates)

***

# Copy for weapon variants

Most weapons have different variants, which are technically different weapons.
If attachments are supposed to be implemented for all variants you need to copy the tables.

```lua
local plugin = mod.extended_weapon_customization_plugin
plugin.attachments.autogun_p2_m2 = table_clone(plugin.attachments.autogun_p2_m1)
plugin.attachments.autogun_p2_m3 = table_clone(plugin.attachments.autogun_p2_m1)
plugin.fixes.autogun_p2_m2 = table_clone(plugin.fixes.autogun_p2_m1)
plugin.fixes.autogun_p2_m3 = table_clone(plugin.fixes.autogun_p2_m1)
```
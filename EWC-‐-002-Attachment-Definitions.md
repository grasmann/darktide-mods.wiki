# Attachment Definitions

Attachments are defined in a table with various parameters.
###
See [Master Items Dump](https://github.com/grasmann/darktide-mods/blob/main/master_items.json) for more info.

```lua
attachment_name = {
    -- Master items key of the item
    replacement_path = master_items_key,
    -- UI icon offset
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
    -- Callbacks
    ui_item_init = function(world, attachment_unit, attachment_data, customization_item)
        -- Do something
    end,
    ui_item_deinit = function(world, attachment_unit, attachment_data)
        -- Do something
    end,
},
```

## Required parameters
* replacement_path `This is the name of the attachment in the master items table. It must be unique.`
* icon_render_unit_rotation_offset `This is the position offset of the attachment when rendered as an icon.`
* icon_render_camera_position_offset `This is the rotation offset of the attachment when rendered as an icon.`

## Optional parameters
* alternate_fire `Overwrite the aiming animation of the weapon / make braced non-braced and vice versa.` See: [Sights](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-011-Sights#sights)
* crosshair_type `Overwrite the crosshair type of the weapon.` See: [Sights](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-011-Sights#sights)
* damage_type `Overwrite the damage type of the weapon.` See: [Damage Type Definition](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-023-Damage-Type-Definition)
* randomization_requirement `Boolean game option controls if attachment can be used by randomized weapons.`
* hide_from_selection `When set to true the attachment is hidden from selection in the customization menu.`
* custom_selection_group `Specify a custom selection group for the customization menu.`
See [Localization](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-018-Localization#custom-selection-groups).
* flashlight_template `Specify a flashlight template for a flashlight attachment.` See [Flashlight templates](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-010-Flashlight-templates#flashlight-templates)
* flashlight_attachment_slot `Specify a sub-attachment that acts as light source in a flashlight attachment.` See [Flashlights](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-009-Flashlights#flashlights)
* detach_attachments `Detach attachments when this attachment is attached.`
* validate_attachments `Validate attachments when this attachment is attached.`
* validation_default `Define this attachment to be used as a default in validation.`

## Optional callback functions
* [ui_item_init](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#ui_item_init)
* [ui_item_deinit](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#ui_item_deinit)
* [on_impact](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_impact)
* [on_attack](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_attack)
* [on_wield](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_wield)
* [on_unwield](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_unwield)
* [on_perspective_change](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_perspective_change)
* [on_update_item_visibility](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_update_item_visibility)
* [on_update](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Callback-Functions#on_update)

***

## Example

Adding autogun muzzles to the bolter.

```lua
bolter_p1_m1 = {
    muzzle = {
        autogun_rifle_muzzle_01 = {
            replacement_path = _item_ranged.."/muzzles/autogun_rifle_muzzle_01",
            icon_render_unit_rotation_offset = {90, 0, 30},
            icon_render_camera_position_offset = {-.15, -1, .15},
        },
        autogun_rifle_muzzle_02 = {
            replacement_path = _item_ranged.."/muzzles/autogun_rifle_muzzle_02",
            icon_render_unit_rotation_offset = {90, 0, 30},
            icon_render_camera_position_offset = {-.15, -1, .15},
        },
        -- ...
    },
}
```

***

# Detach - Validation Example

The ogryn shovel has a few pommels that make up the whole model of the weapon.
So, if these pommels are equipped we need to unequip the grip and head.
Likewise if a grip or head is equipped, we want to unequip the exclusive pommel while equipping a normal pommel as a replacement.

See [sapper shovel](https://github.com/grasmann/darktide-mods/blob/52520af882acd48491a29d2596384ba2a6f44b31/extended_weapon_customization/scripts/mods/ewc/weapons/combataxe_p3_m1.lua) or [ogryn shovel](https://github.com/grasmann/darktide-mods/blob/52520af882acd48491a29d2596384ba2a6f44b31/extended_weapon_customization/scripts/mods/ewc/weapons/ogryn_club_p1_m1.lua).

```lua
pommel = {
    shovel_ogryn_pommel_01 = {
        replacement_path = _item_melee.."/pommels/shovel_ogryn_pommel_01",
        icon_render_unit_rotation_offset = {90, 30, 0},
        icon_render_camera_position_offset = {-.05, -1.5, .5},
        validation_default = true,
        detach_attachments = {
            -- Unequip exclusive pommel
            "krieg_shovel_ogryn_full_01",
            "prologue_shovel_ogryn_full_01",
        },
        validate_attachments = {
            -- Validate other attachment slots
            "grip",
            "head",
        },
    },
    -- ...
},
```
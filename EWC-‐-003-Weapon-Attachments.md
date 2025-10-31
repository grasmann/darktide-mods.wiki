# Weapon Attachments

The attachments for a weapon are defined in a table with sub-tables for each attachment slot.
###
The attachment slot sub-tables contain a list of [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions).
###
See [Master Items Dump](https://github.com/grasmann/darktide-mods/blob/main/master_items.json) for more info.

```lua
weapon_template_name = {
    attachment_slot = {
        -- List of attachment definitions.
    },
    other_attachment_slot = {
        -- List of attachment definitions.
    },
},
```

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
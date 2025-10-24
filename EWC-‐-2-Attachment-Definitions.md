# Attachment Definitions

Attachments are defined in a table with various parameters.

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
    ui_item_deinit = function(world, attachment_unit, attachment_data, customization_item)
        -- Do something
    end,
},
```

## Required parameters
* replacement_path `This is the name of the attachment in the master items table. It must be unique.`
* icon_render_unit_rotation_offset `This is the position offset of the attachment when rendered as an icon.`
* icon_render_camera_position_offset `This is the rotation offset of the attachment when rendered as an icon.`

## Optional parameters
* randomization_requirement
* alternate_fire_override
* crosshair_type
* custom_selection_group
* flashlight_template
* flashlight_attachment_slot

## Optional callback functions
* [ui_item_init](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#ui_item_init)
* [ui_item_deinit](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#ui_item_deinit)
* [on_impact](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_impact)
* [on_attack](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_attack)
* [on_wield](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_wield)
* [on_unwield](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_unwield)
* [on_perspective_change](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_perspective_change)
* [on_update](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_update)
* [on_update_item_visibility](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-4-Callback-Functions#on_update_item_visibility)
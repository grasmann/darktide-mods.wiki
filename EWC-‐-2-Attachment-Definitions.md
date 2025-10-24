# Attachment Definitions

Attachments are defined for a specific weapon.

## Required parameters
* replacement_path `This is the name of the attachment in the master items table. It must be unique.`
* icon_render_unit_rotation_offset `This is the position offset of the attachment when rendered as an icon.`
* icon_render_camera_position_offset `This is the rotation offset of the attachment when rendered as an icon.`

## Possible parameters

```lua
attachment_name = {
    replacement_path = master_items_key,
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
},
```
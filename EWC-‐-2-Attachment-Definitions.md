# Attachment Definitions

Attachments are defined for a specific weapon.

## Required parameters
* replacement_path `_This is the name of the attachment in the master items table. It must be unique._`
* icon_render_unit_rotation_offset _This is the position offset of the attachment when rendered as an icon._
* icon_render_camera_position_offset _This is the rotation offset of the attachment when rendered as an icon._

## Possible parameters

```lua
attachment_name = {
    replacement_path = master_items_key,
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
},
```
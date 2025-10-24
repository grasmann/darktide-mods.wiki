# Attachment Definitions

Attachments are defined for a specific weapons.

## Required parameters
* replacement_path _This is the name of the attachment in the master items table. It must be unique._

## Possible parameters

* icon_render_unit_rotation_offset
* icon_render_camera_position_offset

```lua
attachment_name = {
    replacement_path = master_items_key,
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
},
```
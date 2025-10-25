# Flashlights

Flashlight attachment definitions support some additional parameters other attachments don't support.
### 
See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions#attachment-definitions)

```lua
flashlight_name = {
    -- Master items key of the item
    replacement_path = _item_ranged.."/some_group/flashlight_name",
    -- UI icon offset
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
    -- Flashlight template to be used
    -- The original flashlight templates can be found in game file:
    -- scripts/settings/equipment/flashlight_templates.lua
    flashlight_template = "autogun_p1",
    -- Flashlight sub-attachment slot
    -- It can be convenient to have the flashlight itself be an empty unit.
    -- With this a sub-attachment in the flashlight item can be defined.
    -- The unit from the sub-attachment will be used as the light source.
    flashlight_attachment_slot = "flashlight_light",
},
```

## Required parameters
* replacement_path `This is the name of the attachment in the master items table. It must be unique.`
* icon_render_unit_rotation_offset `This is the position offset of the attachment when rendered as an icon.`
* icon_render_camera_position_offset `This is the rotation offset of the attachment when rendered as an icon.`

See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions#attachment-definitions)

## Optional parameters
* randomization_requirement `Boolean game option to control wether this attachment can be used by randomized weapons.`
* alternate_fire_override `Overwrite the aiming animation of the weapon / make braced non-braced and vice versa.`
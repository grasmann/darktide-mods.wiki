# Sights

## Game files

`scripts\mods\ewc\patches\alternate_fire.lua`
###
`scripts/ui/hud/elements/crosshair/hud_element_crosshair_settings.lua`

## Sight attachment definition

Sight attachment definitions support some additional parameters other attachments don't support.
### 
See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions#attachment-definitions)

```lua
sight_name = {
    -- Master items key of the item
    replacement_path = _item_ranged.."/some_group/sight_name",
    -- UI icon offset
    icon_render_unit_rotation_offset = {0, 0, 0},
    icon_render_camera_position_offset = {0, 0, 0},
    -- This overwrites aim animations
    -- More info can be found in mod file
    -- scripts\mods\ewc\patches\alternate_fire.lua
    alternate_fire_override = "ironsight",
    -- This overwrites the crosshair
    -- More info on crosshairs can be found in game file
    -- scripts/ui/hud/elements/crosshair/hud_element_crosshair_settings.lua
    crosshair_type = "dot",
},
```

## Required parameters
* replacement_path `This is the name of the attachment in the master items table. It must be unique.`
* icon_render_unit_rotation_offset `This is the position offset of the attachment when rendered as an icon.`
* icon_render_camera_position_offset `This is the rotation offset of the attachment when rendered as an icon.`

See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions#attachment-definitions)

## Optional parameters
* alternate_fire_override `Overwrite the aiming animation of the weapon / make braced non-braced and vice versa.`
* crosshair_type `Overwrite the crosshair type of the weapon. Also possible with non-sight attachments.`
# Weapon Attachments

The attachments for a weapon are defined in a table with sub-tables for each attachment slot.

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
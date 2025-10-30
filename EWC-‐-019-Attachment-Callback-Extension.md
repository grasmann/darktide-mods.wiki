# Attachment Callback Extension

The attachment callback extension is added to each player unit.
It triggers callbacks that attachments in the weapons define.

## Properties

### Variables
* unit `The player unit the attachment is running on.`
* player `The player corresponding to the player unit.`
* world `The world the player unit exists in.`
* wielded_slot `The wielded slot of the player.`

### Extensions

* visual_loadout_extension `The visual loadout extension of the player unit.`
* fx_extension `The fx extension of the player unit.`
* first_person_extension `The first person extension of the player unit.`
* unit_data_extension `The unit data extension of the player unit.`
* alternate_fire_component `The alternate fire component of the player unit.`
* movement_state_component `The movement state component of the player unit.`

## Functions

### current_attachment_unit
Returns the current attachment unit of the specified slot based on first person mode.
### 
Each attachment unit exists as first person and third person version.
### 
`attachment_unit = attachment_callback_extension:current_attachment_unit(attachment_slot)`
### Parameters
* attachment_slot `String; The attachment slot the unit is attached in.`

# Example

## Custom functionality Script

Because the attachment in question is probably gonna be implemented for multiple weapons.
### 
I recommend creating a dedicated script for the implemented functionality driven by attachment callbacks.
### 
See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data) and [Attachment Callbacks](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Attachment-Callbacks)
### 
So, that the corresponding functions can be called from each attachment definition instead of having the same code everywhere.
### 
A simple script that returns the needed functions is the easiest solution.

```lua

-- [...]

local function attack_blade(attachment_callback_extension, attachment_slot_data, hit_units, optional_no_sound)
    -- Custom stuff
    local no_sound = not not optional_no_sound
    -- Attachment info
    local attachment_slot = attachment_slot_data.attachment_slot
    local attachment_unit = attachment_callback_extension:current_attachment_unit(attachment_slot)
    -- Check that item with attachment is wielded
    -- It might make sense to trigger callbacks for unwielded weapons
    if attachment_callback_extension.wielded_slot == attachment_slot_data.slot_name then
        -- Check if attachment unit is valid
        -- The unit doesn't have to be used here
        if attachment_unit and unit_alive(attachment_unit) then
            -- Functionality
            local attachment_data = attachment_slot_data.attachment_data
            local fire_node = attachment_data.fire_node or 1
            play_sound_effect(SWING_SOUND, attachment_callback_extension.unit, attachment_unit, fire_node, no_sound)

        end

    end
end

return {
    -- [...]
    attack_blade = attack_blade,
    -- [...]
}
```

## Attachment definition

Attachment callbacks are defined in the attachment definition. See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions) and [Attachment Callbacks](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-004-Attachment-Callbacks)

```lua
-- Import custom functionality script
local my_functions = mod:io_dofile("your_plugin/scripts/mods/your_plugin/some/path")

attachment_name = {
    -- Master items key of the item
    replacement_path = _item_melee.."/some_group/attachment_name",
    -- UI icon offset
    icon_render_unit_rotation_offset = {90, 30, 0},
    icon_render_camera_position_offset = {-.025, -2.5, .7},
    -- [...]
    on_attack = function(attachment_callback_extension, attachment_slot_data, hit_units)
        -- Relay attachment callback to custom functionality script
        my_functions.attack_blade(attachment_callback_extension, attachment_slot_data, hit_units)
    end,
    -- [...]
},
```

# Examples in base additions plugin

## Laser blades
[extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/blade_laser_power_sword_p1_human.lua](https://github.com/grasmann/darktide-mods/blob/main/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/blade_laser_power_sword_p1_human.lua)
[extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/blade_laser.lua](https://github.com/grasmann/darktide-mods/blob/main/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/blade_laser.lua)
## Laser pointers
[extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/laser_pointer_human.lua](https://github.com/grasmann/darktide-mods/blob/main/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/laser_pointer_human.lua)
[extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/laser_pointer.lua](https://github.com/grasmann/darktide-mods/blob/main/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/laser_pointer.lua)
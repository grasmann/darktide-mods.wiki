# Attachment Callback Extension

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

# Functions

## current_attachment_unit
Returns the current attachment unit of the specified slot based on first person mode.
Each attachment unit exists as first person adn third person version.
### 
`attachment_unit = attachment_callback_extension:current_attachment_unit(attachment_slot)`
### Parameters
* attachment_slot `String; The attachment slot the unit is attached in.`

### Example

This function is part of the laser blade functionality in base additions plugin.

```lua
local function attack_blade(attachment_callback_extension, attachment_slot_data, hit_units, optional_no_sound)
    -- Custom stuff
    local no_sound = not not optional_no_sound
    -- Attachment info
    local attachment_slot = attachment_slot_data.attachment_slot
    local attachment_unit = attachment_callback_extension:current_attachment_unit(attachment_slot)
    -- Check that item with attachment is wielded
    if attachment_callback_extension.wielded_slot == attachment_slot_data.slot_name then
        -- Check if attachment unit is valid
        if attachment_unit and unit_alive(attachment_unit) then
            -- Functionality
            local attachment_data = attachment_slot_data.attachment_data
            local fire_node = attachment_data.fire_node or 1
            play_sound_effect(SWING_SOUND, attachment_callback_extension.unit, attachment_unit, fire_node, no_sound)

        end

    end
end
```
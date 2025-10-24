# Callback functions

## ui_item_init
This callback is triggered when the attachment is initialized in UI context.
### 
`ui_item_init = function(world, attachment_unit, attachment_data, customization_item)`
### Parameters
* world `Userdata->World; The world the attachment was spawned in.`
* attachment_unit `Userdata->Unit; The spawned attachment unit.`
* attachment_data `Table; The attachment data as defined in mod / plugin.`
* customization_item `Boolean; True if the attachment is originating from the attachment selection grid.`

***

## ui_item_deinit
This is used to uninitialize effects for attachments in UI context.
### 
`ui_item_deinit = function(world, attachment_unit, attachment_data, customization_item)`
### Parameters
* world `Userdata->World; The world the attachment was spawned in.`
* attachment_unit `Userdata->Unit; The spawned attachment unit.`
* attachment_data `Table; The attachment data as defined in mod / plugin.`
* customization_item `Boolean; True if the attachment is originating from the attachment selection grid.`

***

## on_impact
This callback is triggered when the weapon with the attachment is damaging an enemy.
### 
on_impact = function(attachment_callback_extension, attachment_slot_data, hit_position, hit_unit, attack_type, damage_profile)
### Parameters
* attachment_callback_extension
* attachment_slot_data
* hit_position
* hit_unit
* attack_type
* damage_profile
## on_attack
## on_wield
## on_unwield
## on_perspective_change
## on_update
## on_update_item_visibility
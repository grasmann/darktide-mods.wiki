# Attachment Callbacks

Attachment Callbacks can be defined by specific attachments to implement custom mechanics.
### 
See [laser blades](https://github.com/grasmann/darktide-mods/blob/52520af882acd48491a29d2596384ba2a6f44b31/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/blade_laser.lua) and [laser pointers](https://github.com/grasmann/darktide-mods/blob/52520af882acd48491a29d2596384ba2a6f44b31/extended_weapon_customization_base_additions/scripts/mods/ewc_ba/attachments/laser_pointer.lua) in base additions plugin.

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
This callback is triggered when the attachment is uninitialized in UI context.
### 
`ui_item_deinit = function(world, attachment_unit, attachment_data)`
### Parameters
* world `Userdata->World; The world the attachment was spawned in.`
* attachment_unit `Userdata->Unit; The spawned attachment unit.`
* attachment_data `Table; The attachment data as defined in mod / plugin.`

***

The following callbacks are triggered by the attachment_callback_extension.

## on_impact
This callback is triggered when the weapon with the attachment is damaging an enemy.
### 
`on_impact = function(attachment_callback_extension, attachment_slot_data, hit_position, hit_unit, attack_type, damage_profile)`
### Parameters
* attachment_callback_extension
* attachment_slot_data
* hit_position
* hit_unit
* attack_type
* damage_profile

***

## on_attack
This callback is triggered when the weapon with the attachment is attacking.
### 
`on_attack = function(attachment_callback_extension, attachment_slot_data, hit_units)`
### Parameters
* attachment_callback_extension
* attachment_slot_data
* hit_units

***

## on_wield
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_wield = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension
* attachment_slot_data

***

## on_unwield
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_unwield = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension
* attachment_slot_data

***

## on_perspective_change
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_perspective_change = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension
* attachment_slot_data

***

## on_update_item_visibility
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_update = function(attachment_callback_extension, attachment_slot_data, wielded_slot)`
### Parameters
* attachment_callback_extension
* attachment_slot_data
* wielded_slot

***

## on_update
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_update = function(attachment_callback_extension, attachment_slot_data, dt, t)`
### Parameters
* attachment_callback_extension
* attachment_slot_data
* dt
* t
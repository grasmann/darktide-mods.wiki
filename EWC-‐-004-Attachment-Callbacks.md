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
* attachment_data `Table; The attachment data as defined in mod / plugin.` See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions)
* customization_item `Boolean; True if the attachment is originating from the attachment selection grid.`

***

## ui_item_deinit
This callback is triggered when the attachment is uninitialized in UI context.
### 
`ui_item_deinit = function(world, attachment_unit, attachment_data)`
### Parameters
* world `Userdata->World; The world the attachment was spawned in.`
* attachment_unit `Userdata->Unit; The spawned attachment unit.`
* attachment_data `Table; The attachment data as defined in mod / plugin.` See: [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-002-Attachment-Definitions)

***

The following callbacks are triggered by the attachment_callback_extension.

## on_impact
This callback is triggered when the weapon with the attachment is damaging an enemy.
### 
`on_impact = function(attachment_callback_extension, attachment_slot_data, hit_position, hit_unit, attack_type, damage_profile)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)
* hit_position `World position of the processed hit.`
* hit_unit `Enemy unit hit by the attack.`
* attack_type `Type of the attack.`
* damage_profile `Damage profile of the attack.`

***

## on_attack
This callback is triggered when the weapon with the attachment is attacking.
### 
`on_attack = function(attachment_callback_extension, attachment_slot_data, hit_units)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)
* hit_units `List of units hit by the attack.`

***

## on_wield
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_wield = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)

***

## on_unwield
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_unwield = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)

***

## on_perspective_change
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_perspective_change = function(attachment_callback_extension, attachment_slot_data)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)

***

## on_update_item_visibility
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_update = function(attachment_callback_extension, attachment_slot_data, wielded_slot)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)
* wielded_slot

***

## on_update
This callback is triggered when the weapon with the attachment is wielded.
### 
`on_update = function(attachment_callback_extension, attachment_slot_data, dt, t)`
### Parameters
* attachment_callback_extension `Attachment callback extension triggering the callback.` See: [Attachment Callback Extension](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-019-Attachment-Callback-Extension)
* attachment_slot_data `Attachment slot data associated with the attachment triggering the callback.` See: [Attachment Slot Data](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-020-Attachment-Slot-Data)
* dt
* t
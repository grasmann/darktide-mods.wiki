# Weapon Attachment Slots

Custom attachment slots for a weapon are defined in a table with sub-tables for each attachment slot.
### 
The attachment slot sub-tables are [Attachment Slot Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-2-Attachment-Definitions).

### Required parameters
* parent_slot `This is the parent attachment slot of this new slot.`
* default_path `The default item attached in this slot if nothing was attached yet.`

### Optional parameters
* fix `An integrated fix that applies to all attachments attached in this slot.`

```lua
weapon_template_name = {
    attachment_slot = {
        parent_slot = parent_slot_name,
        default_path = master_items_key,
        -- Integrated fix
        fix = {
            offset = {
                position = vector3_box(0, 0, .1),
                rotation = vector3_box(0, 0, 0),
                scale = vector3_box(1, 1, 1),
                node = 1,
            },
        },
    },
},
```
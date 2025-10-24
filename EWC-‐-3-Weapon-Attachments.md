# Weapon Attachments

The attachments for a weapon are defined in a table with sub-tables for each attachment slot.
The attachment slot sub-tables contain a list of [Attachment Definitions](https://github.com/grasmann/darktide-mods/wiki/EWC-%E2%80%90-2-Attachment-Definitions).

```lua
weapon_template_name = {
    attachment_slot = {
        -- List of attachment definitions.
    },
    other_attachment_slot = {
        -- List of attachment definitions.
    },
},
```
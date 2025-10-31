# Kitbash

Kitbash items are attachments that are completely custom created by extended weapon customization.
It's a good idea to find a similar attachment in a master items dump to copy values from.
Kitbash items are not defined for any specific weapon, and can be implemented in any weapon like any original attachment.

Kitbash items are created on game start and injected into the master items table of the game.

See [Master Items Dump](https://github.com/grasmann/darktide-mods/blob/main/master_items.json) for more info.

## Implementation

A list of kitbash items can be defined in the plugin table.

```lua
local _item = "content/items/weapons/player"
local _item_ranged = _item.."/ranged"
local _item_melee = _item.."/melee"

mod.extended_weapon_customization_plugin = {
    attachment_slots = {
        -- List of weapon attachment slots.
    },
    attachments = {
        -- List of weapon attachments.
    },
    -- [...]
    kitbashs = {
        -- List of kitbash definitions.
        [_item_ranged.."/some_group/attachment_name"] = {
            -- [...]
        },
        [_item_ranged.."/some_group/other_attachment_name"] = {
            -- [...]
        },
    },
}
```

## Simple definition

When a simple definition ( without `is_full_item` ) is provided extended weapon customization clones item `content/items/weapons/player/trinkets/unused_trinket` from the master item table and merges the new item with the provided table.

```lua
[_item_ranged.."/some_group/attachment_name"] = {
    -- Overwrite attachment structure
    attachments = {
        -- Define a sub attachment slot
        sub_attachment_slot = {
            item = _item_ranged.."/magazines/autogun_rifle_magazine_01",
            -- Integrated fix
            fix = {
                -- Fix offset
                offset = {
                    node = 1,
                    position = vector3_box(0, 0, 0),
                    rotation = vector3_box(0, 0, 0),
                    scale = vector3_box(1, 1, 1),
                },
            },
            -- Sub-attachments
            children = {},
        },
    },
    -- Overwrite name, needed for attachment to work.
    name = _item_ranged.."/some_group/attachment_name",
    -- Overwrite other values, recommended to set.
    display_name = "loc_scope_01",
    description = "loc_description_scope_01",
    attach_node = "ap_magazine_01",
},
```

## Full item definition

A full item definition ( with `is_full_item` ) should contain all values needed for the item.
It's a good idea to find a similar attachment in a master items dump to copy values from.

```lua
local _item = "content/items/weapons/player"
local _item_ranged = _item.."/ranged"
local _item_melee = _item.."/melee"

[_item_ranged.."/some_group/attachment_name"] = {
    -- Name, same as the key in master items table.
    name = _item_ranged.."/some_group/attachment_name",
    -- This tells extended weapon customization that this is a full item description.
    is_full_item = true,
    -- Fallback items are used as default items in empty slots.
    -- Untested but might be interesting for custom attachment slots.
    is_fallback_item = false,
    -- Show [only] in first person
    show_in_1p = true,
    only_show_in_1p = false,
    -- Unit of the attachment
    base_unit = "content/weapons/player/attachments/flashlights/flashlight_01/flashlight_01",
    -- Faction who can equip this item
    item_list_faction = "Player",
    -- Attach node within the item unit.
    -- Defaults to node 1 if attach node not found.
    attach_node = "ap_flashlight_01",
    -- Attachment structure
    attachments = {
        -- This special attachment makes skin patterns work on the unit.
        zzz_shared_material_overrides = {
            item = "",
            children = {},
        },
    },
    -- Resource dependencies - packages that need to be loaded for the item to work.
    -- I recommend adding all resoucre dependencies of the entire attachment structure.
    resource_dependencies = {
        ["content/weapons/player/attachments/flashlights/flashlight_01/flashlight_01"] = true,
    },
    -- Display name, used for localization in menus.
    display_name = "n/a",
    -- Unknown attributes
    tags = {
    },
    feature_flags = {
        "FEATURE_item_retained",
    },
    workflow_checklist = {
    },
    workflow_state = "RELEASABLE",
},
```
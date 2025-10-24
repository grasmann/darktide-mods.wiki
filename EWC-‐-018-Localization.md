# Localization

## Custom selection groups

Custom selection groups must be localized globally like so:

```lua
local mod = get_mod("your_plugin")

mod:add_global_localize_strings({
    loc_ewc_[your_custom_group] = {
        en = "My Slot",
    },
})
```

## Attachment slots

Attachment slots must be localized globally like so:

```lua
local mod = get_mod("your_plugin")

mod:add_global_localize_strings({
    loc_ewc_[your_slot_name] = {
        en = "My Slot",
    },
})
```

## Attachment names

Kitbash items can define a `display_name` parameter.
Attachment names must be localized globally like so:

```lua
local mod = get_mod("your_plugin")

mod:add_global_localize_strings({
    loc_my_attachment_name = {
        en = "My Slot",
    },
})
```

```lua
kitbashs = {
    [_item_ranged.."/some_group/my_attachment"] = {
        is_fallback_item = false,
        show_in_1p = true,
        base_unit = "content/characters/empty_item/empty_item",
        item_list_faction = "Player",
        only_show_in_1p = false,
        -- [...]
        display_name = "loc_my_attachment_name",
        name = _item_ranged.."/some_group/my_attachment",
        is_full_item = true,
        disable_vfx_spawner_exclusion = true,
    },
}
```
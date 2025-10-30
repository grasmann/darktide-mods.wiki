# Localization

## Custom selection groups

Attachment definitions can spefify a custom selection group. Custom selection groups must be localized globally like so:

```lua
local mod = get_mod("your_plugin")

mod:add_global_localize_strings({
    loc_ewc_[your_custom_group] = {
        en = "My Group",
    },
})
```

```lua
autogun_rifle_sight_01 = {
    replacement_path = _item_ranged.."/sights/autogun_rifle_sight_01",
    icon_render_unit_rotation_offset = {90, 0, -95},
    icon_render_camera_position_offset = {.035, -.1, .175},
    custom_selection_group = "your_custom_group",
},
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
        en = "My Attachment",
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
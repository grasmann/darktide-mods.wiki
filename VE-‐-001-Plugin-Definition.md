# Plugin Definition

In order to be loaded an extended weapon customization plugin needs to implement a table with the specific name `extended_weapon_customization_plugin`.

```lua
mod.extended_weapon_customization_plugin = {
    offsets = {
        -- List of weapon offsets.
    },
    animations = {
        -- List of weapon animations.
    },
    sounds = {
        -- List of weapon sounds.
    },
    backpacks = {
        -- List of backpack offsets.
    },
    momentum = {
        -- List of weapon momentums.
    },
    placements = {
        -- List of weapon placements.
    },
    placement_camera = {
        -- List of weapon placement cameras.
    },
}
```
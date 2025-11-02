# Damage Type Definition

Damage types can overwrite a some effects of weapons.

## Files

Sound effects: [player_character_sound_event_aliases](https://github.com/Aussiemon/Darktide-Source-Code/blob/master/scripts/settings/sound/player_character_sound_event_aliases.lua)

Muzzle flash effects can be found in the individual weapon templates.
See: [Weapon Templates](https://github.com/Aussiemon/Darktide-Source-Code/tree/master/scripts/settings/equipment/weapon_templates)

Player line effects: [player_line_effects](https://github.com/Aussiemon/Darktide-Source-Code/blob/master/scripts/settings/effects/player_line_effects.lua)

Gibbing settings: [gibbing_settings](https://github.com/Aussiemon/Darktide-Source-Code/blob/master/scripts/settings/gibbing/gibbing_settings.lua)

## Example

```lua
local GibbingSettings = mod:original_require("scripts/settings/gibbing/gibbing_settings")
local LineEffects = mod:original_require("scripts/settings/effects/line_effects")

local gibbing_types = GibbingSettings.gibbing_types
local gibbing_power = GibbingSettings.gibbing_power

damage_types = {
    metal_crushing_heavy = {
        gibbing_type = gibbing_types.crushing,
        gibbing_power = gibbing_power.infinite,
    },
    laser = {
        -- Gibbing settings
        gibbing_type = gibbing_types.laser,
        gibbing_power = gibbing_power.infinite,
        -- Line effect
        line_effect = LineEffects.lasbeam,
        -- Sounds
        play_ranged_shooting = "wwise/events/weapon/play_lasgun_p3_m2_fire_auto",
        stop_ranged_shooting = "wwise/events/weapon/stop_lasgun_p3_m2_fire_auto",
        ranged_pre_loop_shot = "wwise/events/weapon/play_lasgun_p3_m3_fire_single",
        -- Muzzle flash
        muzzle_flash = "content/fx/particles/weapons/rifles/lasgun/lasgun_muzzle_elysian",
        muzzle_flash_crit = "content/fx/particles/weapons/rifles/lasgun/lasgun_muzzle_elysian",
    },
}
```

## Optional parameters
### Gibbing
* gibbing_type `Overwrite gibbing type.`
* gibbing_power `Overwrite gibbing power.`
### Line effect
* line_effect `Overwrite line effect.`
### Sounds
* play_ranged_shooting
* play_ranged_shooting_aiming
* stop_ranged_shooting
* stop_ranged_shooting_aiming
* ranged_pre_loop_shot
* ranged_pre_loop_shot_aiming
### Muzzle
* muzzle_flash
* muzzle_flash_aiming
* muzzle_flash_crit
* muzzle_flash_crit_aiming
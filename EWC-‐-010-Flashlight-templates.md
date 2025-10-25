# Flashlight templates

## Game files

`scripts/settings/equipment/flashlight_templates.lua`

## Loading flashlight templates

Flashlight templates have their own table in the plugin table.

```lua
mod.extended_weapon_customization_plugin = {
    attachments = {
        -- List of weapon attachments.
    },
    fixes = {
        -- List of weapon fixes.
    },
    -- [...]
    flashlight_templates = {
        -- List of flashlight template definitions.
    },
}
```

## Flashlight template definition

Original flashlight templates and flicker templates can be found in the original game file: `scripts/settings/equipment/flashlight_templates.lua`

```lua
flashlight_template_name = {
    light = {
        first_person = {
            -- Original template parameters
            cast_shadows = true,
            color_temperature = 7300,
            ies_profile = "content/environment/ies_profiles/narrow/flashlight_custom_01",
            intensity = 2,
            spot_reflector = false,
            volumetric_intensity = 0.1,
            spot_angle = {
                max = 1.3,
                min = 0,
            },
            falloff = {
                far = 70,
                near = 0,
            },
            -- Optional custom color filter R G B
            -- 1, 0, 0 for red
            color_filter = vector3_box(1, 0, 0),
        },
        third_person = {
            -- Original template parameters
            cast_shadows = true,
            color_temperature = 7000,
            ies_profile = "content/environment/ies_profiles/narrow/flashlight_custom_01",
            intensity = 2,
            spot_reflector = false,
            volumetric_intensity = 0.6,
            spot_angle = {
                max = 0.9,
                min = 0,
            },
            falloff = {
                far = 30,
                near = 0,
            },
            -- Optional custom color filter R G B
            -- 1, 0, 0 for red
            color_filter = vector3_box(1, 0, 0),
        },
    },
    -- In extended weapon customization context flicker can be a string.
    -- Extended weapon customization will try to pull the original flicker template.
    -- It can also be a table defining a custom flicker template.
    flicker = "led_flicker",
},
```

## Example of original flashlight template

```lua
flashlight_templates.default = {
    light = {
        first_person = {
            cast_shadows = true,
            color_temperature = 8000,
            ies_profile = "content/environment/ies_profiles/narrow/flashlight_custom_02",
            intensity = 12,
            spot_reflector = false,
            volumetric_intensity = 0.1,
            spot_angle = {
                max = 1.1,
                min = 0,
            },
            falloff = {
                far = 70,
                near = 0,
            },
        },
        third_person = {
            cast_shadows = true,
            color_temperature = 8000,
            ies_profile = "content/environment/ies_profiles/narrow/flashlight_custom_02",
            intensity = 12,
            spot_reflector = false,
            volumetric_intensity = 0.6,
            spot_angle = {
                max = 0.8,
                min = 0,
            },
            falloff = {
                far = 30,
                near = 0,
            },
        },
    },
    flicker = {
        chance = 0.35,
        fade_out = true,
        frequence_multiplier = 2,
        min_octave_percentage = 0.25,
        octaves = 8,
        persistance = 3,
        duration = {
            max = 3,
            min = 2,
        },
        interval = {
            max = 30,
            min = 15,
        },
    },
}
```
# Sight Offsets

Sight offsets are defined in the form of fixes for specific weapons.

## Sight offset fix definition

```lua
{
    attachment_slot = "sight_offset",
    requirements = {
        sight = {
            has = scopes,
        },
        receiver = {
            has = infantry_receivers,
        },
    },
    fix = {
        offset = {
            position = vector3_box(0, -.05, -.034),
            rotation = vector3_box(0, 0, 0),
            custom_fov = 32.5,
            aim_scale = .5,
            fov = 25,
        },
    },
},
```

### Required parameters
* attachment_slot `This is the attachment slot this fix applies to.`
* fix `The definition of the fix to be applied.`

### Optional parameters
* requirements `A list of requirements for this fix.`
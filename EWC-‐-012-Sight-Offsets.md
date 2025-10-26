# Sight Offsets

Sight offsets are defined in the form of fixes for specific weapons.

## Sight offset fix definition

```lua
{
    attachment_slot = "sight_offset",
    requirements = {
        -- Requirement definition.
    },
    fix = {
        offset = {
            -- Offset definition.
        },
    },
},
```

### Required parameters
* attachment_slot `This is the attachment slot this fix applies to.`
* fix `The definition of the fix to be applied.`

### Optional parameters
* requirements `A list of requirements for this fix.`

## Fix.Offset

Offset defines relative position and rotation of the weapon when aiming.

```lua
offset = {
    -- Position and rotation offsets.
    position = vector3_box(0, 0, .0325),
    rotation = vector3_box(0, 0, 0),
    -- Fov on weapon to achieve zoom effect for scopes.
    custom_fov = 32.5,
    -- Shrink down sight along direction of weapon when aiming.
    aim_scale = .5,
    -- Fov in world to achieve zoom effect for scopes.
    fov = 25,
},
```

### Optional parameters
* position `Defaults to Vector3.zero().`
* rotation `Defaults to Quaternion.identity().`
* custom_fov `Overwrites weapon fov value for zoom effects.`
* aim_scale `Change scale of sight along direction of weapon when aiming.`
* fov `Change fov in world when aiming.`

## Example of scope sight offset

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
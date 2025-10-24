# Fix Definitions

Fixes can:
* be used to modify position, rotation and scale of an attachment.
* have requirements for contextual application.
* hide parts of attachments.
* automatically attach or detach attachments

```lua
{
    attachment_slot = my_attachment_slot,
    requirements = {
        receiver = {
            has = braced_receivers,
        },
        barrel = {
            missing = braced_barrels,
        }
    },
    fix = {
        offset = {
            position = vector3_box(0, 0, .0325),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
```

## Required parameters
* attachment_slot `This is the attachment slot this fix applies to.`
* fix.offset `Offset for the attachment; position, rotation, parent node, scale.`

## Optional parameters
* randomization_requirement
* alternate_fire_override
* crosshair_type
* custom_selection_group
* flashlight_template
* flashlight_attachment_slot

# Fix Requirements

```lua
requirements = {
    receiver = {
        has = braced_receivers,
    },
    barrel = {
        missing = braced_barrels,
    }
},
```

```lua
{
    attachment_slot = "barrel",
    requirements = {
        receiver = {
            has = braced_receivers,
        },
        barrel = {
            missing = braced_barrels,
        }
    },
    fix = {
        offset = {
            position = vector3_box(0, 0, .0325),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
{
    attachment_slot = "barrel",
    requirements = {
        receiver = {
            missing = braced_receivers,
        },
        barrel = {
            has = braced_barrels,
        }
    },
    fix = {
        offset = {
            position = vector3_box(0, 0, -.0325),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
```
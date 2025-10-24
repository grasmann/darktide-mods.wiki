# Weapon Fixes

Fixes can:
* be used to modify position, rotation and scale of an attachment.
* have requirements for contextual application.
* hide parts of attachments.
* automatically attach or detach attachments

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
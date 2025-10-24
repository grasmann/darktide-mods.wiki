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
        -- Requirement definition
    },
    fix = {
        -- Fix definition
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

# Fix Offset

```lua
offset = {
    position = vector3_box(0, 0, .0325),
    rotation = vector3_box(0, 0, 0),
    scale = vector3_box(1, 1, 1),
    node = 1,
},
```

# Fix Requirements

The fix requirements
* are defined as a table with sub-tables for attachment slots.
* query defined attachment slots for certain attachment names / attachment name lists.
* can query the current weapon if it `has` a certain attachment / an attachment in a name list or is `missing` it.

```lua
requirements = {
    -- Check if weapon has any of the braced autogun receivers
    receiver = {
        has = "autogun_rifle_ak_receiver_01|autogun_rifle_ak_receiver_02|autogun_rifle_ak_receiver_03|autogun_rifle_ak_receiver_ml01",
    },
    -- Check if weapon does NOT have any of the braced autogun barrels
    barrel = {
        missing = "autogun_rifle_barrel_ak_01|autogun_rifle_barrel_ak_02|autogun_rifle_barrel_ak_03|autogun_rifle_barrel_ak_04|autogun_rifle_barrel_ak_05|autogun_rifle_barrel_ak_06|autogun_rifle_barrel_ak_07|autogun_rifle_barrel_ak_08|autogun_rifle_barrel_ak_ml01",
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
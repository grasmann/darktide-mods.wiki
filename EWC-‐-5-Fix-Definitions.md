# Fix Definitions

Fixes can:
* be used to modify position, rotation and scale of an attachment.
* have requirements for contextual application.
* hide parts of attachments.
* automatically attach or detach attachments

### Required parameters
* attachment_slot `This is the attachment slot this fix applies to.`
* fix `The definition of the fix to be applied.`

### Optional parameters
* requirements `A list of requirements for this fix.`

```lua
{
    attachment_slot = my_attachment_slot,
    requirements = {
        -- Requirement definitions.
    },
    fix = {
        -- Fix definitions.
    },
},
```

***

## Fix Definition

```lua
fix = {
    attach = {
        -- Attach definitions.
    },
    hide = {
        -- Hide definitions.
    },
    offset = {
        -- Offset definitions.
    },
},
```

### Required parameters
* attachment_slot `This is the attachment slot this fix applies to.`
* fix `The definition of the fix to be applied.`

### Optional parameters
* only_in_ui `This fix is only applied in UI context.`
* disable_in_ui `This fix is disabled in UI context.`

***

## Fix.Offset

Offset defines position, rotation and scale in relation to the node in the parent attachment.

```lua
offset = {
    position = vector3_box(0, 0, .0325),
    rotation = vector3_box(0, 0, 0),
    scale = vector3_box(1, 1, 1),
    node = 1,
},
```

### Optional parameters
* position `Defaults to Vector3.zero().`
* rotation `Defaults to Quaternion.identity().`
* scale `Defaults to Vector3.one().`
* node `Defaults to 1.`

***

## Fix.Attach

Attach provides the possibility to contextually modify other attachment slots.

```lua
attach = {
    attachment_slot = attachment_name,
},
```

### Required parameters
* attachment_slot `The specified attachment slot will be changed to the specified attachment.`

***

## Fix.Hide

Hide provides the possibility to hide parts of an attachment.

```lua
hide = {
    mesh = 1,
    node = {2, 3},
},
```

### Optional parameters
* mesh `Can be a number or a table of numbers.`
* node `Can be a number, string or list of numbers or strings.`

***

# Fix Requirements

The fix requirements:
* are defined as a table with sub-tables for attachment slots.
* query defined attachment slots for certain attachment names / attachment name lists.
* can query the current weapon if it `has` a certain attachment / an attachment in a name list or is `missing` it.

```lua
requirements = {
    -- Check if weapon has any of the braced autogun receivers ( list for example incomplete ).
    receiver = {
        has = "autogun_rifle_ak_receiver_01|autogun_rifle_ak_receiver_02|autogun_rifle_ak_receiver_03",
    },
    -- Check if weapon does NOT have any of the braced autogun barrels ( list for example incomplete ).
    barrel = {
        missing = "autogun_rifle_barrel_ak_01|autogun_rifle_barrel_ak_02|autogun_rifle_barrel_ak_03",
    }
},
```

***

# Requirements Example

The autogun receivers and barrels are incompatible without a fix.
When a braced autogun barrel is combined with a non-braced receiver they don't fit.
### 
So, we have two fixes here.
* One fix moves the barrel up when a braced receiver is used with a non-braced barrel.
* The other fix moves the barrel down when a non-braced receiver is used with a braced barrel.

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

***

# Attach Example

We want to give the stub revolver a rail depending on it having a reflex sight equipped.
### 
So, we have two fixes here.
* One fix attaches the laspistol rail when a reflex sight is attached.
* The other fix attaches the ( invisible ) stub revolver rail when NO reflex sight is attached.

```lua
{attachment_slot = "rail",
    requirements = {
        sight = {
            has = reflex_sights,
        },
    },
    fix = {
        attach = {
            rail = "lasgun_pistol_rail_01",
        },
        offset = {
            position = vector3_box(0, -.07, .01),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
{attachment_slot = "rail",
    requirements = {
        sight = {
            missing = reflex_sights,
        },
    },
    fix = {
        attach = {
            rail = "stubgun_pistol_rail_off",
        },
        offset = {
            position = vector3_box(0, -.07, .01),
            rotation = vector3_box(0, 0, 0),
            scale = vector3_box(1, 1, 1),
            node = 1,
        },
    },
},
```
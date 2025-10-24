# Localization

## Attachment slots

Attachment slots must be localized globally like so:

```lua
local mod = get_mod("your_plugin")

mod:add_global_localize_strings({
    loc_ewc_[your_slot_name] = {
	en = "EWC Base Additions",
    },
})
```
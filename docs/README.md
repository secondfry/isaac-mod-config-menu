# Yet Another Mod Config Menu API

YAMCM exposes the Mod Config Menu API to Lua mods in vanilla Repentance+. Use dot calls such as
`menu.AddSetting(...)`. `MCM`, `ModConfigMenu`, `InputHelper`, `ScreenHelper`, and `FilepathHelper`
refer to the same table when YAMCM owns the menu. `require("scripts.modconfig")` also returns that
table. `ModConfigMenuData` initially points to its `MenuData` array.

- [Config-backed settings][settings] covers `AddKeyboardSetting` and the other typed helpers.
- [Menu structure and raw rows][rows] covers categories, tabs, `AddSetting`, callbacks, and row fields.
- [Quick start][quick-start] builds a settings page with a toggle, a choice, a slider, and persistence.
- [Runtime and compatibility][runtime] covers focus, visibility, persistence, input, screen,
  rendering, file paths, globals, and deprecated members.

If the menu dependency is optional, resolve the global at registration time. ReHUD uses this
pattern and delays registration until an available menu can accept its rows. Keep your own
registration guard because registering the same setting twice appends two rows.

```lua
local registered = false
local function registerMenu()
    if registered then return end
    local menu = (MCM and MCM.AddSetting and MCM) or ModConfigMenu
    if not menu then return end
    menu.AddText("Example Mod", "Settings for Example Mod")
    registered = true
end

registerMenu()
mod:AddCallback(ModCallbacks.MC_POST_GAME_STARTED, registerMenu)
```

Use a typed helper if the menu should own and persist the value. Use a raw row with a getter and
an `OnChange` callback if your mod already owns the value. Option types should come from
`menu.OptionType` so the same registration code can work with other MCM providers.

The compatibility behavior comes from the clean-room research on Mod Config Menu Impure 2.4,
with a follow-up on Impure 2.05's `AddPopup`. This reference describes the behavior shipped by
YAMCM, with call patterns from its own page and other mods. The [API tests][api-tests] exercise
argument shifting, registration, key names, and saves. The [dependent tests][dependent-tests]
exercise installed EID, MinimapAPI, and Completion Marks code.

[rows]: menu-rows.md
[quick-start]: quick-start.md
[settings]: settings.md
[runtime]: runtime.md
[api-tests]: ../tests/test_api.lua
[dependent-tests]: ../tests/test_dependents.lua

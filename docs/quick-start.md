# Quick start

This example adds a settings page with a toggle, a three-way choice, and a slider in vanilla
Repentance+. Put the first Lua block in `main.lua` of a new mod and enable it alongside YAMCM. Start
a run and open the menu in a cleared room with **L** (the default key). Select **Room Overlay
Example**, then the **Overlay** tab to try the rows.

## Build a page with mod-owned settings

Use raw rows when your mod owns the settings. The example stores a boolean, a style name, and an
opacity step. It saves on edit through the mod's own save data and reloads the active slot at
game start, including Continue. Give the category a name unique to your mod.

```lua
local category = "Room Overlay Example"
local tab = "Overlay"
local mod = RegisterMod(category, 1)
local json = require("json")

local styles = { "Compact", "Standard", "Detailed" }
local defaults = { enabled = true, style = styles[1], opacity = 7 }
local settings = { enabled = defaults.enabled, style = defaults.style, opacity = defaults.opacity }
local registered = false

local function getStyleIndex(style)
    for index, name in ipairs(styles) do
        if name == style then return index end
    end
end

local function loadSettings()
    settings.enabled = defaults.enabled
    settings.style = defaults.style
    settings.opacity = defaults.opacity
    if not mod:HasData() then return end

    local ok, saved = pcall(json.decode, mod:LoadData())
    if not ok or type(saved) ~= "table" then return end
    if type(saved.enabled) == "boolean" then settings.enabled = saved.enabled end
    if getStyleIndex(saved.style) then settings.style = saved.style end
    if math.type(saved.opacity) == "integer" and saved.opacity >= 0 and saved.opacity <= 10 then
        settings.opacity = saved.opacity
    end
end

local function saveSetting(name, value)
    settings[name] = value
    mod:SaveData(json.encode(settings))
end

local function registerMenu()
    if registered then return end
    local menu = (MCM and MCM.AddSetting and MCM) or ModConfigMenu
    if not menu then return end

    menu.AddTitle(category, tab, "Room Overlay")
    menu.AddText(category, tab, "Display options")
    menu.AddSpace(category, tab)
    menu.AddSetting(category, tab, {
        Type = menu.OptionType.BOOLEAN,
        Default = defaults.enabled,
        CurrentSetting = function() return settings.enabled end,
        Display = function() return "Overlay: " .. (settings.enabled and "On" or "Off") end,
        OnChange = function(enabled) saveSetting("enabled", enabled) end,
        Info = "Show the room overlay.",
    })
    menu.AddSetting(category, tab, {
        Type = menu.OptionType.NUMBER,
        Minimum = 1,
        Maximum = #styles,
        Default = getStyleIndex(defaults.style),
        CurrentSetting = function() return getStyleIndex(settings.style) end,
        Display = function() return "Style: " .. settings.style end,
        OnChange = function(index) saveSetting("style", styles[index]) end,
        Info = "Choose the amount of detail to show.",
    })
    menu.AddSetting(category, tab, {
        Type = menu.OptionType.SCROLL,
        Default = defaults.opacity,
        CurrentSetting = function() return settings.opacity end,
        Display = function() return "Opacity: $scroll" .. settings.opacity end,
        OnChange = function(step) saveSetting("opacity", step) end,
        Info = "Set the opacity from 0 to 10.",
    })
    registered = true
end

registerMenu()
mod:AddCallback(ModCallbacks.MC_POST_GAME_STARTED, function()
    loadSettings()
    registerMenu()
end)
```

`CurrentSetting` reads each live value. `OnChange` writes it to the mod's settings and saves it.
The style row uses a numeric index for menu navigation and stores the selected name in JSON.
When rendering an overlay, your mod can use `settings.opacity / 10` for alpha. The example
provides the settings page and leaves rendering to the mod.

The registration guard keeps rows from being added again at each game start. Registration retries at
game start if the menu was missing at mod load. Each load resets to defaults before applying
valid saved fields, so an empty slot starts fresh. Try changing the values, then use Exit &
Continue to check that they were restored.

`SaveData` stores the example's entire settings table. If your mod also saves run data or other
state, put the settings inside its existing save object and call its existing save function.
See [raw row fields][row-fields] for more options and [menu integration][reference] for load order.

[row-fields]: menu-rows.md#row-fields
[reference]: README.md

## Let YAMCM own the settings

For a page whose settings YAMCM saves, use this version of `main.lua`. The helpers create the
same three controls and store their values in `Config`. The getter uses defaults until the menu
is available, then reads the current slot's values whenever your mod calls it.

```lua
local category = "Room Overlay Example"
local tab = "Overlay"
local mod = RegisterMod(category, 1)
local styles = { "Compact", "Standard", "Detailed" }
local defaults = { enabled = true, style = 1, opacity = 7 }
local registeredMenu

local function registerMenu()
    if registeredMenu then return end
    local menu = (MCM and MCM.AddSetting and MCM) or ModConfigMenu
    if not menu then return end

    menu.AddBooleanSetting(category, tab, "enabled", defaults.enabled, "Overlay",
        { [true] = "On", [false] = "Off" }, "Show the room overlay.")
    menu.AddNumberSetting(category, tab, "style", 1, #styles, 1, defaults.style, "Style", styles,
        "Choose the amount of detail to show.")
    menu.AddScrollSetting(category, tab, "opacity", defaults.opacity, "Opacity",
        "Set the opacity from 0 to 10.")
    registeredMenu = menu
end

-- Call this from your overlay's update or render callback.
local function getOverlaySettings()
    local config = (registeredMenu and registeredMenu.Config[category]) or defaults
    return config.enabled, styles[config.style], config.opacity / 10
end

registerMenu()
mod:AddCallback(ModCallbacks.MC_POST_GAME_STARTED, registerMenu)
```

YAMCM saves these values per slot. The style is stored as a numeric index and mapped to a name
by the getter, which also converts the opacity step to alpha between 0 and 1. See the
[Config-backed settings][helpers] reference for helper defaults and [configuration and saves][saves]
for when YAMCM loads and writes values.

[helpers]: settings.md
[saves]: runtime.md#configuration-and-saves

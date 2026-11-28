# Config-backed settings

The typed helpers append a [menu row][rows] and return that same table. They set `row.Attribute`
and `row.Default`, record the default in `menu.ConfigDefault[category][attribute]`, and seed
`menu.Config[category][attribute]` if the value is missing. `row.CurrentSetting()` reads the current
value. `row.OnChange(value)` writes it, and YAMCM includes it in the menu's per-slot save. Tabs group
rows visually. All tabs under one category share the same attribute namespace.

Use string category, tab, and attribute names for interoperable calls and stable save keys. Keep
the category and attribute stable when changing the label shown to players. Read from `menu.Config`
when using a value because loading a save replaces that table.

To apply a side effect when the player edits a helper row, wrap its `OnChange` and call the existing
handler first, as [YAMCM's own rows][builtin] do. Registration and save loading update the value
directly in `Config`, bypassing the callback. If your mod needs to apply the value immediately,
read the current `menu.Config` and apply it after registration and again after YAMCM loads the
active slot at game start.

The signatures below use brackets for optional arguments. Every helper decides whether the tab
slot exists by testing whether argument 3 is a string. With a string label and an omitted default,
pass `nil` for the tab if you want `Uncategorized`. Omit a type-shifted default, step, or device
flag entirely. Putting `nil` in one of those slots can shift it into the following field.

[rows]: menu-rows.md
[builtin]: ../scripts/builtin.lua

## `AddKeyboardSetting`

```text
menu.AddKeyboardSetting(category, [subcategory,] attribute, [defaultKey,]
    displayText, [showDevice,] [info, [color]]) --> row
```

- `color` uses the [raw row `Color` format][fields].
- `defaultKey` is a numeric `Keyboard.KEY_*` code. Omit it or pass `-1` for an unbound default.
- `displayText` is the label prefix. A bound key displays as `Toggle overlay: G`, an unbound key
  as `Toggle overlay: None`. A numeric code with no key name displays as `Unknown key`.
- `info` uses the [raw row `Info` format][fields].
- `showDevice` is an optional boolean. `true` appends ` (keyboard)` to the row label.

YAMCM recognizes a subcategory when the third argument is a string. After that shift, it recognizes
the default only if it is a number and `showDevice` only if it is a boolean. For example,
`menu.AddKeyboardSetting("Example Mod", nil, "overlayKey", "Toggle overlay", "Toggles the overlay.")`
creates an unbound row in `Uncategorized` with help text and no device suffix.

The returned row has type `KEYBIND_KEYBOARD`, a binding popup, `PopupGfx = PopupGfx.WIDE_SMALL`,
and `PopupWidth = 280`. Select or Right opens the popup. A captured key sets its numeric code.
Back or Left clears the binding, or restores the default if `row.NoUnbind` is true. The helper
stores `-1` when its `OnChange` receives `nil`. The normal reset command restores the default.
Some menu-navigation inputs are consumed by the popup before keyboard capture.

```lua
local row = menu.AddKeyboardSetting("Example Mod", "Controls", "overlayKey",
    Keyboard.KEY_G, "Toggle overlay", true, "Toggles the overlay in a room.")

-- During gameplay input handling:
local key = menu.Config["Example Mod"].overlayKey
if not menu.IsVisible and key and key >= 0 and menu.KeyboardTriggered(key) then
    toggleOverlay()
end
```

The helper records a binding and supplies a menu editor. Your mod owns the gameplay action and
decides when to poll. [Wheelchair][wheelchair] and [Opening Presets][opening-presets] register
bindings with a named tab, numeric defaults, and `showDevice = true`. They then read the binding
from `MCM.Config` when using it. [Co-Op Enhanced][coop-registration] also registers a helper
row and [reads the value at use time][coop-input]. Its `IsOpenMenuKeybind` row marker has no
effect in YAMCM.

EID and MinimapAPI use raw `KEYBIND_KEYBOARD` and `KEYBIND_CONTROLLER` rows
with `CurrentSetting` and `OnChange` tied to their own config. They build the label from the
`InputHelper` name tables and customize the binding popup. EID stores `-1` when cleared, while
MinimapAPI restores Enter for its keyboard binding. Their menu code is exercised by the
[dependent tests][dependent-tests]. YAMCM itself uses `AddKeyboardSetting` for its open-menu and
reset keys, setting `NoUnbind` on the open-menu row. See the [built-in registration][built-ins].

[fields]: menu-rows.md#row-fields
[wheelchair]: https://github.com/AvailableForTheWorld/isaac-wheelchair/blob/dfb969fe913eca83261b006963e78db9f45b64b1/mods/wheelchair/content/main.lua#L44-L123
[opening-presets]: https://github.com/AvailableForTheWorld/isaac-wheelchair/blob/dfb969fe913eca83261b006963e78db9f45b64b1/mods/opening-presets/content/main.lua#L31-L65
[coop-registration]: https://github.com/Xxnobody/Binding-of-Isaac-Coop-Enhanced/blob/3f020ef49109874a2ec945028c4646d1b25713c0/CoopEnhanced/CoopHUD/config.lua#L532-L541
[coop-input]: https://github.com/Xxnobody/Binding-of-Isaac-Coop-Enhanced/blob/3f020ef49109874a2ec945028c4646d1b25713c0/CoopEnhanced/CoopHUD/main.lua#L313-L317
[dependent-tests]: ../tests/test_dependents.lua
[built-ins]: ../scripts/builtin.lua

## `AddControllerSetting`

```text
menu.AddControllerSetting(category, [subcategory,] attribute, [defaultButton,]
    displayText, [showDevice,] [info, [color]]) --> row
```

The same rules apply with `Controller` button codes, `KEYBIND_CONTROLLER`, and a controller
capture popup. For example, use `Controller.STICK_LEFT` for a left-stick click. A mapped code
displays its button name, an unmapped nonnegative code displays `Unknown button`, and `showDevice`
adds ` (controller)`. The unbound sentinel is `-1` here too. A controller button code identifies
a button, while a controller index identifies the device to poll.

[Wheelchair][wheelchair-controller] registers a right-trigger default, reads the current binding
from `MCM.Config`, and skips negative codes before polling the player's controller index.

[wheelchair-controller]: https://github.com/AvailableForTheWorld/isaac-wheelchair/blob/dfb969fe913eca83261b006963e78db9f45b64b1/mods/wheelchair/content/main.lua#L61-L123

## `AddBooleanSetting`

```text
menu.AddBooleanSetting(category, [subcategory,] attribute, [default,]
    displayText, [proxies,] [info, [color]]) --> row
```

Creates a `BOOLEAN` row. A boolean `default` is used as given. A missing or non-boolean argument
in that position shifts later arguments and defaults to `false`. The row displays `label: true`
or `label: false`, or a proxy label keyed by the boolean value.

```lua
menu.AddBooleanSetting("Example Mod", "showOverlay", true, "Overlay",
    { [true] = "On", [false] = "Off" }, "Show the room overlay.")
```

For both boolean and number rows, supply help text when passing a proxy table. The overload keeps
the proxy slot if it sees a table followed by a non-`nil`, non-userdata argument. A lone table in
that position becomes `Info`, which supports passing an array of help lines. Missing or false
proxy entries fall back to the stored value. Completion Marks uses a short boolean call with a
numeric label and a help string. The helper shifts the numeric label past the missing default, so
its initial `Display()` returns `74: false`. Completion Marks then replaces the returned row's
`Display` and `OnChange` with its own functions. See the [compatibility tests][api-tests].

[api-tests]: ../tests/test_api.lua

## `AddNumberSetting`

```text
menu.AddNumberSetting(category, [subcategory,] attribute, minimum, maximum,
    [modifyBy,] default, displayText, [proxies,] [info, [color]]) --> row
```

Creates a `NUMBER` row. Bounds, step, and default fall back to `0`, `10`, `1`, and `0`
respectively when absent. Use a string label when omitting `modifyBy`. After resolving the tab,
a string in the default slot triggers the shift that puts the numeric default back in place.
Pass explicit bounds and a default for predictable calls. Number proxies map stored values to
display labels and use the same argument detection as boolean proxies.

```lua
menu.AddNumberSetting("Example Mod", "opacity", 0, 10, 7, "Overlay opacity")
```

For a list of named choices, use an integer step of `1` and a table of labels keyed by stored value.
The following row stores `2` by default and displays `Overlay detail: Standard`. Include the help
string after the proxy table so the helper recognizes its proxy argument.

```lua
menu.AddNumberSetting("Example Mod", "overlayDetail", 1, 3, 1, 2, "Overlay detail",
    { [1] = "Compact", [2] = "Standard", [3] = "Detailed" }, "Choose how much detail the overlay shows.")
```

## `AddScrollSetting`

```text
menu.AddScrollSetting(category, [subcategory,] attribute, [default,]
    displayText, [info, [color]]) --> row
```

Creates a `SCROLL` row with integer steps from 0 to 10. It uses a numeric default when present
and otherwise shifts the label and defaults to `0`. The helper returns a label containing the
`$scrollN` drawing marker and alternates the slider art between calls.

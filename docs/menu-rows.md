# Menu structure and raw rows

`MenuData` contains categories in registration order. Each category has `Name`, optional `Info`
and `IsOld`, and a `Subcategories` array. Each subcategory has `Name`, optional `Info`, and an
`Options` array of row tables. Names match exactly, including case and trailing spaces. Pass names
or numeric indexes to the registry functions. Use names for lookups that must survive removals,
because removing an array entry shifts subsequent indexes. Alphabetical display order leaves
`MenuData` in registration order. Existing mods such as Treasure Room Start write category tables
directly. The registry functions handle creating the intermediate tables for you.

## Registry methods

The category name appears in the list on the left, and its subcategories appear as tabs above the
options. Omit the tab or pass `nil` to use `Uncategorized` when adding or removing rows. A category
with only this tab opens straight into its options. Removing registry entries leaves helper values
and defaults in `Config` and `ConfigDefault` available.

TimeMachine Fixed looks up and rebuilds a category. Stats+ removes and recreates its category,
then adds labels, spacing, and custom rows. ReHUD registers custom rows that edit its own settings.
See the [registry implementation][registry] and [dependent tests][dependent-tests].

[registry]: ../scripts/registry.lua
[dependent-tests]: ../tests/test_dependents.lua

### `AddSetting`

`AddSetting(category, [subcategory,] row)`

Appends and returns the supplied [row table][setting-row]. Creates the category and tab if needed.

[setting-row]: #row-fields

### `AddSpace`

`AddSpace(category, [subcategory])`

Adds and returns a `SPACE` row.

### `AddText`

`AddText(category, [subcategory,] text, [color])`

Adds and returns a `TEXT` row with `NoCursorHere = true`. Pass a string or [display function][text-display]
for `text`. If the fourth argument is `nil` and the third argument is neither a string nor a function,
the second argument supplies the text and the third supplies the color. This supports calls such as
`AddText(category, text)` and `AddText(category, text, {1, 1, 1})`.

[text-display]: #row-fields

### `AddTitle`

`AddTitle(category, [subcategory,] text, [color])`

Adds and returns a `TITLE` row with `NoCursorHere = true`. Its arguments follow [AddText][addtext].

[addtext]: #addtext

### `GetCategoryIDByName`

`GetCategoryIDByName(name)`

Returns the category index or `nil`. An existing numeric index resolves to itself.

### `GetSubcategoryIDByName`

`GetSubcategoryIDByName(category, subcategory)`

Returns the tab index or `nil`, including when the category is missing.

### `RemoveCategory`

`RemoveCategory(name)`

Removes the category and its rows. Returns whether a category was removed.

### `RemoveSetting`

`RemoveSetting(category, [subcategory,] key)`

Removes the last row whose `Attribute` equals `key`, or the last matching `Display` if no attribute
matches. It compares the `Display` field itself, without calling it. Returns whether a row was removed.

### `RemoveSubcategory`

`RemoveSubcategory(category, subcategory)`

Removes the tab and its rows. Returns whether a tab was removed.

### `SetCategoryInfo`

`SetCategoryInfo(name, info)`

Sets help text through [UpdateCategory][update-category] and creates the category if needed. Returns `nil`.

[update-category]: #updatecategory

### `UpdateCategory`

`UpdateCategory(name, [data])`

Creates or updates the category. A supplied `data.Name` takes precedence. Copies truthy `Info` and `IsOld`
from the [category fields][category-fields]. `IsOld` uses the warning color for the category help text.
Returns `nil`.

[category-fields]: #menudata-shape

### `UpdateSubcategory`

`UpdateSubcategory(category, subcategory, [data])`

Creates either level as needed. Applies supplied `Name` and non-`nil` `Info` from the [tab fields][tab-fields].
Returns `nil`.

[tab-fields]: #menudata-shape

## MenuData shape

The nested table shows how a category contains tabs and how each tab contains rows. Pass an individual
row to [AddSetting][add-setting] and the registry creates the enclosing tables as needed.

```lua
local menuData = {
    {
        Info = "Shown while the category is focused.", -- Optional category help text
        Name = "Example Mod", -- Category name
        Subcategories = {
            {
                Info = "Shown while the tab is focused.", -- Optional tab help text
                Name = "General", -- Tab name
                Options = {
                    { Display = "Welcome", NoCursorHere = true, Type = menu.OptionType.TEXT },
                },
            },
        },
    },
}
```

The optional category field `IsOld` controls its help text color. Use `Name`, `Info`, and `IsOld` in
category updates and `Name` and `Info` in tab updates. Add rows through the registry methods. See
the [row fields][shape-row-fields] and [callbacks][shape-row-callbacks] for an editable row's options.

[add-setting]: #addsetting
[shape-row-fields]: #row-fields
[shape-row-callbacks]: #row-callbacks

## Option types

Use members of `menu.OptionType` for `row.Type`.

| Name | Value | Editing behavior |
| --- | ---: | --- |
| `TEXT` | 1 | Display label. A selectable raw row can open a popup or run `OnSelect`. |
| `SPACE` | 2 | Reserves a blank slot and skips cursor selection. |
| `SCROLL` | 3 | Slider with integer values 0–10, clamped at the ends. |
| `BOOLEAN` | 4 | Left, Right, or Select toggles the value. |
| `NUMBER` | 5 | Left subtracts the step. Right or Select adds it. |
| `KEYBIND_KEYBOARD` | 6 | Right or Select opens keyboard capture. |
| `KEYBIND_CONTROLLER` | 7 | Right or Select opens controller capture. |
| `TITLE` | 8 | Display label. `AddTitle` makes it non-selectable. |

Rows with an unknown type or a missing `Display` are skipped by the renderer and cursor. A
`SCROLL` row displays its slider after the label when there is no explicit marker. `$scrollN`,
where `N` is digits, can position the slider within display text.

## Row fields

- `AltSlider` — Selects the alternate slider art.
- `Attribute` — Identifier used by `RemoveSetting`. Typed helpers supply the config attribute here.
- `CapturesResetKey` — Lets the reset key reach capture in this row's binding popup. Used by YAMCM's reset
  binding.
- `Color` — Array `{red, green, blue}` with components from 0 to 1. Row focus still controls opacity.
- `CurrentSetting` — A value or a zero-argument getter. A change overwrites a plain value. With a getter, the
  menu calls `OnChange`.
- `Default` — Value or zero-argument getter used by reset. Applies to boolean, number, scroll, and keybind
  rows. An absent or unchanged default skips the change.
- `Display` — Label or `function(highlighted, inOptions, rowPosition)` returning the label. `rowPosition` is a
  screen `Vector`.
- `HideControls` — Boolean or zero-argument getter. Hides the corner control prompts while focused.
- `Info` — Help for the focused row. Accepts a string, array of lines, or zero-argument function returning
  either. Category and tab `Info` work the same way.
- `Maximum` — Upper bound for a number row.
- `Minimum` — Lower bound for a number row.
- `ModifyBy` — Number step, which defaults to `1`. After adding or subtracting the step, the menu rounds
  the resulting value down for an integer step or to three decimal places for a fractional step. It then
  applies the bounds. With a step of `1` and bounds of `0` to `10`, pressing Right at `1.75` gives `2`.
- `NoCursorHere` — Boolean or zero-argument getter. Makes a drawn row non-selectable.
- `NoLoopFromMaxMin` — Clamp a number at its bounds. By default it wraps between bounds.
- `NoUnbind` — Back or Left in a keybind popup uses `Default` instead of clearing. Otherwise a scalar
  `CurrentSetting` receives `-1`.
- `Popup` — Popup body in the same formats as `Info`. A keybind without this field uses the built-in binding
  prompt.
- `PopupGfx` — Popup spritesheet path. Defaults to `PopupGfx.THIN_SMALL`.
- `PopupWidth` — Popup text wrap width. Defaults to `180`.
- `Rerun` — Warns after a value change on a row without `Popup`. Clears on the next game start,
  including Continue.
- `Restart` — Warns after a value change on a row without `Popup`. Clears when the game restarts.
- `ShowOffset` — Boolean or zero-argument getter. Draws the HUD offset markers while focused.
- `ShowStrikeout` — Boolean or zero-argument getter. Draws a line through the label.
- `Sound` — Change sound. Defaults to `SoundEffect.SOUND_PLOP`. Negative values suppress it.
- `Type` — Numeric member of `OptionType`.

`Display` runs once per rendered frame for each drawn row in the visible window of the active
category and tab. `highlighted` identifies the row with the cursor. `inOptions` tells you whether
focus has entered the options list. EID uses the rendering callback to track which of its tabs is
on screen. `Info` and `Popup` are word-wrapped and accept `$newline` as a separator.

`menu.PopupGfx` maps `THIN_SMALL`, `THIN_MEDIUM`, `THIN_LARGE`, `WIDE_SMALL`, `WIDE_MEDIUM`, and
`WIDE_LARGE` to spritesheet paths. See [navigation][nav] and [rendering][render] for the field
consumers.

[nav]: ../scripts/navigation.lua
[render]: ../scripts/render.lua

## Row callbacks

- `OnChange(newValue)` — Receives the changed value for a getter-backed row. A raw keybind receives `nil` on
  clear.
- `OnSelect()` — Runs on Right or Select for a selectable text/title row without a popup, or when the player
  confirms its popup. Back or Left cancels an ordinary popup.

## Raw keybind example

This follows the EID and MinimapAPI pattern of keeping the binding in the mod's own configuration.

```lua
menu.AddSetting("Example Mod", "Controls", {
    Type = menu.OptionType.KEYBIND_KEYBOARD,
    Attribute = "overlayKey",
    Default = Keyboard.KEY_G,
    CurrentSetting = function() return config.overlayKey end,
    Display = function()
        return "Toggle overlay: " .. (menu.KeyboardToString[config.overlayKey] or "None")
    end,
    OnChange = function(key)
        config.overlayKey = key or -1
        saveConfig()
    end,
})
```

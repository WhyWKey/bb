# Blossom UI Library

A single-file Roblox UI library: a two-column window with a sidebar, sections you can drag between columns, inline keybinds and colour pickers, search, themes, configs, notifications, a hotkey list and a watermark.

## Contents

- [Getting started](#getting-started)
- [Window](#window)
- [Tabs and sections](#tabs-and-sections)
- [Elements](#elements)
  - [Rows (elements side by side)](#rows-elements-side-by-side) · [Showing elements only when needed](#showing-elements-only-when-needed) · [Element settings](#element-settings) · [Tooltips](#tooltips)
  - [Toggle](#toggle) · [Slider](#slider) · [Range slider](#range-slider) · [Dropdown](#dropdown) · [Player dropdown](#player-dropdown) · [Chips](#chips) · [Segmented](#segmented) · [Colour picker](#colour-picker) · [Keybind](#keybind) · [Button](#button) · [Textbox](#textbox) · [Label](#label) · [Paragraph](#paragraph) · [Divider](#divider) · [Descriptions](#descriptions) · [Listbox](#listbox)
- [Dialogs](#dialogs)
- [Configs](#configs)
- [Settings page](#settings-page)
- [Themes, fonts and casing](#themes-fonts-and-casing)
- [Notifications](#notifications)
- [Window control](#window-control)
- [Icons](#icons)
- [Behaviour notes](#behaviour-notes)

## Getting started

Load the library, create a window, then add tabs, sections and elements.

```lua
-- In an executor, with Blossom.luau in your workspace folder:
local Blossom = loadstring(readfile("Blossom.luau"))()
-- In Studio, with Blossom as a ModuleScript:
-- local Blossom = require(path.to.Blossom)

local Window = Blossom.new({
	Title = "Blossom",
	Script = "blossom.lua",
	Build = "operation one",
})

Window:Category("Combat")
local Rage = Window:Tab({ Name = "Rage", Icon = "target" })
local Main = Rage:Section({ Name = "Main", Icon = "robot", Side = 1 })

Main:Toggle({
	Name = "Enabled",
	Default = true,
	Keybind = Enum.KeyCode.C,
	Callback = function(on)
		print("Enabled:", on)
	end,
})
```

Every element returns an object with a `.Value` field and a `:Set(value)` method, so you can read and change it from code.

Press **Right Shift** to show or hide the menu.

## Window

### `Blossom.new(options)`

Creates the window and returns it. All options are optional.

| Option | Type | Default | Description |
|---|---|---|---|
| `Title` | string | `"Blossom"` | Name shown at the top of the sidebar. |
| `Logo` | string or number | `"logo"` | Icon beside the title and in the watermark. Use a built-in [icon](#icons) name such as `"gear"`, an image such as `"rbxassetid://123456"`, or just the asset id `123456`. |
| `TintLogo` | boolean | `false` | Colours an image logo with the theme's accent. Built-in icons always use the accent. Best for white, single-colour images. |
| `Script` | string | `"blossom.lua"` | First item in the watermark. |
| `Build` | string | `"release"` | Second item in the watermark. |
| `Theme` | string | `"Blossom"` | Starting theme. See [Themes](#themes-fonts-and-casing). |
| `MenuKey` | `Enum.KeyCode` | `RightShift` | Key that shows and hides the menu. |
| `Font` | string | `"Inter"` | A name from `Blossom.Fonts`, or any font family path. |
| `Size` | `Vector2` | `586, 466` | Starting window size. |
| `MinSize` | `Vector2` | `520, 380` | Smallest size when resizing. |
| `Resizable` | boolean | `true` | Set `false` to remove the resize handles. |

The watermark shows the player's display name and username automatically.

### Window fields

| Field | Description |
|---|---|
| `Window.Flags` | Every saved element, keyed by its flag. See [Configs](#configs). |
| `Window.Visible` | Whether the menu is showing. |
| `Window.MenuKey` | The current menu key. Change it to rebind. |
| `Window.Width`, `Window.Height` | Current window size. |
| `Window.Screen` | The `ScreenGui` everything lives in. |

## Tabs and sections

### `Window:Category(name)`

Adds a small heading to the sidebar. Tabs created after it appear underneath it.

### `Window:Tab(options)`

Adds a sidebar tab and returns it. The first tab is selected automatically.

| Option | Type | Description |
|---|---|---|
| `Name` | string | Tab label. Long names are shortened with "...". |
| `Icon` | string | An [icon name](#icons), or an `rbxassetid://` image. Defaults to `"cube"`. |

### `Tab:Section(options)`

Adds a section card to one of the tab's two columns and returns it.

| Option | Type | Description |
|---|---|---|
| `Name` | string | Section title. |
| `Icon` | string | Icon beside the title. Defaults to `"cube"`. |
| `Side` | number | `1` for the left column, `2` for the right. Defaults to `1`. |
| `Description` | string | Optional smaller line under the title. |
| `Collapsible` | boolean | Clicking the title folds the section down to its header and back. A chevron shows which way it is. |
| `Collapsed` | boolean | With `Collapsible`, start folded. |

Users can drag a section by its title to reorder it or move it to the other column. On a collapsible section, a click that doesn't move folds it instead. Configs remember which sections are folded (flag `Tab/Section/Collapsed`; `NoSave = true` on the section turns that off), and choosing a search result inside a folded section unfolds it. From code: `Section:SetCollapsed(true)`.

```lua
Window:Category("Visuals")
local Visuals = Window:Tab({ Name = "Players", Icon = "smile" })
local Esp = Visuals:Section({ Name = "ESP", Icon = "globe", Side = 1 })
local Chams = Visuals:Section({ Name = "Chams", Icon = "smile", Side = 2, Description = "Highlight settings" })
```

## Elements

All elements are created on a section. The options shared by most elements are:

| Option | Description |
|---|---|
| `Name` | The element's label. Also used for search and its config flag. |
| `Default` | Starting value. |
| `Callback` | Function called when the value changes. |
| `Flag` | Custom config key. See [Configs](#configs). |
| `NoSave` | `true` to leave the element out of configs. |

`:Set(value)` runs the callback. Pass `true` as the second argument to set the value without running it: `toggle:Set(false, true)`.

Every element also accepts `DependsOn` and `Tooltip`, below.

### Rows (elements side by side)

`Section:Row()` makes a row of cells. Every element you add to the row gets a cell of its own, and the cells share the row's width.

```lua
local row = Aim:Row()
row:Slider({ Name = "FOV", Min = 0, Max = 180, Default = 90, Suffix = "°" })
row:Slider({ Name = "Delay", Min = 0, Max = 500, Default = 40, Suffix = "ms" })

local buttons = Misc:Row()
buttons:Button({ Name = "Save", Callback = save })
buttons:Button({ Name = "Load", Callback = load })
```

| Option | Type | Description |
|---|---|---|
| `Gap` | number | Space between cells in pixels. Defaults to 8. |

Notes:
- A row takes any element a section can make: Toggle, Slider, RangeSlider, Dropdown, PlayerDropdown, Button, Textbox, Keybind, Colorpicker, Segmented, Label, Chips, Paragraph and the rest. Each returns the same object it would in a section.
- Elements in a row behave like any other. Their flags are `Tab/Section/Name`, they save in configs and show up in search, and `Tooltip` and `DependsOn` work on them.
- A cell hidden by `DependsOn` gives its room to the others. A row whose cells are all hidden takes no space in the section.
- The row is as tall as its tallest cell. Shorter cells sit at the bottom, so a textbox lines up with the box of a dropdown beside it.
- Two or three cells per row fit best. Long names are cut off with "…" in narrow cells.

### Showing elements only when needed

`DependsOn` shows an element only while another one is on. The section resizes smoothly as elements appear and disappear, and hidden elements are left out of search.

```lua
local UseFov = Aim:Toggle({ Name = "Use FOV" })
Aim:Slider({ Name = "FOV Radius", Min = 10, Max = 500, DependsOn = UseFov })           -- the element
Aim:Colorpicker({ Name = "FOV Color", DependsOn = "Rage/Aim/Use FOV" })                 -- or its flag

local Part = Aim:Segmented({ Name = "Hit Part", Options = { "Head", "Body", "Closest" } })
Aim:Toggle({ Name = "Head Offset", DependsOn = Part, DependsValue = "Head" })           -- a particular choice
Aim:Toggle({ Name = "Body Offset", DependsOn = Part, DependsValue = { "Body", "Closest" } }) -- any of these

Aim:Label({ Name = "Only in combat", DependsOn = function() return inCombat end })      -- anything you like
```

| Option | Description |
|---|---|
| `DependsOn` | An element, a flag name, or a function returning true to show. Without `DependsValue`, an element counts as on when its value is: a toggle that's on, a dropdown or chip group with something selected. |
| `DependsValue` | Show only while the element's value is this option, or any option in a list. Works with dropdowns, chips and segmented controls. |

Conditions are checked every frame, so a function can depend on game state too.

### Element settings

A toggle (or label) can carry a small cog that opens a floating panel with extra elements of its own, for options that only matter to that element, like a glow's size and style.

```lua
local Glow = Visuals:Toggle({ Name = "Glow", Color = Color3.fromRGB(240, 110, 170) })
local GlowSettings = Glow:Settings()
GlowSettings:Slider({ Name = "Glow Size", Min = 0, Max = 20, Default = 8, Suffix = "px" })
GlowSettings:Dropdown({ Name = "Glow Style", Options = { "Soft", "Hard", "Outline" }, Default = "Soft" })

-- Or build it inline:
Visuals:Toggle({ Name = "Chams", Settings = function(panel)
    panel:Segmented({ Name = "Material", Options = { "Flat", "Glass" } })
    panel:Toggle({ Name = "Through Walls", Default = true })
    panel:Colorpicker({ Name = "Fill", Default = Color3.fromRGB(120, 160, 255) })
end })
```

| Option / method | Description |
| --- | --- |
| `object:Settings()` | Adds the cog (left of the keybind, swatch and switch) and returns the panel. Calling it again returns the same panel. |
| `Settings` | A function given the panel, called once the element is built. |

- The panel takes every section element: Toggle, Slider, RangeSlider, Dropdown, Chips, Segmented, Colorpicker, Keybind, Textbox, Listbox, Label, Paragraph, Button, PlayerDropdown, Divider, with `Tooltip` and `DependsOn` too. A panel can't hold another panel.
- Flags go under the owner's flag: `Visuals/World/Glow/Glow Size`. They save in configs like any other element.
- Search finds elements inside panels (shown as `Tab / Section / Glow`). Choosing one goes to the owner and opens its panel.
- It opens below the cog (above it near the bottom of the screen) and follows the cog while the page scrolls or the window moves. Clicking away, clicking the cog again, Escape, switching tab or hiding the window closes it, as does scrolling the cog out of view. Dropdown lists and colour pickers opened from inside it show on top of it.

### Tooltips

`Tooltip` adds a short hint that appears after the pointer rests on the element for a moment.

```lua
Aim:Toggle({ Name = "Silent Aim", Tooltip = "Redirects shots without moving your camera." })
```

### Toggle

```lua
local Boxes = Esp:Toggle({
	Name = "Boxes",
	Default = false,
	Keybind = Enum.KeyCode.B,       -- optional inline keybind
	KeybindMode = "Toggle",         -- or "Hold"
	Color = Color3.fromRGB(95, 136, 202), -- optional inline colour swatch
	ColorCallback = function(color, alpha) end,
	Callback = function(on) end,
})
```

| Option | Description |
|---|---|
| `Keybind` | Adds a keybind box to the row. Pressing the key toggles the value. |
| `KeybindMode` | `"Toggle"` (default) flips on each press. `"Hold"` is on only while held. |
| `KeybindName` | Name shown in the hotkey list. Defaults to the toggle's name, or the section's name when the toggle is called "Enabled". |
| `Color` | Adds a colour swatch to the row. |
| `ColorAlpha` | Starting transparency for the swatch, `0` to `1`. |
| `ColorCallback` | `function(color, alpha)`, called when the swatch changes. |

**Callback:** `function(on: boolean)`.

**Object:** `.Value`, `:Set(boolean)`, plus `.Keybind` and `.Color` when those were added. While a toggle with a keybind is on, it appears in the hotkey list.

### Slider

```lua
local Distance = Esp:Slider({
	Name = "Max Distance",
	Min = 0,
	Max = 2000,
	Default = 800,
	Decimals = 0,
	Suffix = "st",
	Callback = function(value) end,
})
```

| Option | Default | Description |
|---|---|---|
| `Min` | `0` | Lowest value. |
| `Max` | `100` | Highest value. |
| `Decimals` | `0` | Decimal places the value snaps to. |
| `Suffix` | `""` | Text after the number, such as `"%"` or `"px"`. |

Click the value box to type an exact number. Enter or clicking away applies it; values outside `Min` to `Max` are clamped, and anything that isn't a number is ignored.

**Callback:** `function(value: number)`. **Object:** `.Value`, `:Set(number)`.

### Range slider

A slider with two handles for a low and high value.

```lua
local Damage = Esp:RangeSlider({
	Name = "Damage Range",
	Min = 0,
	Max = 100,
	Default = { 20, 80 },
	Suffix = "hp",
	Callback = function(range) print(range[1], range[2]) end,
})
```

Takes the same options as [Slider](#slider), with `Default` as `{ low, high }`. Both value boxes can be clicked and typed into, and the low value can't pass the high one.

**Callback:** `function(range: { low, high })`. **Object:** `.Value`, `:Set({ low, high })`.

### Dropdown

```lua
local Target = Esp:Dropdown({
	Name = "Target",
	Options = { "Closest", "Lowest Health", "Highest Threat" },
	Default = "Closest",
	Callback = function(choice) end,
})

local Parts = Esp:Dropdown({
	Name = "Hitboxes",
	Options = { "Head", "Torso", "Arms", "Legs" },
	Default = { "Head", "Torso" },
	Multi = true,
	Callback = function(selected) end,
})
```

| Option | Default | Description |
|---|---|---|
| `Options` | `{}` | List of choices. |
| `Multi` | `false` | Allows several choices at once. `Default` is then a list. |
| `Default` | none | One option or a list. A single dropdown given a list uses its first item; a `Multi` one given a single option selects just that. `:Set` accepts the same shapes, and `{ Head = true }` sets too. |
| `MaxRows` | `10` | Rows shown before the list scrolls. |
| `Empty` | `"No options"` | Text shown when there are no options. |

The list opens as a floating panel below the box, or above it near the bottom of the screen. It follows the page when you scroll or move the window.

**Callback:** `function(choice)` for a single dropdown. For `Multi`, `function(selected)`, where `selected` is a table such as `{ Head = true, Torso = true }`.

### Player dropdown

A dropdown of the players in the server that keeps itself up to date as people join and leave. Someone who leaves is removed from the selection. Takes every dropdown option, plus:

```lua
local Target = Misc:PlayerDropdown({
	Name = "Target",
	ExcludeSelf = true,
	Callback = function(name) end,
})
local player = Target:GetPlayer() -- the Player, or nil
```

| Option | Default | Description |
|---|---|---|
| `ExcludeSelf` | `false` | Leaves you out of the list. |
| `Empty` | `"No players"` | Text shown when nobody else is in the server. |

Values are player names, so they save in configs. `:GetPlayer()` returns the `Player` (a list of them with `Multi`).

### Chips

A titled group of pill buttons that wrap onto as many rows as they need. Selected pills get an accent outline. Use several in one section to split options into groups.

```lua
local Items = Visuals:Section({ Name = "ESP Items", Side = 1 })

local Main = Items:Chips({
	Name = "Main",
	Options = { "Bounding Box", "Name", "Distance", "Health Bar", "Ammo Bar", "Skeleton" },
	Default = { "Bounding Box", "Name", "Health Bar" },
	Callback = function(selected) end, -- { ["Bounding Box"] = true, Name = true, ... }
})

local Weapon = Items:Chips({
	Name = "Weapon",
	Options = { "Text", "Icon", "Readiness Bar" },
	Default = "Icon",
	Multi = false, -- only one at a time
	Callback = function(choice) end,
})
```

| Option | Default | Description |
|---|---|---|
| `Name` | none | Title shown at the top of the group. Leave it out for pills only. |
| `Options` | `{}` | The pills, in order. |
| `Multi` | `true` | Several pills can be on at once. `false` allows one; clicking another moves the selection. |
| `Default` | none | One option or a list, the same shapes as a dropdown. |

**Object:** `.Value` (a `{ name = true }` table, or the chosen option when `Multi = false`), `:Set(value, silent)`, `:IsSelected(option)`, `:SetOptions(list)`.

Each pill is also its own search result, shown as On or Off, and choosing it scrolls to that pill. The group's flag is `Tab/Section/Name`, and configs save it like a dropdown.

**Object:**

| Member | Description |
|---|---|
| `.Value` | The choice, or for `Multi` a table of selected options. |
| `:Set(value)` | A choice, or for `Multi` a list such as `{ "Head" }`. |
| `:SetOptions(list)` | Replaces the choices. |
| `:Toggle(open)` | Opens or closes the panel. Leave out `open` to flip it. |

### Segmented

Two to five choices side by side in one bar. The highlight slides to the chosen one.

```lua
local Part = Aim:Segmented({
	Name = "Hit Part",          -- optional title above the bar
	Options = { "Head", "Body", "Closest" },
	Default = "Head",
	Callback = function(choice) end,
})
```

**Object:** `.Value`, `:Set(choice)`.

### Colour picker

```lua
local Accent = Esp:Colorpicker({
	Name = "Box Colour",
	Default = Color3.fromRGB(255, 255, 255),
	Alpha = 0,
	Callback = function(color, alpha) end,
})
```

Clicking the swatch opens a picker with a saturation and brightness square, a hue bar, a transparency bar and an **Animations** setting: `None`, `Rainbow` (cycles the hue) or `Pulse` (pulses the brightness). The picker can be dragged by its empty space.

**Callback:** `function(color: Color3, alpha: number)`.

**Object:** `.Value` (`Color3`), `.Alpha`, `.Animation`, and `:Set(color, alpha)`.

### Keybind

A row with its own keybind box.

```lua
local Panic = Esp:Keybind({
	Name = "Panic Key",
	Default = Enum.KeyCode.P,
	Mode = "Toggle",
	Callback = function() print("pressed") end,
})
```

- **Rebinding:** click the box and press a key or mouse button. Escape clears it.
- **Mode and reset:** right-click the box to choose **On Toggle** or **On Hold**, or to reset it.

**Callback:** runs each time the key is pressed. **Object:** `.Key`, `.Mode`, `:Set(keyCode)`. Pass `nil` to clear.

### Button

```lua
Esp:Button({
	Name = "Refresh",
	Callback = function() print("clicked") end,
})
```

**Confirm:** for actions you don't want to run by accident, pass `Confirm = true`. The first click turns the caption into "Confirm?" with an accent outline and a countdown of the time left, like "Confirm? (2.5s)"; a second click runs it. If nothing happens for `ConfirmTime` seconds (default 3) it resets. A string instead of `true` is used as the prompt, and the countdown is added after it ("Click again (4.2s)").

```lua
Settings:Button({ Name = "Reset Settings", Confirm = true, Callback = resetEverything })
Settings:Button({ Name = "Delete Config", Confirm = "Click again to delete", ConfirmTime = 5, Callback = deleteConfig })
```

**Object:** `.Instance` (the `TextButton`), `.Callback`, `.Armed` (waiting for the second click), `.Disarm()`.

### Textbox

```lua
local Note = Esp:Textbox({
	Placeholder = "Type a note",
	Default = "",
	Callback = function(text) end,
})
```

**Callback:** `function(text)`, when the box loses focus. **Object:** `.Value`, `.Instance` (the `TextBox`), `:Set(text)`.

Typed letters rise and fade in, deleted ones fade out, and the cursor glides between positions. The search box works the same way.

### Label

Plain text. Like a toggle, it can carry an inline keybind and colour swatch.

```lua
local Status = Esp:Label({ Name = "Status: idle", Keybind = Enum.KeyCode.J })
Status:Set("Status: running")
```

**Object:** `:Set(text)`, `.Instance`, and `.Keybind` / `.Color` when added.

### Paragraph

Text that wraps onto as many lines as it needs, with an optional title. Use it for notes and warnings.

```lua
local Note = Aim:Paragraph({ Title = "Note", Text = "Silent aim only works in games that use raycasts. Rejoin after changing it." })
Aim:Paragraph("Just text works too.")
Note:Set("New text.")
```

`Color` sets a custom text colour, such as `Color = Color3.fromRGB(230, 120, 110)` for a warning.

### Divider

```lua
Esp:Divider()                          -- a plain bar between groups of elements
Esp:Divider("Notifications")           -- a heading: the text, then a bar running to the edge
Esp:Divider({ Text = "Visuals", DependsOn = "Esp/Main/Enabled" })
```

| Option | Type | Description |
|---|---|---|
| `Text` | string | Heading shown before the bar. Leave it out (or `""`) for a plain bar. |

Returns an object with `.Item`, `.Bar` and, for a heading, `.Instance` (the text) and `:Set(text)`. Dividers accept `DependsOn` like any element (with the table form).

### Descriptions

`Toggle`, `Label`, `Keybind` and `Colorpicker` take `Description`: a smaller grey line under the name. Long text wraps and the element grows to fit; it refits when the window is resized. Descriptions aren't search results.

```lua
Misc:Toggle({ Name = "Show Notifications", Description = "Pops up a message whenever something changes." })
Misc:Label({ Name = "Info", Description = "A label with a description under it" })
```

`object:SetDescription(text)` changes it later; `object.Description` is the TextLabel.

### Listbox

A scrolling list with one selected row. The Settings page uses one for configs.

```lua
local Files = Esp:Listbox({
	Height = 120,
	Options = { "first", "second" },
	Empty = "Nothing here yet",
	Callback = function(choice) end,
})
Files:SetOptions({ "first", "second", "third" })
```

**Object:** `.Value`, `:Set(choice)`, `:SetOptions(list)`.

## Dialogs

A dialog dims the window and asks a question. Its buttons are up to you, and any button can make you wait a few seconds before it can be pressed. While it counts down, it shows the seconds left and fills with the accent colour.

```lua
-- Yes / no, with one callback:
Window:Dialog({
	Title = "Delete config",
	Text = "This removes \"legit\" for good.",
	Confirm = "Delete",      -- default "Confirm"
	Cancel = "Keep",         -- default "Cancel"; false for no cancel button
	Delay = 3,               -- the confirm button waits 3 seconds
	Callback = function(accepted) end,
})

-- Any buttons you like:
Window:Dialog({
	Title = "Teleport",
	Text = "Where to?",
	Buttons = {
		{ Text = "Spawn", Callback = toSpawn },
		{ Text = "Base", Callback = toBase },
		{ Text = "Shop", Primary = true, Delay = 2, Callback = toShop },
	},
})
```

| Option | Default | Description |
|---|---|---|
| `Title` | | Heading. |
| `Text` | | Body text. It wraps, and the dialog grows to fit. |
| `Buttons` | | A list of `{ Text, Callback, Primary, Cancel, Delay }`, shown left to right. `Primary` gets the accent and answers Enter; `Cancel` answers Escape and clicks outside. |
| `Confirm`, `Cancel`, `Delay`, `Callback` | | The yes / no shorthand used when `Buttons` is left out. `Callback(true)` for confirm, `Callback(false)` for cancel. |
| `Dismissable` | `true` | `false` stops Escape and clicks outside from closing it. |
| `Width` | `320` | Width in pixels. |

`Window:Dialog` returns a handle with `.Close()`. If a dialog is already open, the new one waits and opens when the first closes. Search can't open over a dialog.

## Configs

Every element is saved in configs automatically, under a flag made from its tab, section and name, such as `"Rage/Main/Enabled"`. A duplicate gets `#2`, `#3` and so on. Inline keybinds and swatches are saved too, as `<flag>/Key` and `<flag>/Color`.

- **Custom flag:** pass `Flag = "MyName"` to use your own key.
- **Leave out:** pass `NoSave = true` to keep an element out of configs.
- **Look up:** read any saved element with `Window.Flags["Rage/Main/Enabled"]`.

| Method | Description |
|---|---|
| `Window:SaveConfig(name)` | Saves every flagged element. |
| `Window:LoadConfig(name)` | Loads a config and runs each element's callback, so your code applies the values. Returns `true` if it existed and could be read. A damaged file returns `false`, and an entry that no longer matches an element is skipped while the rest still load. |
| `Window:DeleteConfig(name)` | Deletes a config. |
| `Window:ListConfigs()` | Returns the saved config names, sorted. |

Configs are stored as `Blossom/<name>.json` in the executor's workspace. Without a file API, such as in Studio, they're kept in memory until the game closes.

```lua
Window:SaveConfig("legit")
print(Window:ListConfigs())
Window:LoadConfig("legit")
```

## Settings page

`Window:BuildSettings(tab)` fills a tab with the standard settings sections:

| Section | Contents |
|---|---|
| **Profiles** | Config list, a name box, and Create, Load, Delete and Overwrite buttons. |
| **Autoload** | Picks a config to load every time the script starts. |
| **Theming** | Theme and casing dropdowns, and a colour picker for each theme colour. |
| **Menu** | Menu key, watermark and hotkey list switches, font and text weight. |

None of these settings are saved inside configs. The autoload choice is stored in `Blossom/autoload.txt`.

```lua
local Settings = Window:Tab({ Name = "Settings", Icon = "gear" })
Window:BuildSettings(Settings)
```

Call it after creating your other tabs, so autoload finds every element when it loads a config.

## Themes, fonts and casing

### Themes

`Blossom.ThemeOrder` lists the 21 built-in themes: Blossom, Afterglow, Frostbite, Volt, Obsidian, Sakura Drift, Neon Mirage, Copper Dust, Abyss, Porcelain, Graphite, Evergreen, Crimson, Lavender Haze, Lagoon, Twilight, Honey, Matcha, Slate, Glacier and Sandstone. Porcelain, Glacier and Sandstone are light themes.

| Method | Description |
|---|---|
| `Window:ApplyTheme(name, silent)` | Switches theme with a colour fade. Pass `true` as `silent` to skip the notification. |
| `Window:SetThemeColor(key, color)` | Changes one theme colour. |

Each theme has these colour keys:

| Key | Used for |
|---|---|
| `Background` | Sidebar, popups and floating panels. |
| `Tab` | The page area behind the sections. |
| `Outline` | Borders and dividers. |
| `Inline` | Section cards and the selected tab. |
| `Text` | Main text and active controls. |
| `InactiveText` | Labels for things that are off, and secondary text. |
| `Accent` | Toggles, slider fills, selection markers and the logo. |
| `Element` | Inputs, chips, tracks and buttons. |
| `Gradient` | Bottom colour of the top-to-bottom gradient on accent and element surfaces. |
| `Shadow` | Shadow colour. |
| `HoveredElement` | Inputs and buttons under the mouse. |

To make your own theme, add a table with all eleven keys to `Blossom.Themes` before calling `Blossom.new`, then pass its name as `Theme`.

### Fonts

| Method | Description |
|---|---|
| `Window:SetFont(name)` | A name from `Blossom.Fonts` (Inter, Builder Sans, Roboto, Montserrat, Source Sans Pro, Ubuntu, Nunito, Arimo), or any font family path. |
| `Window:SetTextWeight(name)` | `"Regular"`, `"Medium"`, `"SemiBold"` (default) or `"Bold"`. |

### Casing

`Window:SetCasing(name, silent)` changes every label to `"Normal"`, `"Lower Case"`, `"Upper Case"` or `"Bold Case"` (upper case in bold). Text typed into text boxes is never changed.

## Notifications

```lua
Window:Notify("Saved.")
Window:Notify({ Text = "Config loaded.", Duration = 5, Icon = "check" })
```

| Option | Default | Description |
|---|---|---|
| `Text` | | Message. Long messages are shortened with "...". |
| `Duration` | `3` | Seconds before it slides away. |
| `Icon` | `"check"` | An [icon name](#icons). |

Notifications stack in the top-left corner. At most six show at once; older ones leave early.

## Window control

| Method | Description |
|---|---|
| `Window:Toggle()` | Shows or hides the menu, the same as the menu key. The window, popups and search fade as one image (a `CanvasGroup` used only during the fade), so no edges show through mid-fade. |
| `Window:SetVisible(visible)` | Shows or hides the menu. |
| `Window:SelectTab(tab)` | Switches to a tab. |
| `Window:OpenSearch()`, `Window:CloseSearch()` | Opens or closes the search box. |
| `Window:CloseFloating()` | Closes any open dropdown or popup. |
| `Window:SetSize(width, height)` | Resizes the window, keeping its top-left corner in place. |
| `Window:SetLogo(logo, tint)` | Swaps the logo beside the title and in the watermark. Takes the same values as the `Logo` and `TintLogo` options. An unknown icon name warns and falls back to the default logo. |
| `Window:Destroy()` | Removes the UI and disconnects everything. |

- **Moving:** drag empty space in the sidebar or page to move the window. It can't be dragged off-screen.
- **Resizing:** drag the right edge, the bottom edge or the bottom-right corner to resize. The minimum height grows with the number of tabs.
- **Search:** click **Search...**, press **Ctrl+F**, or call `OpenSearch` to find any tab, section or setting.
  - Results are ranked: exact names first, then names starting with what you typed, then matches at the start of a word.
  - Several words narrow the results, and a word can also match where something lives. For example, `rage enabled` finds the Enabled toggles in the Rage tab.
  - If nothing contains a word as typed, its letters can match in order with gaps, so `fvsz` finds "FOV Size".
  - Matched letters are highlighted, and each result shows its current value, such as `On`, `85%` or `Head, Torso`.
  - Under each name is where it lives, starting from its sidebar category, such as `Combat / Rage / Anti Aim · Slider`. Category names can be searched too, so `visuals` finds everything in that category.
  - Up and Down choose a result, Enter opens it, and Escape closes search. Reopening keeps your last search, selected so typing replaces it, and refreshes the results so values are current.
  - Up to 40 results are listed. When more match, the count says so, for example `40 of 87 results`; type more to narrow them.
  - Hiding the menu also closes search.

## Icons

Icons are drawn from frames, so they need no uploaded images. Pass any of these names as `Icon`:

`target`, `bullet`, `smile`, `globe`, `bomb`, `file`, `gear`, `robot`, `wrench`, `cube`, `search`, `user`, `key`, `check`, `layout`, `reset`, `logo`, `grip`.

To use your own image instead, pass an asset string such as `"rbxassetid://123456"`. It's tinted to match the theme.

## Behaviour notes

- **Running the script again** replaces the previous copy instead of stacking a second UI.
- **First-person games:** while the menu is open, the mouse is freed from first-person camera lock.
- **Shadows** use Roblox's `UIShadow`. On clients without it, the UI draws without shadows instead of erroring.
- **Measurements** used throughout, such as padding, radii and control sizes, are in `Blossom.Metrics`.

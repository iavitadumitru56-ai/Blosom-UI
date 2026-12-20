# Blossom UI Library

Blossom is a single-file Roblox Luau UI library. It provides a resizable window, category labels, tabs, two-column sections, animated controls, keybinds, color pickers, notifications, themes, search, and JSON configuration support.

> **Source:** `Blossom.luau`  
> **Library object:** `Blossom`  
> **Main UI object:** `Window`

## Contents

- [Installation](#installation)
- [Quick start](#quick-start)
- [How the UI is organized](#how-the-ui-is-organized)
- [Window options](#window-options)
- [Categories, tabs, and sections](#categories-tabs-and-sections)
- [Toggle — detailed guide](#toggle--detailed-guide)
- [Other controls](#other-controls)
- [Callbacks and programmatic updates](#callbacks-and-programmatic-updates)
- [Configuration system](#configuration-system)
- [Themes, fonts, and text casing](#themes-fonts-and-text-casing)
- [Window methods](#window-methods)
- [Built-in icons](#built-in-icons)
- [Notes and limitations](#notes-and-limitations)

---

## Installation

Blossom can be loaded in either of the following ways, depending on how the file is being used.

### Executor environment

Place `Blossom.luau` where the executor can read it, then load it with:

```lua
local Blossom = loadstring(game:HttpGet("https://raw.githubusercontent.com/iavitadumitru56-ai/Blosom-UI/refs/heads/main/Blosom%20Code"))()
```

This method requires the environment to provide `readfile` and `loadstring`.

### Roblox Studio

If Blossom is stored as a ModuleScript, require it from a client-side script:

```lua
local Blossom = loadstring(game:HttpGet("https://raw.githubusercontent.com/iavitadumitru56-ai/Blosom-UI/refs/heads/main/Blosom%20Code"))()
```

Replace `path.to.Blossom` with the actual ModuleScript path. The library uses `Players.LocalPlayer` and creates a `ScreenGui`, so it is intended to be initialized from the client.

---

## Quick start

This is a minimal working example with a category, a tab, a section, and a toggle:

```lua
local Blossom = loadstring(game:HttpGet("https://raw.githubusercontent.com/iavitadumitru56-ai/Blosom-UI/refs/heads/main/Blosom%20Code"))()

local Window = Blossom.new({
    Title = "My Script",
    Script = "my-script.lua",
    Build = "v1.0.0"
})

Window:Category("Combat")

local CombatTab = Window:Tab({
    Name = "Combat",
    Icon = "target"
})

local Main = CombatTab:Section({
    Name = "Main",
    Icon = "robot",
    Side = 1
})

local Enabled = Main:Toggle({
    Name = "Enabled",
    Default = false,
    Callback = function(value)
        print("Combat enabled:", value)
    end
})
```

The toggle is returned as an object. You can read its current state with `Enabled.Value` and change it with `Enabled:Set(true)` or `Enabled:Set(false)`.

---

## How the UI is organized

Blossom uses this hierarchy:

```text
Blossom
└── Window
    ├── Category
    │   └── Tab
    │       ├── Section (Side = 1)
    │       │   ├── Toggle
    │       │   ├── Slider
    │       │   └── Button
    │       └── Section (Side = 2)
    │           ├── Dropdown
    │           └── Colorpicker
    └── Another Category / Tab / Section
```

A window contains tabs. Each tab has two content columns. Sections are placed into one of those columns by setting `Side = 1` or `Side = 2` when creating the section. Controls are then added to a section.

Sections can be rearranged by dragging their header. Content columns can be scrolled with the mouse wheel.

---

## Window options

Create a window with `Blossom.new(options)`:

```lua
local Window = Blossom.new({
    Title = "Blossom",
    Script = "blossom.lua",
    Build = "release",
    Theme = "Blossom",
    MenuKey = Enum.KeyCode.RightShift,
    Font = "Inter",
    Size = Vector2.new(586, 466),
    MinSize = Vector2.new(520, 380),
    Resizable = true
})
```

| Option | Type | Default | Description |
|---|---|---|---|
| `Title` | `string` | `"Blossom"` | Main title displayed in the sidebar. |
| `Script` | `string` | `"blossom.lua"` | Script label displayed in the watermark. |
| `Build` | `string` | `"release"` | Build/version label displayed in the watermark. |
| `Theme` | `string` | `"Blossom"` | Initial theme. Must match a built-in theme name. |
| `MenuKey` | `Enum.KeyCode` | `Enum.KeyCode.RightShift` | Key used to show or hide the window. |
| `Font` | `string` | `"Inter"` | Built-in font name or a Roblox font-family asset string. |
| `Size` | `Vector2` | `Vector2.new(586, 466)` | Initial window size. |
| `MinSize` | `Vector2` | `Vector2.new(520, 380)` | Minimum resizable window size. |
| `Resizable` | `boolean` | `true` | Set to `false` to disable resize handles. |

The window is centered when created. The watermark and hotkey panel are also created automatically; both can be dragged. Creating a new Blossom window destroys the previous Blossom window instance.

---

## Categories, tabs, and sections

### Categories

`Window:Category(name)` adds a small heading to the sidebar. It is a visual grouping label, not a container object.

```lua
Window:Category("Combat")
Window:Category("Visuals")
Window:Category("Settings")
```

### Tabs

Create a tab with `Window:Tab(options)`:

```lua
local VisualsTab = Window:Tab({
    Name = "Visuals",
    Icon = "globe"
})
```

| Option | Type | Description |
|---|---|---|
| `Name` | `string` | Tab label. |
| `Icon` | `string` | Built-in icon name or an image asset string such as `"rbxassetid://123456"`. Defaults to `"cube"`. |

The first tab created becomes the selected tab automatically. To select a tab later, call:

```lua
Window:SelectTab(VisualsTab)
```

You can pass `true` as the second argument to skip the tab transition animation:

```lua
Window:SelectTab(VisualsTab, true)
```

### Sections

Create a section from a tab with `Tab:Section(options)`:

```lua
local WorldSection = VisualsTab:Section({
    Name = "World",
    Icon = "globe",
    Side = 1,
    Description = "Environment and lighting options"
})
```

| Option | Type | Default | Description |
|---|---|---|---|
| `Name` | `string` | — | Section heading. |
| `Icon` | `string` | `"cube"` | Built-in icon name or image asset string. |
| `Side` | `number` | `1` | Column placement. Use `1` for the left column or `2` for the right column. |
| `Description` | `string` | none | Optional smaller description shown under the section heading. |

Example with sections in both columns:

```lua
local PlayerTab = Window:Tab({ Name = "Player", Icon = "user" })

local Movement = PlayerTab:Section({
    Name = "Movement",
    Icon = "grip",
    Side = 1
})

local Character = PlayerTab:Section({
    Name = "Character",
    Icon = "user",
    Side = 2
})
```

---

## Toggle — detailed guide

A toggle is a boolean control. It can be clicked, changed from code, or connected to a keyboard shortcut. It can also display an inline color picker.

### Basic toggle

```lua
local Enabled = Main:Toggle({
    Name = "Enabled",
    Default = false,
    Callback = function(value)
        if value then
            print("Feature enabled")
        else
            print("Feature disabled")
        end
    end
})
```

### Toggle options

| Option | Type | Default | Description |
|---|---|---|---|
| `Name` | `string` | — | Text displayed beside the switch. |
| `Default` | `boolean` | `false` | Initial state. Only the literal value `true` starts enabled. |
| `Callback` | `function` | none | Called with the new boolean state when the state changes. |
| `Keybind` | `Enum.KeyCode` / input key | none | Adds an inline keybind next to the toggle. |
| `KeybindMode` | `string` | `"Toggle"` | Inline keybind behavior. Use `"Toggle"` or `"Hold"`. |
| `KeybindName` | `string` | toggle name | Name shown in the hotkey list. |
| `Color` | `Color3` | none | Adds an inline color swatch and picker. |
| `ColorAlpha` | `number` | `0` | Initial transparency value for the inline color picker. |
| `ColorCallback` | `function` | none | Called with `(color, alpha)` when the inline color changes. |
| `Flag` | `string` | generated | Custom configuration key used when saving and loading. |
| `NoSave` | `boolean` | `false` | Excludes this toggle and its inline controls from configuration saving. |

### Reading the state

The toggle object exposes `.Value`:

```lua
print(Enabled.Value)

if Enabled.Value then
    print("The toggle is currently on")
end
```

`.Value` is always either `true` or `false`.

### Changing the state from code

Use `:Set(value, silent)`:

```lua
Enabled:Set(true)   -- turn on
Enabled:Set(false)  -- turn off
Enabled:Set(not Enabled.Value) -- invert the current state
```

The `silent` argument suppresses the callback:

```lua
Enabled:Set(true, true) -- update state without calling Callback
```

The toggle animation and hotkey-list state are still updated when you use `Set`. If the requested value is already the current value, the method does nothing and does not call the callback.

### Callback behavior

The callback receives one argument: the new boolean value.

```lua
local Fly = Main:Toggle({
    Name = "Fly",
    Default = false,
    Callback = function(isEnabled)
        print("Fly state changed to:", isEnabled)
    end
})
```

The callback is not called just because the toggle is created with a `Default` value. It runs when the user changes the state or when `:Set()` changes it without `silent = true`.

### Add a keybind to a toggle

Set `Keybind` to a key code:

```lua
local Sprint = Main:Toggle({
    Name = "Sprint",
    Default = false,
    Keybind = Enum.KeyCode.LeftShift,
    KeybindMode = "Hold",
    Callback = function(value)
        print("Sprint:", value)
    end
})
```

There are two keybind modes:

- `"Toggle"`: pressing the assigned key switches the toggle between on and off.
- `"Hold"`: the toggle is enabled while the key is held and disabled when the key is released.

The default mode is `"Toggle"`. You can also change the key in the UI: click the key chip and press a key. Right-click the key chip to open its mode menu, where you can choose **On Toggle**, **On Hold**, or **Reset**.

The keybind object is available as `Sprint.Keybind`:

```lua
Sprint.Keybind:Set(Enum.KeyCode.V)
print(Sprint.Keybind.Key)
Sprint.Keybind.Mode = "Toggle"
```

To clear a binding, use the keybind menu's **Reset** action, or press Escape while the keybind is listening.

### Add an inline color picker to a toggle

Set `Color` to a `Color3` value:

```lua
local Chams = Main:Toggle({
    Name = "Chams",
    Default = true,
    Color = Color3.fromRGB(255, 90, 140),
    ColorAlpha = 0,
    ColorCallback = function(color, alpha)
        print("Selected color:", color, "Transparency:", alpha)
    end
})
```

The toggle object exposes the inline color object as `.Color`:

```lua
local currentColor = Chams.Color.Value
Chams.Color:Set(Color3.fromRGB(80, 180, 255), 0.2)
```

The color object also has an `Animation` property. The color picker UI offers `"None"`, `"Rainbow"`, and `"Pulse"` animations:

```lua
Chams.Color.Animation = "Rainbow" -- or "Pulse" / "None"
```

### Toggle with both a keybind and a color picker

```lua
local Aura = Main:Toggle({
    Name = "Aura",
    Default = false,
    Keybind = Enum.KeyCode.G,
    KeybindMode = "Toggle",
    KeybindName = "Aura",
    Color = Color3.fromRGB(170, 100, 255),
    ColorAlpha = 0,
    Callback = function(enabled)
        print("Aura enabled:", enabled)
    end,
    ColorCallback = function(color, alpha)
        print("Aura color changed", color, alpha)
    end
})
```

---

## Other controls

All controls are created from a section, for example `Main:Slider({...})`. The following examples show the supported options and the methods exposed by each control.

### Slider

A slider selects one numeric value. The displayed value chip can also be clicked to enter a number manually.

```lua
local WalkSpeed = Main:Slider({
    Name = "Walk Speed",
    Min = 0,
    Max = 100,
    Default = 16,
    Decimals = 0,
    Suffix = " studs/s",
    Callback = function(value)
        print("Walk speed:", value)
    end
})

WalkSpeed:Set(24)
print(WalkSpeed.Value)
```

Options: `Name`, `Min` (default `0`), `Max` (default `100`), `Default` (default `Min`), `Decimals` (default `0`), `Suffix` (default empty string), `Callback`, `Flag`, and `NoSave`.

`Decimals` controls the numeric precision. For example, `Decimals = 2` rounds user input to two decimal places. `:Set(value, silent, animated)` clamps and rounds the value to the configured range and precision. Set `silent = true` to suppress the callback; set `animated = false` to update without the slider animation.

### RangeSlider

A range slider selects a lower and upper value:

```lua
local FOVRange = Main:RangeSlider({
    Name = "FOV Range",
    Min = 0,
    Max = 120,
    Default = { 40, 90 },
    Decimals = 0,
    Suffix = "°",
    Callback = function(range)
        print("Minimum:", range[1], "Maximum:", range[2])
    end
})

FOVRange:Set({ 50, 100 })
print(FOVRange.Value[1], FOVRange.Value[2])
```

Options: `Name`, `Min`, `Max`, `Default` (two-element array; defaults to `{Min, Max}`), `Decimals`, `Suffix`, `Callback`, `Flag`, and `NoSave`.

The callback receives a two-element array: `{lowerValue, upperValue}`. `:Set(range, silent, animated)` expects the same format and orders the two endpoints from low to high. When setting values from code, keep both endpoints inside the configured `Min` and `Max` range.

### Dropdown

A dropdown lets the user choose one item from a list:

```lua
local Weapon = Main:Dropdown({
    Name = "Weapon",
    Options = { "Rifle", "Pistol", "Shotgun" },
    Default = "Rifle",
    Empty = "No weapons available",
    Callback = function(value)
        print("Selected weapon:", value)
    end
})

Weapon:Set("Shotgun")
Weapon:SetOptions({ "Rifle", "Shotgun", "Sniper" })
```

Options: `Name`, `Options` (array), `Default`, `Empty` (empty-list text; default `"No options"`), `MaxRows` (maximum visible rows; default `10`), `Multi`, `Callback`, `Flag`, and `NoSave`.

For a normal single-selection dropdown, `.Value` contains the selected option and `:Set(value, silent)` changes it. `:SetOptions(newOptions)` replaces the available choices.

#### Multi-select dropdown

Set `Multi = true` to allow multiple selections:

```lua
local Targets = Main:Dropdown({
    Name = "Targets",
    Options = { "Players", "NPCs", "Animals" },
    Multi = true,
    Default = { "Players", "NPCs" },
    Callback = function(selected)
        for option, enabled in selected do
            if enabled then
                print("Selected:", option)
            end
        end
    end
})

Targets:Set({ "Players", "Animals" })
```

For a multi-select dropdown, `.Value` is a dictionary in the form `{ [option] = true }` for selected options. The `Default` and `:Set()` arguments are arrays of selected option names. The callback receives the selection dictionary. Selecting an item in the open list toggles that item and keeps the list open.

### Colorpicker

A standalone color picker displays a color swatch and opens a picker with hue, saturation/value, and alpha controls:

```lua
local AccentColor = Main:Colorpicker({
    Name = "Accent Color",
    Default = Color3.fromRGB(120, 160, 255),
    Alpha = 0,
    Callback = function(color, alpha)
        print("Color:", color, "Alpha:", alpha)
    end
})

AccentColor:Set(Color3.fromRGB(255, 120, 120), 0.15)
print(AccentColor.Value)
```

Options: `Name`, `Default` (defaults to white), `Alpha` (defaults to `0`), `Callback`, `Flag`, `NoSave`, and `Indexed`.

The callback receives `(color, alpha)`. `:Set(color, alpha, silent)` changes the color and optionally the alpha value. The picker includes `None`, `Rainbow`, and `Pulse` animation choices. `Indexed` controls whether the item is added to the library's search index; it does not change the color behavior.

### Keybind

A standalone keybind listens for a keyboard or supported mouse input and invokes its callback when the key is pressed:

```lua
local PanicKey = Main:Keybind({
    Name = "Panic Key",
    Default = Enum.KeyCode.P,
    Mode = "Toggle",
    Callback = function()
        print("Panic key pressed")
    end
})

PanicKey:Set(Enum.KeyCode.End)
print(PanicKey.Key)
```

Options: `Name`, `Default`, `Mode` (default `"Toggle"`), `Callback`, `Flag`, and `NoSave`.

Click the key chip and press a key to assign it. Right-click the chip to open the mode menu. `:Set(key)` changes the assigned key. The callback provided to a standalone keybind is called on key press.

### Button

A button runs its callback when clicked:

```lua
Main:Button({
    Name = "Print Status",
    Callback = function()
        print("Button clicked")
    end
})
```

Options: `Name` and `Callback`. A button is an action control; it does not have a `.Value` state or a `:Set()` method.

### Textbox

A textbox accepts text input. Its callback runs when focus is lost, or when you call `:Set()` yourself:

```lua
local PlayerName = Main:Textbox({
    Name = "Player Name",
    Placeholder = "Enter a player name...",
    Default = "",
    Callback = function(text)
        print("Entered:", text)
    end
})

PlayerName:Set("ExamplePlayer")
print(PlayerName.Value)
print(PlayerName.Instance.Text)
```

Options: `Name`, `Placeholder`, `Default`, `Callback`, `Flag`, and `NoSave`.

The returned object exposes `.Value` and `.Instance` (the Roblox `TextBox`). `:Set(text, silent)` updates the text and, unless silent, calls the callback. When the user edits the text, the callback is called after the textbox loses focus.

### Label

A label displays text in a section. Use either `Name` or `Text`:

```lua
local StatusLabel = Main:Label({ Name = "Status: Idle" })
StatusLabel:Set("Status: Running")
```

Options: `Name` or `Text`. Labels can also accept inline `Keybind`, `KeybindMode`, `KeybindName`, `Color`, `ColorAlpha`, and `ColorCallback` options. This adds the inline key chip and/or color swatch; unlike a toggle, a label does not expose a toggle callback for the keybind. A label's `:Set(text)` method changes its displayed text.

### Divider

A divider adds a visual separator between controls:

```lua
Main:Divider()
```

It takes no options.

### Listbox

A listbox displays a scrollable list with one selected item:

```lua
local PresetList = Main:Listbox({
    Height = 160,
    Options = { "Default", "Aggressive", "Defensive" },
    Empty = "No presets",
    Callback = function(value)
        print("Selected preset:", value)
    end
})

PresetList:Set("Aggressive")
PresetList:SetOptions({ "Default", "Aggressive", "Custom" })
```

Options: `Height` (default `177`), `Options` (array), `Empty` (default `"Nothing here yet"`), and `Callback`, `Flag`, and `NoSave` where applicable. `.Value` contains the selected item. `:Set(value, silent)` changes the selection. `:SetOptions(newOptions)` replaces the list.

The listbox does not define a `Default` option; set an initial selection after creation with `:Set(value, true)` if you do not want the callback to run.

---

## Callbacks and programmatic updates

Most value controls return an object that lets you read and update its state:

```lua
local Enabled = Main:Toggle({ Name = "Enabled" })
local Amount = Main:Slider({ Name = "Amount", Min = 0, Max = 10 })

print(Enabled.Value)
print(Amount.Value)

Enabled:Set(true)
Amount:Set(5)
```

For controls with a `silent` parameter, passing `true` suppresses their callback:

```lua
Enabled:Set(false, true)
Amount:Set(2, true)
```

Callbacks are dispatched through `task.spawn`, so they run in a separate task and should not be treated as synchronous return-value functions. The exact no-op behavior depends on the control: Toggle and Slider skip their callback when `:Set()` receives the value they already hold, while other controls may invoke their callback whenever a non-silent `:Set()` is called. Use each control's `silent` parameter when you need to suppress its callback.

Not every UI element is a value control. Buttons and dividers are action/layout elements; labels expose `:Set(text)` but not a `.Value`; keybinds expose `.Key`; color pickers expose `.Value` and `.Alpha`.

---

## Configuration system

Blossom can save and restore control values as JSON configurations.

### Automatic flags

Controls that support configuration saving are registered automatically. By default, a control's flag is generated from its location and name:

```text
TabName/SectionName/ControlName
```

For example:

```text
Combat/Main/Enabled
Combat/Main/Walk Speed
```

If two controls generate the same flag, Blossom adds a `#2`, `#3`, and so on to keep the flags unique.

### Custom flags

Use `Flag` to define a stable configuration key:

```lua
Main:Toggle({
    Name = "Enabled",
    Flag = "combat.enabled",
    Default = false
})
```

Custom flags are useful when you rename a tab, section, or control but want to keep the same saved setting key.

### Excluding controls

Set `NoSave = true` to exclude a supported control from configuration saving:

```lua
Main:Toggle({
    Name = "Temporary",
    NoSave = true
})
```

### Save, load, list, and delete configurations

```lua
Window:SaveConfig("my-config")

local loaded = Window:LoadConfig("my-config")
print("Loaded:", loaded) -- true when the configuration exists and is loaded

local configs = Window:ListConfigs()
for _, name in configs do
    print(name)
end

Window:DeleteConfig("my-config")
```

When executor file APIs are available, configurations are stored as JSON files in:

```text
Blossom/<config-name>.json
```

The library uses `writefile`, `readfile`, `isfile`, `makefolder`, `isfolder`, `listfiles`, and `delfile` when those functions are available. Without file storage support, it falls back to an in-memory table. In-memory configurations do not persist after the Lua environment is restarted.

### Built-in settings interface

You can generate a ready-made settings tab with profile management, autoload, theme controls, and menu preferences:

```lua
local SettingsTab = Window:Tab({
    Name = "Settings",
    Icon = "gear"
})

Window:BuildSettings(SettingsTab)
```

`BuildSettings(tab)` adds these sections to the supplied tab:

- **Profiles:** create, load, delete, and overwrite configurations.
- **Autoload:** choose a configuration to load automatically on startup.
- **Theming:** select a built-in theme, change text casing, and edit theme colors.
- **Menu:** change the menu key, toggle the watermark and hotkey list, and select the font and text weight.

Autoload information is stored at `Blossom/autoload.txt` when file APIs are available. The autoload setting also falls back to memory when file writing is unavailable.

---

## Themes, fonts, and text casing

### Built-in themes

The available theme names are:

```lua
local themes = {
    "Blossom",
    "Afterglow",
    "Frostbite",
    "Volt",
    "Obsidian",
    "Sakura Drift",
    "Neon Mirage",
    "Copper Dust",
    "Abyss",
    "Porcelain",
    "Graphite"
}
```

Apply a theme at creation time:

```lua
local Window = Blossom.new({ Theme = "Obsidian" })
```

Or change it later:

```lua
Window:ApplyTheme("Frostbite")
```

Pass `true` as the second argument to suppress the theme notification:

```lua
Window:ApplyTheme("Volt", true)
```

### Custom theme colors

Use `Window:SetThemeColor(key, color)` to change one theme color:

```lua
Window:SetThemeColor("Accent", Color3.fromRGB(255, 80, 160))
```

Supported color keys are:

`Background`, `Tab`, `Outline`, `Inline`, `Text`, `InactiveText`, `Accent`, `Element`, `Gradient`, `Shadow`, and `HoveredElement`.

### Fonts

Built-in font names:

- `Inter`
- `Builder Sans`
- `Roboto`
- `Montserrat`
- `Source Sans Pro`
- `Ubuntu`
- `Nunito`
- `Arimo`

Set the font during creation with `Font = "Inter"`, or change it later:

```lua
Window:SetFont("Roboto")
```

`SetFont` also accepts a Roblox font-family asset string understood by `Font.new`.

### Text weight

Supported text weights are `Regular`, `Medium`, `SemiBold`, and `Bold`:

```lua
Window:SetTextWeight("SemiBold")
```

### Text casing

Supported casing modes:

- `"Normal"`
- `"Lower Case"`
- `"Upper Case"`
- `"Bold Case"` (uppercase text with bold weight)

Example:

```lua
Window:SetCasing("Upper Case")
```

---

## Window methods

| Method | Description |
|---|---|
| `Window:Category(name)` | Adds a category heading to the sidebar. |
| `Window:Tab(options)` | Creates and returns a tab. |
| `Window:SelectTab(tab, instant)` | Selects a tab. `instant = true` skips the transition. |
| `Window:SetSize(width, height)` | Changes the window size in pixels, subject to its minimum size. |
| `Window:SetVisible(visible)` | Shows or hides the window. |
| `Window:Toggle()` | Toggles the window's visibility. |
| `Window:Notify(options)` | Displays a notification. Accepts a string or an options table. |
| `Window:OpenSearch()` | Opens the control search overlay. |
| `Window:CloseSearch()` | Closes the search overlay. |
| `Window:ApplyTheme(name, silent)` | Applies one of the built-in themes. |
| `Window:SetThemeColor(key, color)` | Changes one theme color. |
| `Window:SetCasing(name, silent)` | Changes text casing. |
| `Window:SetFont(name)` | Changes the font family. |
| `Window:SetTextWeight(name)` | Changes the default text weight. |
| `Window:BuildSettings(tab)` | Builds the settings interface inside the given tab. |
| `Window:SaveConfig(name)` | Saves the current supported control values. |
| `Window:LoadConfig(name)` | Loads a configuration; returns `true` if one was found and loaded, otherwise `false`. |
| `Window:ListConfigs()` | Returns the available configuration names. |
| `Window:DeleteConfig(name)` | Deletes a configuration. |
| `Window:Destroy()` | Disconnects the window's connections and destroys its UI. |

### Notifications

`Window:Notify()` accepts either a text string or an options table:

```lua
Window:Notify("Configuration loaded")

Window:Notify({
    Text = "Settings saved successfully",
    Icon = "check",
    Duration = 3
})
```

Options:

| Option | Type | Default | Description |
|---|---|---|---|
| `Text` | `string` | — | Notification message. |
| `Icon` | `string` | `"check"` | Built-in icon name or image asset string. |
| `Duration` | `number` | `3` | Time in seconds before the notification is dismissed. |

Notifications stack automatically. The library limits the visible stack to six notifications.

### Search

The search button is built into the sidebar. It searches section names and indexed control names and lets the user jump to the matching item. Search displays up to 30 results. Controls created with `Indexed = false` are omitted from the item search index; section names remain searchable.

### Visibility and menu key

The window's default menu key is `RightShift`. Change it with the `MenuKey` option when creating the window. You can also control visibility from code:

```lua
Window:SetVisible(false)
Window:SetVisible(true)
Window:Toggle()
```

---

## Built-in icons

Blossom draws its built-in icons directly in the UI. The icon names included in the source are:

`target`, `bullet`, `smile`, `globe`, `bomb`, `file`, `gear`, `robot`, `wrench`, `cube`, `search`, `user`, `key`, `grip`, `check`, `layout`, `reset`, and `logo`.

Example:

```lua
local Tab = Window:Tab({ Name = "Combat", Icon = "target" })
local Section = Tab:Section({ Name = "Main", Icon = "robot", Side = 1 })
```

For an image instead of a built-in icon, pass an asset string:

```lua
local Tab = Window:Tab({
    Name = "Custom",
    Icon = "rbxassetid://1234567890"
})
```

If an unknown built-in icon name is supplied, the library falls back to the `cube` icon.

---

## Notes and limitations

- Blossom is designed as a client-side Roblox UI library.
- The window has two content columns per tab. Use section `Side = 1` or `Side = 2` to choose the column.
- Toggle callbacks receive a boolean. Slider callbacks receive a number. RangeSlider callbacks receive a two-element array. Colorpicker callbacks receive `(Color3, alpha)`. Dropdown and Listbox callbacks receive the selected value (or a selection dictionary for a multi-select dropdown). Button callbacks receive no arguments.
- Callbacks are started with `task.spawn`; do not depend on a callback returning a value to the control-creation call.
- `NoSave` and `Flag` apply to controls registered for configuration storage. Buttons, labels, and dividers are not saved as values.
- The `Listbox` has no `Default` option. Call `:Set(value, true)` after creating it to establish an initial selection without firing its callback.
- A normal dropdown uses a single value. A multi-select dropdown uses a dictionary for `.Value` and an array for its `Default` and `:Set()` input.
- `Slider:Set()` clamps and rounds its value. `RangeSlider:Set()` sorts the two endpoints but expects you to supply values within the configured range.
- File-based configuration persistence depends on the file functions being available in the runtime. The fallback memory store is temporary.
- This README documents the API implemented in the supplied `Blossom.luau` source. It does not assume undocumented controls or additional functions.

---

## Full example

The following example brings several parts of the API together:

```lua
local Blossom = loadstring(readfile("Blossom.luau"))()

local Window = Blossom.new({
    Title = "Example UI",
    Script = "example.lua",
    Build = "1.0.0",
    Theme = "Obsidian",
    MenuKey = Enum.KeyCode.RightShift,
    Font = "Inter",
    Resizable = true
})

Window:Category("Main")

local MainTab = Window:Tab({ Name = "Main", Icon = "layout" })
local Main = MainTab:Section({ Name = "General", Icon = "gear", Side = 1 })
local Extra = MainTab:Section({ Name = "Extra", Icon = "cube", Side = 2 })

local Enabled = Main:Toggle({
    Name = "Enabled",
    Default = false,
    Keybind = Enum.KeyCode.E,
    KeybindMode = "Toggle",
    Callback = function(value)
        print("Enabled:", value)
    end
})

local Strength = Main:Slider({
    Name = "Strength",
    Min = 0,
    Max = 100,
    Default = 50,
    Suffix = "%",
    Callback = function(value)
        print("Strength:", value)
    end
})

local Mode = Extra:Dropdown({
    Name = "Mode",
    Options = { "Legit", "Normal", "Extreme" },
    Default = "Normal",
    Callback = function(value)
        print("Mode:", value)
    end
})

local Accent = Extra:Colorpicker({
    Name = "Accent",
    Default = Color3.fromRGB(160, 100, 255),
    Callback = function(color, alpha)
        print("Accent changed:", color, alpha)
    end
})

Extra:Button({
    Name = "Show Notification",
    Callback = function()
        Window:Notify({
            Text = "Hello from Blossom!",
            Icon = "check",
            Duration = 3
        })
    end
})

local SettingsTab = Window:Tab({ Name = "Settings", Icon = "gear" })
Window:BuildSettings(SettingsTab)

-- Programmatic updates:
Enabled:Set(true)
Strength:Set(75)
Mode:Set("Extreme")

-- Configuration example:
Window:SaveConfig("default")
```


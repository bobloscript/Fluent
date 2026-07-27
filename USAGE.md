# Fluent (mirror)

UI library for Roblox executors / Potassium.

**Upstream:** [dawid-scripts/Fluent](https://github.com/dawid-scripts/Fluent) (MIT)  
**This copy:** personal mirror for reliable `HttpGet` + offline `build/main.lua`.

## Load

```lua
local Fluent = loadstring(game:HttpGet(
  "https://github.com/bobloscript/Fluent/releases/latest/download/main.lua"
))()
```

Offline (Potassium workspace):

```lua
local Fluent = loadstring(readfile("Fluent/main.lua"))()
```

## API cheat sheet

| Call | Purpose |
|------|---------|
| `Fluent:CreateWindow({ Title, SubTitle, Size, Theme, Acrylic, MinimizeKey, TabWidth })` | Main window |
| `Window:AddTab({ Title, Icon })` | Left tab (Lucide icon name) |
| `Tab:AddToggle(id, { Title, Default, Callback })` | Toggle → `Fluent.Options[id].Value` |
| `Tab:AddSlider(id, { Title, Min, Max, Default, Rounding })` | Slider |
| `Tab:AddDropdown(id, { Title, Values, Multi, Default })` | Dropdown |
| `Tab:AddButton({ Title, Description, Callback })` | Button |
| `Tab:AddParagraph({ Title, Content })` | Text block |
| `Tab:AddInput(id, { Title, Default, Placeholder, Numeric, Finished })` | Text input |
| `Tab:AddKeybind(id, { Title, Mode, Default })` | Keybind (`Toggle`/`Hold`/`Always`) |
| `Tab:AddColorpicker(id, { Title, Default, Transparency })` | Color |
| `Tab:AddSection(name)` | Section header |
| `Fluent:Notify({ Title, Content, SubContent, Duration })` | Toast |
| `Window:Dialog({ Title, Content, Buttons })` | Modal |
| `Window:SelectTab(1)` | Select first tab |
| `Fluent.Unloaded` | `true` after UI destroyed — stop loops |

Themes: `Dark`, `Darker`, `Light`, `Aqua`, `Amethyst`, `Rose`.

## Addons

```lua
local SaveManager = loadstring(game:HttpGet(
  "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/SaveManager.lua"
))()
local InterfaceManager = loadstring(game:HttpGet(
  "https://raw.githubusercontent.com/dawid-scripts/Fluent/master/Addons/InterfaceManager.lua"
))()

SaveManager:SetLibrary(Fluent)
InterfaceManager:SetLibrary(Fluent)
SaveManager:IgnoreThemeSettings()
InterfaceManager:SetFolder("MyHub")
SaveManager:SetFolder("MyHub/GameName")
InterfaceManager:BuildInterfaceSection(Tabs.Settings)
SaveManager:BuildConfigSection(Tabs.Settings)
SaveManager:LoadAutoloadConfig()
```

## Tips for autofarms

1. Keep `Acrylic = false` (blur can look suspicious / cost FPS).
2. Drive loops with `Fluent.Options.MyToggle.Value`, not a separate table (or sync both in `Callback`).
3. Break loops when `Fluent.Unloaded`.
4. Use `SaveManager` so delays/filters persist across sessions.
5. Ship `build/main.lua` as a GitHub **Release** asset named `main.lua` so `releases/latest/download/main.lua` works.

## License

MIT — see [LICENSE](LICENSE). Keep original copyright notices when redistributing.

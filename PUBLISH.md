# Push this Fluent mirror to YOUR GitHub

GitHub account used: **bobloscript**  
Repo: https://github.com/bobloscript/Fluent

## 1) Login (one time)

In PowerShell:

```powershell
gh auth login
```

Choose: GitHub.com → HTTPS → Login with browser.

## 2) Create repo + push

```powershell
cd E:\Scripter\Fluent

git remote rename origin upstream
gh repo create Fluent --public --source=. --remote=origin --description "Fluent UI library mirror (MIT, upstream dawid-scripts/Fluent)"

# include usage guide + release bundle
git add USAGE.md build/main.lua
git commit -m "Add USAGE guide and bundled main.lua for releases"
git push -u origin master

# publish release asset (so loadstring HttpGet .../releases/latest/download/main.lua works)
gh release create v1.0.0 build/main.lua --title "v1.0.0" --notes "Bundled Fluent main.lua (MIT). Upstream: dawid-scripts/Fluent"
```

After that, load with:

```lua
local Fluent = loadstring(game:HttpGet(
  "https://github.com/ordenhub/Fluent/releases/latest/download/main.lua"
))()
```

## Notes

- Keep `LICENSE` and credit **dawid-scripts** (MIT).
- Prefer **fork** on GitHub UI if you want upstream link: https://github.com/dawid-scripts/Fluent/fork
- Local offline copy for Potassium: `workspace/Fluent/main.lua`

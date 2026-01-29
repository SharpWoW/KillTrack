# KillTrack Compatibility Fixes

This document details the changes made to fix KillTrack addon compatibility with modern World of Warcraft clients (10.x / Dragonflight and later).

## Overview

The addon was failing to load due to deprecated/removed Blizzard API functions. The following errors were reported:

1. `KillTrack.lua:33: attempt to call global 'GetAddOnMetadata' (a nil value)`
2. `MobList.lua:29: attempt to index field 'Sort' (a nil value)`
3. `Options.lua:257: attempt to call global 'InterfaceOptions_AddCategory' (a nil value)`
4. `Command.lua:68: attempt to call method 'Msg' (a nil value)`

---

## Fix 1: GetAddOnMetadata API Change

**File:** `KillTrack.lua` (Line ~33)

**Problem:** In WoW 10.0 (Dragonflight), Blizzard moved `GetAddOnMetadata` into the `C_AddOns` namespace. The old global function no longer exists.

**Before:**
```lua
local NO_NAME = "<No Name>"

KT.Name = NAME
KT.Version = GetAddOnMetadata(NAME, "Version")
KT.Events = {}
```

**After:**
```lua
local NO_NAME = "<No Name>"

-- Compatibility for GetAddOnMetadata (renamed in WoW 10.x)
local GetAddOnMetadata = C_AddOns and C_AddOns.GetAddOnMetadata or GetAddOnMetadata

KT.Name = NAME
KT.Version = GetAddOnMetadata(NAME, "Version")
KT.Events = {}
```

**Explanation:** This compatibility shim checks if `C_AddOns.GetAddOnMetadata` exists (modern API) and uses it; otherwise it falls back to the old global `GetAddOnMetadata` for backward compatibility with older WoW versions.

---

## Fix 2: KT.Sort Load Order Issue

**File:** `MobList.lua` (Line 29)

**Problem:** Due to the TOC file load order, `MobList.lua` is executed before `KillTrack.lua` finishes. At the moment line 29 runs, `KT.Sort` hasn't been defined yet, causing a nil index error.

**Before:**
```lua
local Sort = KT.Sort.Desc
local Mobs = nil
```

**After:**
```lua
local Sort = nil -- Initialized later in ML:Show() since KT.Sort may not exist yet
local Mobs = nil
```

**Explanation:** By initializing `Sort` to `nil`, we defer the actual value assignment to runtime. The `UpdateMobs()` function already has fallback logic: `sort = (sort or Sort) or KT.Sort.Desc`, which correctly handles this case when the mob list is actually displayed.

---

## Fix 3: Interface Options API Removal

**File:** `Options.lua` (Lines ~65-81, ~257-267)

**Problem:** WoW 10.0 completely replaced the old Interface Options system with a new Settings API. The following functions were removed:
- `InterfaceOptions_AddCategory()`
- `InterfaceOptionsFrame_OpenToCategory()`
- `InterfaceOptionsFrame` (frame reference)

### Part A: HideBlizzOptions and Open Functions

**Before:**
```lua
local function HideBlizzOptions()
    HideUIPanel(InterfaceOptionsFrame)
    HideUIPanel(GameMenuFrame)
end

function Opt:Open()
    InterfaceOptionsFrame_OpenToCategory(panel)
    InterfaceOptionsFrame_OpenToCategory(panel)
end
```

**After:**
```lua
local function HideBlizzOptions()
    if SettingsPanel then
        HideUIPanel(SettingsPanel)
    elseif InterfaceOptionsFrame then
        HideUIPanel(InterfaceOptionsFrame)
    end
    HideUIPanel(GameMenuFrame)
end

function Opt:Open()
    if Settings and Settings.OpenToCategory and Opt.Category then
        Settings.OpenToCategory(Opt.Category)
    elseif InterfaceOptionsFrame_OpenToCategory then
        InterfaceOptionsFrame_OpenToCategory(panel)
        InterfaceOptionsFrame_OpenToCategory(panel)
    end
end
```

### Part B: Category Registration

**Before:**
```lua
panel:SetScript("OnShow", function(self) Opt.Show(self) end)

InterfaceOptions_AddCategory(panel)
```

**After:**
```lua
panel:SetScript("OnShow", function(self) Opt.Show(self) end)

-- Register with modern Settings API (WoW 10.x+) or fallback to legacy
if Settings and Settings.RegisterCanvasLayoutCategory then
    local category = Settings.RegisterCanvasLayoutCategory(panel, panel.name)
    Settings.RegisterAddOnCategory(category)
    Opt.Category = category
else
    InterfaceOptions_AddCategory(panel)
end
```

**Explanation:** The new Settings API uses `Settings.RegisterCanvasLayoutCategory()` to create a category and `Settings.RegisterAddOnCategory()` to register it. The category object is stored in `Opt.Category` for use when opening the settings panel via `Settings.OpenToCategory()`.

---

## Fix 4: KT:Msg Nil Error (Cascading Failure)

**File:** `Command.lua` (Line 68)

**Problem:** This was not a direct bug in Command.lua. It was a **cascading failure** caused by Fix #1.

**Explanation:** When `KillTrack.lua` crashed at line 33 due to the `GetAddOnMetadata` error, the file stopped executing. The `KT:Msg` function is defined at line 586 of `KillTrack.lua`, so it was never created. Any subsequent code trying to call `KT:Msg()` would fail with a nil error.

**Resolution:** Fixing the root cause (Fix #1) automatically resolves this error. No changes to `Command.lua` were necessary.

---

## Summary of API Changes (WoW 10.0+)

| Old API | New API |
|---------|---------|
| `GetAddOnMetadata()` | `C_AddOns.GetAddOnMetadata()` |
| `InterfaceOptions_AddCategory()` | `Settings.RegisterCanvasLayoutCategory()` + `Settings.RegisterAddOnCategory()` |
| `InterfaceOptionsFrame_OpenToCategory()` | `Settings.OpenToCategory()` |
| `InterfaceOptionsFrame` | `SettingsPanel` |

---

## Compatibility

These fixes maintain backward compatibility with older WoW versions by checking for the existence of new APIs before using them, falling back to legacy APIs when necessary.

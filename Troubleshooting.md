# Troubleshooting

Common issues and solutions for Smart!.

---

## ⌨️ Keybind Issues

### Keybinds Not Working

**Symptoms:** Pressing Smart! keys does nothing

**Solutions:**
1. **Check keybind settings** — Go to Options > Keybindings > Smart! Scaling Controls
2. **Look for conflicts** — Another mod or game function may use the same key
3. **Rebind the key** — Try a different key assignment
4. **Restart the game** — Some keybind changes require restart

---

### InfiniteNudge Compatibility

**Symptoms:** Holding modifier keys doesn't prevent rotation when scrolling

**Cause:** InfiniteNudge mod intercepts scroll wheel input

**Solutions:**
1. **Use NumPad instead** — NumPad 8/5 work without scroll wheel
2. **Disable InfiniteNudge** — If you don't need it
3. **Use Smart! Panel** — Press K for visual controls

---

## 🏗️ Building Issues

### Items Overlapping

**Symptoms:** Placed items clip into each other

**Solutions:**
1. **Add spacing** — Hold `;` and scroll to add gaps
2. **Check item dimensions** — Some items need more space
3. **Verify spacing axis** — Use NumPad 0 to cycle axes

---

### Grid Too Large Warning

**Symptoms:** Warning appears when scaling

**This is intentional!** Smart! warns you when grids exceed 100 items to prevent:
- Accidental resource consumption
- Performance issues
- Placement mistakes

**Solutions:**
1. **Proceed if intentional** — Warning doesn't prevent placement
2. **Break into sections** — Build in smaller batches
3. **Check resources** — Ensure you have enough materials

---

### Wrong Recipe on Buildings

**Symptoms:** Placed buildings have default/wrong recipe

**Solutions:**
1. **Use Recipe Selection** — Hold U before placing to select recipe
2. **Use Smart! Panel** — Press K and use recipe dropdown
3. **Use Extend** — Clone from a correctly-configured building

---

## 🔗 Auto-Connect Issues

### Belts/Pipes Not Connecting

**Symptoms:** Auto-connect preview doesn't appear or connections missing

**Solutions:**
1. **Check if enabled** — Hold U while aiming distributor, verify enabled
2. **Check range** — Move closer to target buildings
3. **Check compatibility** — Ensure connector types match (input/output)
4. **Check tier** — Verify belt/pipe tier is unlocked

---

### Power Not Connecting

**Symptoms:** Power poles don't auto-connect

**Solutions:**
1. **Check if enabled** — Hold U while aiming power pole
2. **Increase range** — Adjust connection range setting
3. **Check reserved slots** — Ensure poles have available slots

---

## 🔄 Extend Issues

### Extend Preview Not Showing

**Symptoms:** No manifold preview when aiming at existing building

**Solutions:**
1. **Same building type** — Must hold matching hologram type
2. **Check for manifold** — Source must have connected distributors
3. **Aim directly** — Point at the production building, not the distributor

---

### Some Connections Missing After Extend

**Symptoms:** Cloned manifold has fewer connections than source

**Cause:** Source connectors were already occupied

**This is intentional!** Extend intelligently skips occupied connectors.

**Solutions:**
1. **Check source** — Verify source connectors are available
2. **Manual connection** — Add missing connections manually
3. **Use fresh source** — Extend from an unconnected building

---

### Belts/Pipes Not Flowing

**Symptoms:** Extended manifold doesn't transport items/fluids

**Solutions:**
1. **Check source** — Verify source manifold is working
2. **Check tier compatibility** — Ensure belt/pipe tiers match
3. **Check recipes** — Verify buildings have correct recipes set

---

## 🖥️ Display Issues

### HUD Not Showing

**Symptoms:** Smart! HUD elements not visible

**Solutions:**
1. **Check HUD settings** — Verify game HUD is enabled
2. **Check mod status** — Ensure Smart! is enabled in SMM
3. **Restart game** — Some display issues resolve on restart

---

### Smart! Panel Not Opening

**Symptoms:** Pressing K does nothing

**Solutions:**
1. **Must have hologram** — Panel only opens with active hologram
2. **Check keybind** — Verify K is bound in Options
3. **Check for conflicts** — Another mod may use K

---

## 🎮 Multiplayer Issues

### Multiplayer Not Working

**Current Status:** Multiplayer is **not officially supported** but under active testing.

**Known Issues:**
- Partial functionality in some scenarios
- Sync issues between players
- Some features may not replicate

**Recommendation:** Use Smart! in single-player for now. Multiplayer support is planned for a future update.

---

## 📋 Unsupported Items

### Item Won't Scale

**Symptoms:** Scaling doesn't work for certain items

**Currently Unsupported:**
- Resource extractors (Miners, Oil Pumps, Water Extractors)
- Wall/floor holes (conveyor holes, pipe holes)
- Some roof pieces
- Signs and displays
- Beams and pillars

**These items require multi-click or drag placement** which Smart! doesn't yet support.

**Status:** Support for additional items is planned for future updates.

---

## 🐛 Reporting Bugs

If you encounter an issue not listed here:

1. **Check Discord** — [discord.gg/SgXY4CwXYw](https://discord.gg/SgXY4CwXYw) — Someone may have a solution
2. **Search existing issues** — [GitHub Issues](https://github.com/SmartFoundations/SmartIssueTracker/issues)
3. **Report new bug** — Create a new issue with:
   - Smart! version
   - Satisfactory version
   - Steps to reproduce
   - Screenshots/video if possible
   - Other mods installed

---

## 💬 Getting Help

- **[Discord](https://discord.gg/SgXY4CwXYw)** — Fastest response, community support
- **[GitHub Issues](https://github.com/SmartFoundations/SmartIssueTracker/issues)** — Bug reports and feature requests
- **[Settings](Settings)** — Mod configuration options

---

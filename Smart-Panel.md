# Smart! Panel

<!-- TODO: Add screenshot of Smart! Panel open -->
> 📸 **[Placeholder: Full Smart! Panel screenshot]**

The **Smart! Panel** is a visual settings interface that lets you configure all Smart! options without memorizing keybinds. Press **K** to open it anytime you have a hologram active.

---

## Opening the Panel

| Action | Key |
|--------|-----|
| Open/Close Panel | `K` |
| Apply Changes | Click **Apply** button |
| Cancel/Close | `Escape` |

---

## Panel Sections

The Smart! Panel shows **all core settings** plus **contextual sections** based on what you're aiming.

### Always Visible

#### Apply Immediately
- **Checkbox** at top — Enable for real-time updates as you adjust values

#### Grid Controls
- **X, Y, Z SpinBoxes** — Enter exact grid counts (slider up to 100, type for higher)
- **+/- Direction Toggles** — Control expansion direction per axis
- **Grid Total** — Shows total count (e.g., "24 items")
- **Grid Warning** — Yellow (100+) or Red (500+) warning for large grids

#### Spacing Controls
- **X, Y, Z SpinBoxes** — Gap between items in meters (e.g., 2.0m)

#### Steps Controls
- **X SpinBox** — Vertical rise per column (meters)
- **Y SpinBox** — Vertical rise per row (meters)

#### Stagger Controls
- **X SpinBox** — Sideways offset per row (meters)
- **Y SpinBox** — Forward offset per row (meters)
- **ZX SpinBox** — Lean forward per column (meters)
- **ZY SpinBox** — Lean sideways per row (meters)

#### Rotation Controls
- **Z SpinBox** — Degrees of rotation per item (-180° to +180°)

<!-- TODO: Add screenshot of grid section -->
> 📸 **[Placeholder: Grid and transform controls]**

---

### Contextual: Recipe Selection

**Appears when:** Aiming a production building hologram (Constructor, Assembler, etc.)

- **Recipe Icon** — Shows selected recipe's product
- **Recipe Dropdown** — All compatible recipes with input/output rates
- **Clear Button** — Remove recipe selection
- **Recipe Details** — Per-minute rates and grid totals

<!-- TODO: Add screenshot of recipe dropdown -->
> 📸 **[Placeholder: Recipe selection section]**

---

### Contextual: Belt Auto-Connect

**Appears when:** Aiming a Splitter or Merger hologram

- **Enabled** checkbox — Turn belt auto-connect on/off
- **Main Tier** dropdown — Belt tier for distributor chains (Auto, Mk.1-6)
- **To Building Tier** dropdown — Belt tier for building connections (Auto, Mk.1-6)
- **Chain** checkbox — Connect distributors to each other

---

### Contextual: Pipe Auto-Connect

**Appears when:** Aiming a Pipeline Junction hologram

- **Enabled** checkbox — Turn pipe auto-connect on/off
- **Main Tier** dropdown — Pipe tier for junction chains (Auto, Mk.1-2)
- **To Building Tier** dropdown — Pipe tier for building connections (Auto, Mk.1-2)
- **Flow Indicator** checkbox — Use pipes with flow indicators (only if clean pipes unlocked)

---

### Contextual: Power Auto-Connect

**Appears when:** Aiming a Power Pole hologram

- **Enabled** checkbox — Turn power auto-connect on/off
- **Grid Axis** dropdown — Which axes to connect along (Auto, X only, Y only, X+Y)
- **Reserved** dropdown — Connection slots to leave open (0-4)

<!-- TODO: Add screenshot of auto-connect section -->
> 📸 **[Placeholder: Auto-connect settings section]**

---

## Applying Changes

Changes in the Smart! Panel don't take effect until you apply them:

| Method | Behavior |
|--------|----------|
| **Apply Button** | Click to apply all current settings |
| **Enter Key** | Press Enter in any SpinBox to apply immediately |
| **Apply Immediately** | Checkbox — when enabled, changes apply as you adjust |

**Note:** "Apply Immediately" is automatically disabled for large grids (500+) to prevent performance issues.

---

## Why Use the Panel?

### For New Users
- **No memorization** — See all options visually
- **Discoverable** — Learn what Smart! can do
- **Batch changes** — Set multiple values, then apply once

### For Experienced Users
- **Precise input** — Type exact numbers
- **Quick recipes** — Dropdown faster than cycling
- **Complex setups** — Configure multiple settings at once

---

## Workflow Example

### Setting Up a Production Row with Auto-Connect

**Step 1: Place the Constructors**
1. Select a Constructor hologram
2. Press **K** to open Smart! Panel
3. Set **X = 8** in the SpinBox
4. Select **Iron Plate** from recipe dropdown
5. Click **Apply**
6. Place your 8 Constructors

**Step 2: Add Auto-Connected Distributors**
1. Select a Splitter hologram
2. Press **K** to open Smart! Panel
3. Set **X = 8** to match your Constructors
4. Enable **Belt Auto-Connect** and set tier
5. Click **Apply**
6. Place near your Constructors — belts connect automatically!

<!-- TODO: Add GIF of this workflow -->
> 🎬 **[Placeholder: GIF of panel workflow]**

**Note:** Auto-Connect settings are only available when aiming distributors (splitters/mergers), pipeline junctions, or power poles — not production buildings.

---

## Tips

- **Drag to move** — Right-click and drag to reposition the panel
- **Escape to cancel** — Reverts uncommitted changes and closes
- **Enter to apply** — Press Enter in any field to apply immediately
- **Apply Immediately** — Enable checkbox for real-time updates as you adjust
- **Works with all features** — Scaling, spacing, steps, stagger, rotation
- **Combine with keybinds** — Use panel for setup, keybinds for quick tweaks

---

## Related Features

- **[Keybinds](Keybinds)** — Keyboard-based controls
- **[Scaling](Scaling)** — Grid building basics
- **[Auto-Connect](Auto-Connect)** — Automatic connections
- **[Recipe Selection](Recipe-Selection)** — Recipe cycling
- **[Settings](Settings)** — Persistent mod settings (Options → Mods)

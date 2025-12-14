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

### Grid Controls

<!-- TODO: Add screenshot of grid section -->
> 📸 **[Placeholder: Grid controls section]**

- **X, Y, Z SpinBoxes** — Enter exact grid counts (slider up to 100, type for higher)
- **+/- Direction Toggles** — Control expansion direction per axis
- **Grid Warning** — Yellow (100+) or Red (500+) warning for large grids

### Recipe Selection

<!-- TODO: Add screenshot of recipe dropdown -->
> 📸 **[Placeholder: Recipe selection dropdown]**

Available when aiming a production building hologram:
- **Dropdown menu** — All compatible recipes
- **Recipe icons** — Visual identification
- **Per-minute rates** — Input/output quantities

### Auto-Connect Settings

<!-- TODO: Add screenshot of auto-connect section -->
> 📸 **[Placeholder: Auto-connect settings section]**

Available when aiming distributor, junction, or power pole holograms:
- **Enable/Disable toggles** — Control auto-connect behavior
- **Tier selection** — Choose belt/pipe tier (Auto or Mk.1-6)
- **Connection options** — Distributor-to-building, distributor-to-distributor

### Large Grid Warnings

When your grid exceeds 100 holograms, the panel displays a safety warning:
- **Yellow warning** — 100-500 items
- **Red warning** — 500+ items (Apply Immediately auto-disabled)
- Helps prevent accidental massive builds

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

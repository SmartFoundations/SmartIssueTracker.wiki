# Auto-Connect

<!-- TODO: Add hero image showing auto-connected belts -->
> 📸 **[Placeholder: Splitters with auto-connected belts to buildings]**

**Auto-Connect** automatically creates belt, pipe, and power connections when you place distributors, junctions, power poles, or stackable support poles near compatible buildings.

---

## What is Auto-Connect?

When enabled, Auto-Connect:
- Detects nearby buildings with compatible connectors
- Creates belt/pipe/power connections automatically
- Shows preview holograms before you place
- Works with scaling for instant manifold setups

---

## Five Types of Auto-Connect

### Belt Auto-Connect (v23.0.0)
- **Splitters/Mergers** → **Production Buildings**
- **Splitters/Mergers** → **Other Splitters/Mergers** (manifolds)

### Pipe Auto-Connect (v23.1.0)
- **Pipeline Junctions** → **Production Buildings**
- **Pipeline Junctions** → **Other Junctions** (manifolds)

### Power Auto-Connect (v23.2.0)
- **Power Poles** → **Buildings**
- **Power Poles** → **Other Power Poles** (grids)

### Stackable Conveyor Pole Auto-Connect (v24.1.0)
- **Stackable Conveyor Poles** → **Other Stackable Conveyor Poles** (long-distance belt runs)
- Defaults to 55m spacing for maximum belt length

### Stackable Pipeline Support Auto-Connect (v24.1.0)
- **Stackable Pipeline Supports** → **Other Stackable Pipeline Supports** (long-distance pipe runs)
- Defaults to 55m spacing for maximum pipe length

---

## Controls

| Action | Default Key | Description |
|--------|-------------|-------------|
| Activate Settings | `U` (hold) | While aiming distributor/junction/pole |
| Cycle Setting | `NumPad 0` (while holding `U`) | Switch between options |
| Adjust Value | `Scroll` or `NumPad 8/5` (while holding `U`) | Change setting |

---

## Configurable Settings

Settings can be adjusted via keybinds (hold `U`) or the **Smart! Panel** (press `K`).

### For Belt Distributors (Splitters/Mergers)
- **Enable/Disable** — Turn belt auto-connect on/off
- **Main Tier** — Belt tier for distributor-to-distributor connections (Auto or Mk.1-6)
- **To Building Tier** — Belt tier for distributor-to-building connections (Auto or Mk.1-6)
- **Chain** — Connect distributors to each other in a chain (manifold)

### For Pipe Junctions
- **Enable/Disable** — Turn pipe auto-connect on/off
- **Main Tier** — Pipe tier for junction-to-junction connections (Auto or Mk.1-2)
- **To Building Tier** — Pipe tier for junction-to-building connections (Auto or Mk.1-2)
- **Flow Indicator** — Use pipes with flow indicators (only available after unlocking clean pipes)

### For Power Poles
- **Enable/Disable** — Turn power auto-connect on/off
- **Grid Axis** — Which axes to connect along (Auto, X only, Y only, X+Y)
- **Reserved** — Number of connection slots to leave open per pole

---

## Smart! Panel Integration

The Smart! Panel (**K**) shows contextual Auto-Connect settings based on what you're aiming:

| Hologram Type | Panel Shows |
|---------------|-------------|
| **Splitter/Merger** | Belt Auto-Connect settings |
| **Pipeline Junction** | Pipe Auto-Connect settings |
| **Power Pole** | Power Auto-Connect settings |
| **Other buildings** | No auto-connect section |

### Belt Settings in Panel
- **Enabled** checkbox
- **Main Tier** dropdown (Auto, Mk.1-6)
- **To Building Tier** dropdown (Auto, Mk.1-6)
- **Chain** checkbox

### Pipe Settings in Panel
- **Enabled** checkbox
- **Main Tier** dropdown (Auto, Mk.1-2)
- **To Building Tier** dropdown (Auto, Mk.1-2)
- **Flow Indicator** checkbox (only if clean pipes unlocked)

### Power Settings in Panel
- **Enabled** checkbox
- **Grid Axis** dropdown (Auto, X only, Y only, X+Y)
- **Reserved** dropdown (0-4 slots)

<!-- TODO: Add screenshot of auto-connect in Smart! Panel -->
> 📸 **[Placeholder: Smart! Panel showing belt auto-connect settings]**

---

## Step-by-Step Example

### Auto-Connecting Constructors

1. Place **4 Constructors** in a row (use Scaling!)
2. Select a **Splitter** hologram
3. Aim near the Constructors
4. See belt preview holograms appear
5. Place — belts connect automatically!

<!-- TODO: Add GIF showing auto-connect workflow -->
> 🎬 **[Placeholder: GIF of auto-connecting to Constructors]**

---

## Tips

1. **Use with Scaling** — Scale distributors, auto-connect handles the rest
2. **Check tier settings** — Ensure belt/pipe tier matches your needs
3. **Preview before placing** — Holograms show exactly what will connect
4. **Adjust range for power** — Increase range for spread-out builds

---

## Related Features

- **[Scaling](Scaling)** — Create distributor grids
- **[Extend](Extend)** — Clone existing manifolds
- **[Smart! Panel](Smart-Panel)** — In-game auto-connect settings
- **[Settings](Settings)** — Persistent auto-connect defaults

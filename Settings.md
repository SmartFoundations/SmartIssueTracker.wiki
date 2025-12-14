# Settings

<!-- TODO: Add screenshot of mod settings menu -->
> 📸 **[Placeholder: Smart! settings in Options → Mods menu]**

Smart! has two types of settings: **Mod Settings** (persistent, accessed via game menu) and **Smart! Panel** (in-game, contextual). This page covers the **Mod Settings**.

---

## Accessing Settings

1. Open the game menu (**Escape**)
2. Go to **Options**
3. Select **Mods** tab
4. Click **Smart! Foundations**

Settings are saved automatically and persist across sessions.

---

## Display Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Show HUD** | On | Display the Smart! HUD overlay while building |
| **Show Arrows** | On | Display scaling direction arrows on holograms |
| **HUD Scale** | 1.0 | Size multiplier for HUD text (0.5 = half, 2.0 = double) |

---

## Control Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Player-Relative Controls** | Off | Control orientation mode |

### Control Modes Explained

- **Off (Hologram-Relative)** — X/Y/Z axes are relative to the hologram's orientation
- **On (Player-Relative)** — Controls are relative to your camera direction (Left/Right/Forward/Back)

---

## Belt Auto-Connect Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | On | Master toggle for belt auto-connect |
| **Chain Distributors** | On | Connect distributors to each other (manifold chains) |
| **Mode** | Always | When to apply auto-connect (Always/Once/Never) |
| **Main Belt Tier** | Auto | Belt tier for distributor-to-distributor connections |
| **Building Belt Tier** | Auto | Belt tier for distributor-to-building connections |

### Auto-Connect Modes

- **Always** — Apply auto-connect every time you place
- **Once** — Apply only on first placement, then manual
- **Never** — Disable auto-connect (manual connections only)

### Belt Tier Options

- **Auto** — Use highest unlocked tier
- **Mk.1 - Mk.6** — Force specific belt tier

---

## Pipe Auto-Connect Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | On | Master toggle for pipe auto-connect |
| **Main Pipe Tier** | Auto | Pipe tier for junction-to-junction connections |
| **Building Pipe Tier** | Auto | Pipe tier for junction-to-building connections |
| **Flow Indicator** | On | Use pipes with flow direction indicators |

### Pipe Tier Options

- **Auto** — Use highest unlocked tier
- **Mk.1 - Mk.2** — Force specific pipe tier

**Note:** Flow Indicator option only appears after unlocking clean pipes (Mk.2).

---

## Power Auto-Connect Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | On | Master toggle for power auto-connect |
| **Grid Axis** | Auto | Which axes to connect along |
| **Connection Range** | Default | How far to search for connections |
| **Reserved Slots** | 0 | Connection slots to leave open per pole |

### Grid Axis Options

- **Auto** — Smart detection based on grid shape
- **X Only** — Connect along X axis only
- **Y Only** — Connect along Y axis only
- **X + Y** — Connect along both axes

### Power Pole Limits

Each power pole tier has a maximum connection limit:

| Pole Type | Max Connections |
|-----------|-----------------|
| Mk.1 Power Pole | 4 |
| Mk.2 Power Pole | 7 |
| Mk.3 Power Pole | 10 |

**Note:** Wall Power Poles are not yet supported by Power Auto-Connect.

---

## Settings vs Smart! Panel

| Aspect | Mod Settings | Smart! Panel |
|--------|--------------|--------------|
| **Access** | Options → Mods menu | Press **K** in-game |
| **Persistence** | Saved permanently | Session only |
| **Scope** | Global defaults | Current hologram |
| **When to use** | Set preferences once | Adjust per-build |

**Tip:** Use Mod Settings to set your preferred defaults, then use the Smart! Panel for per-build adjustments.

---

## Related

- **[Smart! Panel](Smart-Panel)** — In-game contextual settings
- **[Keybinds](Keybinds)** — Keyboard controls
- **[Auto-Connect](Auto-Connect)** — Auto-connect feature details

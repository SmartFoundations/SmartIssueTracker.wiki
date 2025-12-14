# Rotation Transform

<!-- TODO: Add hero image showing curved foundation arc -->
> 📸 **[Placeholder: Curved foundation road or circular arrangement]**

**Rotation Transform** creates arcs, curves, and circular arrangements by rotating each item in your grid by a set angle.

---

## What is Rotation?

Rotation adds an angular offset that accumulates across your X axis:
- **15° rotation** → Each item rotates 15° more than the previous
- **Negative rotation** → Curves in the opposite direction

---

## Controls

| Action | Default Key | Description |
|--------|-------------|-------------|
| Activate Rotation | `,` (Comma, hold) | Enable rotation mode |
| Increase Rotation | `Scroll Up` or `NumPad 8` (while holding `,`) | More rotation per item |
| Decrease Rotation | `Scroll Down` or `NumPad 5` (while holding `,`) | Less rotation per item |

---

## Rotation Behavior

- **Positive rotation** — Curves right (clockwise from above)
- **Negative rotation** — Curves left (counter-clockwise)
- **Multi-row grids** — Creates parallel curved lanes (like road lanes)

---

## HUD Display

When rotation is active, the HUD shows detailed information:

```
Rotation [Z]*: 15.0° (R=12.5m, 24/circle)
```

- **Rotation [Z]** — The rotation axis (currently Z only)
- **15.0°** — Degrees of rotation per item
- **R=12.5m** — Calculated radius of the curve
- **24/circle** — How many items to complete a full 360° circle

The asterisk (*) and yellow highlight indicate the mode is active.

---

## Step-by-Step Example

### Curved Foundation Road

1. Select a foundation hologram
2. Scale to **12×1** (NumPad 8 eleven times)
3. Hold **`,`** (comma) to enter rotation mode
4. Scroll to set **15° rotation**
5. Release `,` and place

You now have a curved arc of 12 foundations!

<!-- TODO: Add GIF showing curved road creation -->
> 🎬 **[Placeholder: GIF of building curved foundation road]**

### Parallel Curved Lanes

1. Select a foundation hologram
2. Scale to **12×3** (12 wide, 3 deep)
3. Hold **`,`** and set **15° rotation**
4. Place — three parallel curved lanes!

<!-- TODO: Add screenshot of parallel curves -->
> 📸 **[Placeholder: Multi-lane curved road]**

---

## Common Rotation Values

| Use Case | Suggested Rotation |
|----------|-------------------|
| Gentle curve | 5° - 10° |
| Standard curve | 15° - 20° |
| Tight curve | 30° - 45° |
| Full circle (24 items) | 15° |
| Full circle (12 items) | 30° |

---

## Tips

1. **Start with 15°** — Good default for most curves
2. **Use the HUD** — Check "buildings per circle" for planning
3. **Combine with Y scaling** — Create parallel lanes
4. **Test small first** — Curves can be tricky to visualize
5. **Use Smart! Panel** — Press **K** to type exact rotation values

---

## Related Features

- **[Scaling](Scaling)** — Create grids to rotate
- **[Stagger](Stagger)** — Diagonal patterns (linear, not curved)
- **[Steps](Steps)** — Add vertical rise to curves

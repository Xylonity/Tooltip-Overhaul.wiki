# Creating Custom Overlays

Even though there are default frames, you can create as many **custom frames** as you want for Tooltip Overhaul.
Below is a step-by-step explanation of how to design them.

---

## 1. File placement and modid usage

Tooltip Overhaul automatically searches the path `assets/<modid>/textures/overlay/...` for any available texture, and shows the found textures as previews through the in-game configuration screen. As such, using other paths to store frame overlays is not prohibited, since paths can be written manually, but it's highly recommended to use the specified one so that everything works correctly.

This means that _any_ modid can be used, regardless of whether it exists as a separate mod or not. For this very reason, it is recommended to maintain correct syntax. If you make a texturepack for Tooltip Overhaul, it is better to use the modid **tooltipoverhaul**, to avoid possible conflicts with other mods.

Dedicated mods can use their own modid without a problem.

If an overlay has a `.png.mcmeta` file (see section 6), it goes in the same folder, right next to the texture.

---

## 2. Dimensions

Overlays can be any size. Without a `.png.mcmeta` (.mcmeta file), Tooltip Overhaul cuts the texture like this:

- Each frame is a **square** as wide as the texture
- That square is split into a **3x3 grid** of equal pieces, each one a third of the width
- Frames are stacked vertically, so the number of frames is the image height divided by its width

The classic template size is **132**x**132n**, where:

- **132** x **132** is the size of a single frame, with pieces of **44** x **44**
- **n** is the total number of frames stacked vertically (just for animated overlays)

If the width can't be divided by 3, the middle column and row take the leftover pixels (a 164 pixel wide texture is cut into 54, 56 and 54). A texture that is wider than it is tall is treated as a single frame, and its height is split into thirds instead.

Tooltip Overhaul automatically detects the number of frames based on the image height, so you don't need to set anything manually if you're making an animated overlay.

For frames that aren't square, or pieces of different sizes (for example small corners with long top and bottom pieces), use a `.png.mcmeta` file (see section 6).

---

## 3. Template

To design a simple overlay:

- Create a square image, for example sized **132x132 pixels**.
- Each square (44x44 at 132x132) in the template corresponds to a specific position along the tooltip's edges. The central square does nothing.

Example template:

<img width="396" height="396" alt="templateexample" src="https://github.com/user-attachments/assets/2d05c97b-37fc-45e5-a43f-f043dac83ffd" />
<img width="132" height="132" alt="templateexample2" src="https://github.com/user-attachments/assets/2d05c97b-37fc-45e5-a43f-f043dac83ffd" />

To clarify:

1. The **top-left square** corresponds to the top-left edge of a tooltip
2. The black line corresponds to the tooltip border
3. Both the black line and the squares at the background are only intended to indicate the parts of the template, so they should be removed

Pieces are drawn at their real size and never stretched. Each corner piece is centered on its tooltip corner, and the top, bottom, left and right pieces are centered on their edge.

You do **not** need to design all quadrants, just the ones you want to customize.

---

## 4. Animated overlays

- Stack each frame **directly below** the previous one in a spritesheet
- All frames must be the same size
- For instance, a 10-frame animated overlay of the size 132x132 would need to have these exact dimensions: 132x1320
- The mod will automatically detect the amount of frames
- Each frame stays on screen for **120 ms**. The speed, the order of the frames and the duration of each one can be changed with a `.png.mcmeta` file (see section 6)

---

## 5. Example

<img width="396" height="396" alt="tryyrtyrt" src="https://github.com/user-attachments/assets/50aca110-56a8-492c-bfa4-9610e75caf93" />
<img width="396" height="396" alt="uuuuuuuuuu" src="https://github.com/user-attachments/assets/01c0ffe7-7de7-497f-b20a-1eb805862674" />

---

## 6. Custom sizes and timing (.png.mcmeta)

To change how an overlay is cut or animated, add a file with the same name as the texture plus `.mcmeta`, in the same folder. For example, `hello_frame.png` uses `hello_frame.png.mcmeta`:

```
assets/tooltipoverhaul/textures/overlay/hello_frame.png
assets/tooltipoverhaul/textures/overlay/hello_frame.png.mcmeta
```

The options go inside a `tooltipoverhaul` section. All of them are optional, and anything left out keeps its default. Here is an example with every option:

```json
{
  "tooltipoverhaul": {
    "columns": [32, 96, 32],
    "rows": [32, 0, 32],
    "offsetX": 2,
    "offsetY": -1,
    "frameTime": 100,
    "frames": ["0:600", 1, 2, {"index": 3, "time": 200}]
  }
}
```

| Config option | Description | Default value |
|---|---|---|
| `columns` | Widths in pixels of the left, middle and right columns. Their sum is the width of a frame | The texture width split into thirds |
| `rows` | Heights in pixels of the top, middle and bottom rows. Their sum is the height of a frame, which also sets how many frames the texture has | The texture width split into thirds, so frames are square |
| `offsetX` | Pixels the left and right pieces (corners included) are moved outwards. Negative values move them inwards | `0` |
| `offsetY` | Pixels the top and bottom pieces (corners included) are moved outwards. Negative values move them inwards | `0` |
| `frameTime` | Milliseconds each frame stays on screen | `120` |
| `frames` | Order in which the frames play, counting from 0. Each entry is a frame number, `"frame:milliseconds"` or `{"index": frame, "time": milliseconds}`. Entries without a time use `frameTime` | Every frame in order |

Things to keep in mind:

- A `0` in `columns` or `rows` removes those pieces. `"rows": [32, 0, 32]` has no left and right pieces, and a middle column of `0` has no top and bottom pieces.
- `frames` only shows the frames it lists. If the texture has frames 0 to 4, `[0, 1, 2, "3:200"]` never shows frame 4, so it has to be `[0, 1, 2, "3:200", 4]`. If you don't need to change the order or the duration of any frame, leave `frames` out and every frame plays in order. A frame can be listed more than once.
- The `.png.mcmeta` must come from the same mod or resource pack as the texture. A resource pack that replaces a texture without adding its own `.png.mcmeta` gets the default cut.
- If the file has a mistake (broken JSON, an unknown option or a wrong value), the texture uses the default cut and the error is logged.
- Press **F3+T** to reload resources and see your changes in game.

### Example: long top and bottom pieces

Frames of 160x64 with 32x32 corners, 96x32 top and bottom pieces, no left and right pieces, and 100 ms per frame (2 ticks). The texture is 160 pixels wide and 64 pixels tall per frame:

```json
{
  "tooltipoverhaul": {
    "columns": [32, 96, 32],
    "rows": [32, 0, 32],
    "frameTime": 100
  }
}
```

### Example: holding a frame

A classic 132x132 frame overlay with 4 frames that shows frame 0 for 2 seconds, then plays frames 1, 2, 3, 2 and 1 for 120 ms each, and starts again:

```json
{
  "tooltipoverhaul": {
    "frames": ["0:2000", 1, 2, 3, 2, 1]
  }
}
```

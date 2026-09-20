# Creating Custom Overlays

Even thought there are default frames, you can create as many **custom frames** as you want for Tooltip Overhaul.  
Below is a step-by-step explanation of how to design them.

---

## 1. File placement and modid usage

Tooltip Overhaul automatically searches the path `assets/_<modid>_/textures/overlay/...` for any available texture, and shows the found textures as previews through the ingame configuration screen. As such, using other paths to store frame overlays is not prohibited, since paths can be written manually, but it's highly recommended to use the specified one so that everything works correctly.

This means that _any_ modid can be used, regardless of whether it exists as a separate mod or not. For this very reason, it is recommended to maintain correct syntax. If you make a texturepack for Tooltip Overhaul, it is better to use the modid **tooltipoverhaul**, to avoid possible conflicts with other mods.

Dedicated mods can use their own modid without a problem.

---

## 2. Dimensions

The base template size is **132**x**132n**, where:

- **132** x **132** is the size of a single frame
- **n** is the total number of frames stacked vertically (just for animated overlays)

Tooltip Overhaul automatically detects the number of frames based on the image height, so you don’t need to set anything manually if you're making an animated overlay.

---

## 3. Template

To design a simple overlay:

- Create an image of **132x132 pixels**
- Each square (44x44) in the template corresponds to a specific position along the tooltip’s edges. The central square does nothing.

Example template:  
<img width="396" height="396" alt="templateexample" src="https://github.com/user-attachments/assets/2d05c97b-37fc-45e5-a43f-f043dac83ffd" />
<img width="132" height="132" alt="templateexample2" src="https://github.com/user-attachments/assets/2d05c97b-37fc-45e5-a43f-f043dac83ffd" />

To clarify:

1. The **top-left square** corresponds to the top-left edge of a tooltip
2. The black line corresponds to the tooltip border
3. Both the black line and the squares at the background are only intended to indicate the parts of the template, so they should be removed

You do **not** need to design all quadrants, just the ones you want to customize.

---

## 4. Animated overlays

- Stack each frame **directly below** the previous one in a spritesheet
- Keep each frame exactly **132 × 132 pixels**
- For instance, a 10-frame animated overlay would need to have this exact dimensions: 132x1320
- The mod will automatically detect the amount of frames

---

## 5. Example

<img width="396" height="396" alt="tryyrtyrt" src="https://github.com/user-attachments/assets/50aca110-56a8-492c-bfa4-9610e75caf93" />
<img width="396" height="396" alt="uuuuuuuuuu" src="https://github.com/user-attachments/assets/01c0ffe7-7de7-497f-b20a-1eb805862674" />

# Configuration Guide

There are two configuration layers: a **global configuration** that applies to every tooltip and a **per-item/per-tag/per-namespace configuration** for specific items.

---

## 1. Global Configuration

**Path**  
config/tooltipoverhaul/tooltipoverhaul.toml

**Usage**  
The global configuration changes all tooltips at once:

- Position of the second panel  
- Change the icon background
- Enable/disable 3D item preview
- Text alignment and position
- Rotation speed of 3D items
- Inner border type: `glint`, `gradient` _(default)_, `static`  
- Etc.

> **Note:** Keep in mind that the global configuration has lower priority than the specific configuration.
If an item has a custom frame (as defined below), the configuration of that custom frame will take precedence over the global one. If a certain specific option is not defined, the global configuration will be applied instead.

---

## 2. Per-item / Per-tag / Per-namespace Configuration

This allows you to target specific items, tags or modids (namespaces) and customize their tooltip's appearance, using a file called `custom_frames.json`.

**Path of custom_frames.json from Tooltip Overhaul**  
config/tooltipoverhaul/custom_frames.json

**Path of custom_frames.json inside a resource pack or a mod per se**  
assets/`<modid>`/tooltipoverhaul/custom_frames.json

Replace `<modid>` with the modid you want. Personally, I recommend keeping things organized, since you can use any _existing_ modid you want.
+ If you're a **modpack developer** or a **casual player**, you can modify the _custom_frames.json_ file inside the config/tooltipoverhaul folder, and add as much custom frames as you want, or you can either create a texture pack and add the _custom_frames.json_ file under the path _assets/`<modid>`/tooltipoverhaul_, where `<modid>` is the mod of your choice, with as many custom frames as you want.
+ If you're a **mod developer**, you can create that file under **your own modid** (for example, _resources/assets/biomancy/tooltipoverhaul/custom_frames.json_) and add custom frames to any of the items you want.
  
Any mod or texture pack can add compatibility without needing Tooltip Overhaul as a dependency.

> **Note:** Only in this mod **(Tooltip Overhaul)**, the `custom_frames.json` file has been moved from the internal assets folder to the **config** folder, so that anyone can modify specific frames without the need of creating a texture pack. If you're a mod developer, you must create the file inside your internal `assets` folder, as specified above.

---

## 3. In-game config screen

Starting with version 1.5.0, a config screen is included for easily and visually editing all mod configurations, both global and specific. For specific settings (only those in Tooltip Overhaul's custom_frames.json file, other mods that add their own JSON must edit it directly), a categorized layout and a live preview that updates with every change are also included, allowing for much faster design of custom tooltips.


https://github.com/user-attachments/assets/6604c34b-7bcb-4607-8972-d7812875f516

<img width="800" height="450" alt="ezgif-3fb8a533e28773b6" src="https://github.com/user-attachments/assets/d2485bf7-2e19-4950-8185-342afb15e90d" />
<img width="800" height="450" alt="ezgif-3fbbec8905bc9429" src="https://github.com/user-attachments/assets/62d63935-5f02-471e-b4a0-fe4613bd0ead" />


---

## 4. JSON Structure

> **Note:** JSON does not support comments. If you copy an example that contains `//` or `/* */`, remove them before using.

```json
{
  // These are simulated comments, JSONs are purely data-driven files, so if you copy paste this file, you should
  // delete the comments too.
  //
  // author: xylonity
  //
  // This (custom_frames.json) file is the main file where you can configure custom tooltips, either via a
  // resource pack or a mod per se.
  //
  // This is a highly configurable mod, allowing the player to specify frames (animated or not), different
  // frame types, effects, and more. Below you'll find all possible configurations, whether for specific
  // items or for tags covering multiple items. For global configurations, edit the file at
  // config/bettertooltips.toml, since this JSON is only for specific decorations and won't affect all items
  // unless manually specified. Every configuration entry has a default value, so you don't need to list them all
  //
  "frames": [
    {
      // Texture path for the tooltip overlay.
      // Default: none (falls back to global frame overlay).
      "texture": "tooltipoverhaul:textures/overlay/default_frame.png",

      // Specific items that use this custom tooltip.
      "items": [
        "minecraft:netherite_sword",
        "minecraft:gray_wool",
        "minecraft:golden_apple"
      ],

      // Item tags that use this custom tooltip.
      "tags": [
        "minecraft:axes"
      ],

      // Literal item rarity (or rarities) name this template applies to.
      "rarity": "common",

      // Namespace (modid) that this configuration applies to.
      // All items within the specified namespace will use this custom tooltip.
      // Use "*" or "all" to match every item.
      "namespace": "biomancy",

      // Text displayed under the item name (defaults to the item rarity).
      // Can be a literal string or a translatable key (e.g., "tooltipoverhaul.key.my_mod.my_item_rating").
      "itemRating": "Guacamole",

      // Text color for the itemRating.
      // Default: rarity color.
      "colorItemRating": "0xFFFFFF",

      // Alignment of the tooltip title (item name).
      // Options: "left", "middle", "right". Default: left.
      "titleAlignment": "left",

      // Alignment of the item rating (qualifier under the item name).
      // Options: "left", "middle", "right". Default: middle.
      "ratingAlignment": "middle",

      // Additional offset for the entire tooltip position (Horizontal/Vertical axes).
      "tooltipPositionX": 0,
      "tooltipPositionY": 0,

      // Horizontal and vertical padding for the main tooltip panel.
      "mainPanelPaddingX": 4,
      "mainPanelPaddingY": 2,

      // Background color of the tooltip (ARGB hex).
      "backgroundColor": "0xF0010110",

      // Rotation speed of the main item icon.
      "iconRotatingSpeed": 1.1,

      // Appearance animation of the main item icon.
      // Options: zoom, rotate, rotate_fast, rotate_zoom, zoom_snap, skew,
      // vibration, tilt_wave, flip, pendulum, bounce, go_down, pulse,
      // fan_in, hover_pop, barrel_roll.
      "iconAppearAnimation": "skew",

      // Additional offset for the secondary panel (Horizontal/Vertical axes).
      "secondPanelX": 0,
      "secondPanelY": 0,

      // Size of the secondary panel (Horizontal/Vertical axes).
      "secondPanelSizeX": 0,
      "secondPanelSizeY": 0,

      // Rotation speed of the 3D renderer in the secondary panel.
      "secondPanelRendererSpeed": 1.25,

      // Color of the divider line.
      // Options: "match_inner_frame_color", "match_item_name_color", or hex ARGB color (e.g., "0xA0EFEFEF").
      "dividerLineColor": "match_inner_frame_color",

      // Type of the divider line.
      // Options: gradient, static, linear.
      "dividerLineType": "gradient",

      // Top padding of the divider line (in pixels).
      "dividerLineTopPadding": 0,

      // Bottom padding of the divider line (in pixels).
      "dividerLineBottomPadding": 0,

      // Background style for the item icon.
      // Options: focus, void, slot, slot_border, glow.
      "iconBackgroundType": "slot_border",

      // Internal border type of the tooltip frame.
      // Options: glint, gradient, static, auto_glint, auto_gradient, auto_static.
      "borderType": "static",

      // Border gradient palette. Options: common, uncommon, rare, epic,
      // legendary, chaos, custom. Use "custom" to define your own colors.
      "gradientType": "custom",

      // Custom gradient colors (used if gradientType = "custom").
      // For "static", only the first color is used.
      "gradientColors": [
        "#555555",
        "#5bfe5b",
        "#1bab1b"
      ],

      // Special visual effect for the frame. 
      // Defaults to "none". Effects can be chained together.
      // Options: cinder, echo, galaxy, magic_orbs, speed_lines, nebula, spiral, white_dust, metal_shining, rim_light, ripples, sonar, stars.
      "specialEffect": "nebula, white_dust",

      // Vignette entries for gradient overlays around the tooltip background. Each vignette must be written in parentheses in this exact order:
      // "(type, position, color, radius, extraPositionX, extraPositionY)"
      // You can define multiple vignettes. 
      // type = vignette shape (options: circular, hole). position = anchor on the tooltip (middle, top_middle, bottom_middle, right, top_right, 
      // bottom_right, left, top_left, bottom_left). color = ARGB hex in #AARRGGBB. radius = relative size factor (e.g. radius 0.4). 
      // extraPositionX / extraPositionY = additional pixel offset from the chosen position.
      "vignettes": [
        "(circular, top_left, #FF567823, 0.4, 0, 0)",
        "(...)",
        ...
      ],

      // Whether to use the player's skin model in the secondary panel preview (for armor items).
      // Default: global config value.
      "usePlayerSkinInPreview": false,

      // Model to use in the preview panel.
      // Default: global config value.
      "previewPanelModel": "default",

      // Shape of the inner frame corners.
      // Options: default, rounded, bevel, inner, cut, thick, bracket, block, notch, weld, gem
      // Default: global config value.
      "innerFrameCornerType": "default",
      // Shape of the background corners.
      // Options: default, square, rounded, notch
      // Default: global config value.
      "backgroundCornerType": "default",

      // In/out animation played when the tooltip appears/disappears.
      // Options: fade, pop, rise, unfold, zoom, slide, swing, emerge, squash, card and shake
      // Default: none
      "tooltipAppearAnimation": "none",
      // Duration of the appear/disappear animation in seconds, e.g. 0.15.
      "tooltipAnimationDuration": 0.15,

      // Toggleable features:
      "showSecondPanel": true,        // Show or hide the secondary panel.
      "showRating": true,             // Show or hide the rating text.
      "showShadow": true,             // Show or hide the tooltip shadow.
      "disableIcon": false,           // Hide the main item icon.
      "disableScrolling": true,       // Disable tooltip scrolling.
      "disableDividerLine": true,     // Hide the divider line.
      "disableTooltip": false         // Disable this custom tooltip entirely.
    },
    {
      "texture": "...",
      "items": [
        "..."
      ],
      ...
    },
    {
      ...
    }
  ]
}
```

### Configuration entries (quick reference)

* texture
* items
* rarity
* rarities
* tags
* namespace
* itemRating
* colorItemRating
* titleAlignment
* ratingAlignment
* tooltipPositionX
* tooltipPositionY
* mainPanelPaddingX
* mainPanelPaddingY
* backgroundColor
* iconRotatingSpeed
* iconAppearAnimation
* secondPanelX
* secondPanelY
* secondPanelSizeX
* secondPanelSizeY
* secondPanelRendererSpeed
* dividerLineColor
* dividerLineType
* dividerLineTopPadding
* dividerLineBottomPadding
* iconBackgroundType
* borderType
* gradientType
* gradientColors
* particles
* specialEffect
* innerFrameCornerType
* backgroundCornerType
* vignettes
* usePlayerSkinInPreview
* previewPanelModel
* showSecondPanel
* showRating
* showShadow
* tooltipAppearAnimation
* tooltipAnimationDuration
* disableIcon
* disableScrolling
* disableDividerLine
* disableTooltip
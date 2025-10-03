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

This allows you to target specific items, tags or modids (namespaces) and customize their tooltip’s appearance, using a file called `custom_frames.json`.

**Path of custom_frames.json from Tooltip Overhaul**  
config/tooltipoverhaul/custom_frames.json

**Path of custom_frames.json inside a resource pack or a mod per se**  
assets/`<modid>`/tooltipoverhaul/custom_frames.json

Replace `<modid>` with the modid you want. Personally, I recommend keeping things organized, since you can use any _existing_ modid you want.
+ If you’re a **modpack developer** or a **casual player**, you can modify the _custom_frames.json_ file inside the config/tooltipoverhaul folder, and add as much custom frames as you want, or you can either create a texture pack and add the _custom_frames.json_ file under the path _assets/`<modid>`/tooltipoverhaul_, where `<modid>` is the mod of your choice, with as many custom frames as you want.
+ If you’re a **mod developer**, you can create that file under **your own modid** (for example, _resources/assets/biomancy/tooltipoverhaul/custom_frames.json_) and add custom frames to any of the items you want.
  
Any mod or resource pack can add compatibility without needing Tooltip Overhaul as a dependency.

> **Note:** Only in this mod **(Tooltip Overhaul)**, the `custom_frames.json` file has been moved from the internal assets folder to the **config** folder, so that anyone can modify specific frames without the need of creating a texture pack. If you're a mod developer, you must create the file inside your internal `assets` folder, as specified above.

---

## 3. JSON Structure

> **Note:** JSON does not support comments. If you copy an example that contains `//` or `/* */`, remove them before using.

```json
{
  // These are simulated comments, JSONs are purely data-driven files, so if you copy paste this file, you should
  // delete the comments too.
  //
  // author: xylonity
  //
  // This (custom_frames.json) file is the main file where you can configure custom tooltips, either via a
  // resource pack or a mod per se. The default path must be exactly:
  //
  // resources/assets/<modid>/tooltipoverhaul/custom_frames.json
  //
  // This is a highly configurable mod, allowing the player to specify frames (animated or not), different
  // frame types, effects, and more. Below you’ll find all possible configurations, whether for specific
  // items or for tags covering multiple items. For global configurations, edit the file at
  // config/bettertooltips.toml, since this JSON is only for specific decorations and won’t affect all items
  // unless manually specified. Every configuration entry has a default value, so you don’t need to list them all
  //
  "frames": [
    {
      // Specifies the texture path for the tooltip overlay used by the custom tooltip. Default is none.
      "texture": "tooltipoverhaul:textures/overlay/default_frame.png",

      // Specific items that use this custom tooltip (items/blocks/etc.)
      "items": [
        "minecraft:netherite_sword",
        "minecraft:gray_wool",
        "minecraft:golden_apple"
      ],

      // Item tags that use this custom tooltip
      "tags": [
        "minecraft:axes"
      ],

      // Below the item name, there is a qualifier that by default shows its rarity.
      // You can change this word/phrase here to anything you like. You can either
      // write a literal, or if the name starts with:
      //
      //"tooltipoverhaul.key" (for example "tooltipoverhaul.key.testingmod.testing_gun_rating),
      //
      // you can provide translations in any mod’s language files (en_us, es_es, etc.)
      // Defaults to the item rarity name
      "itemRating": "Guacamole",

      // Color for the text in "itemRating". 
      // Defaults to the base rarity color
      "colorItemRating": 0xFFFFFF,

      // Internal border type for the custom tooltip: glint, gradient, static (monochromatic), auto_glint, auto_gradient 
      // and auto_static. The "auto" ones use an algorithm to predict the aproximated color WHEN using a custom overlay,
      // ergo a texture must be specified for these options to work.
      // Defaults to gradient.
      "borderType": "static",

      // Color palette for the inner border. Options include: common, uncommon,
      // rare, epic, legendary, chaos, and custom. To use a custom color sequence,
      // set this to "custom". To use the auto borderTypes, set this to "custom".
      // Defaults to common.
      "gradientType": "",

      // When "gradientType" is "custom", specify three colors (in order) to
      // create a gradient. This only applies to "glint" and "gradient" borderTypes.
      // As for "static" (a single color), only the first color is used. Defaults to
      // pure white. You can also include alpha, since these are ARGB strings.
      "gradientColors": [
        "#555555",
        "#5bfe5b",
        "#1bab1b"
      ],

      // Special effect for the frame. Options are: metal_shining, ripples,
      // stars, sonar, cinder, rim_light. Default is none.
      "specialEffect": "stars",

      // Whether to enable or disable custom tooltips for the specified items/tags
      "disableTooltip": false,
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
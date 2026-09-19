# Configuration Guide

There are two configuration layers: a **global configuration** that applies to every tooltip and a **per-item/per-tag/per-namespace/per-rarity configuration** for specific items. Regardless of what you want to configure, Tooltip Overhaul's ingame configuration will be used.

---

## 1. Global Configuration

**File path**  
config/tooltipoverhaul/tooltipoverhaul.toml

**Usage**  
The global configuration changes all tooltips at once:

- Position of the preview panel
- Change the divider line design
- Enable/disable 3D item preview
- Text alignment and position
- Tooltip layout
- etc.

> **Note:** Keep in mind that the global configuration has lower priority than the specific configuration.
If an item has a custom frame (as defined below), the configuration of that custom frame will take precedence over the global one. If a certain specific option is defined as "Inherit", the global configuration will be applied instead.

---

## 2. Per-item / Per-tag / Per-namespace / Per-rarity Configuration

This allows you to target specific items, tags, rarities or modids (namespaces) and customize their tooltip's appearance, using a file called `custom_frames.json`.

For context, Tooltip Overhaul saves all custom_frames.json files from all mods (including itself) when loading the game and reloading resources. Since files cannot be easily manipulated from the resources folder, Tooltip Overhaul creates a copy of its internal custom_frames.json and saves it to the path ``config/tooltipoverhaul/custom_frames.json``, easily accessible to the player.

Through the ingame configuration screen (which is the global configuration), you can access the custom frames configuration screen. If only Tooltip Overhaul's custom frames are detected, you go directly to its configuration. If more files are detected, you go to a special screen to choose which file to modify.

If you are a mod developer or someone who is going to create custom frames to later republish them, you are probably wondering how you can customize your own custom frames from within the game. Simply create an empty file at ``assets/<modid>/tooltipoverhaul/custom_frames.json`` (if you are creating a resource pack, you can simply write anything as the modid, but it is recommended to put something that doesnt exist to avoid conflicts), access the custom frames configuration from the game, and your file will be detected. When it is detected and you go to modify it, Tooltip Overhaul will create a copy (as it did with its own custom frames json file) so that you can manipulate the file. When you finish making the configurations you had planned, you can copy the resulting custom_frames.json from your mod (at the path config/tooltipoverhaul/overrides/<modid>/custom_frames.json) and replace it in your internal resources path (assets/<modid>/...).


---

## 3. In-game config screen

Starting with version 1.5.0, a config screen is included for easily and visually editing all mod configurations, both global and specific. For specific settings (only those in Tooltip Overhaul's custom_frames.json file, other mods that add their own JSON must edit it directly), a categorized layout and a live preview that updates with every change are also included, allowing for much faster design of custom tooltips.


https://github.com/user-attachments/assets/6604c34b-7bcb-4607-8972-d7812875f516

<img width="800" height="450" alt="ezgif-3fb8a533e28773b6" src="https://github.com/user-attachments/assets/d2485bf7-2e19-4950-8185-342afb15e90d" />
<img width="800" height="450" alt="ezgif-3fbbec8905bc9429" src="https://github.com/user-attachments/assets/62d63935-5f02-471e-b4a0-fe4613bd0ead" />
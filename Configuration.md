# Configuration Guide

Tooltip Overhaul has two configuration layers:

1. **Global configuration**, which applies to every tooltip unless overridden.
2. **Specific configuration**, which targets individual items, tags, namespaces (mod IDs), or rarities, among extra conditions.

Both layers are managed through Tooltip Overhaul's in-game configuration screen.

---

## 1. Global Configuration

**File path:** `config/tooltipoverhaul/tooltipoverhaul.toml`

The global configuration sets the default behavior for all tooltips, including:

- Preview panel position
- Divider line style
- 3D item preview on/off
- Text alignment and position
- Tooltip layout
- Other general options

> The global configuration has the lowest priority. If an item has a custom frame, that frame's settings override the global settings. If a specific option is set to `Inherit`, the global value is used instead.

---

## 2. Specific Configuration

Specific configuration lets you customize the tooltip appearance of particular items, tags, rarities, or namespaces (mod IDs). It uses files named `custom_frames.json`.

When the game starts or resources are reloaded, Tooltip Overhaul scans all mods and resource packs (including itself) for `custom_frames.json` files. Because files inside mods and resource packs cannot be edited at runtime in a feasible way, Tooltip Overhaul creates editable copies in the `config` folder:

- Tooltip Overhaul's own file is copied to `config/tooltipoverhaul/custom_frames.json`.
- Other detected files can be copied to `config/tooltipoverhaul/overrides/<modid>/custom_frames.json` when you choose to edit them.

To access these files ingame:

1. Open Tooltip Overhaul's configuration screen (that's the global configuration).
2. Top right of the screen, open the custom frames configuration.
3. If only Tooltip Overhaul's custom frames are detected, you are taken directly to its editor.
4. If multiple files are detected, you first choose which file to edit.

### For Mod Developers and Resource Pack Authors

If you are creating custom frames for a mod or resource pack:

1. Create the following empty file at:
   `assets/<modid>/tooltipoverhaul/custom_frames.json`
   For a resource pack, use any namespace that is unlikely to conflict with an existing mod.
2. Launch the game and open the custom frames configuration. Your file will be detected.
3. When you choose to edit it, Tooltip Overhaul creates an editable copy at:
   `config/tooltipoverhaul/overrides/<modid>/custom_frames.json`
4. Make your changes ingame.
5. When finished, copy the resulting `custom_frames.json` back into your mod or resource pack at:
   `assets/<modid>/tooltipoverhaul/custom_frames.json`

---

## 3. In-Game Config Screen

Starting with version **2.0.0**, Tooltip Overhaul is fully customizable through the ingame editors. This means you no longer need to know any technical names from the ``.toml`` or ``.json`` files. Everything is done through a graphical interface, and because there are so many configuration entries, attempting to configure the mod by manually editing files would be impractical and error-prone.

The ingame editors provide:
1. A categorized layout for all configurations, whether they are global or specific
2. A live preview that updates with every change you make to the tooltip's appearance
3. Automatic handling of overrides for other mods and resource packs
4. Automatic drafts and backups

<img alt="imagen" src="https://github.com/user-attachments/assets/ea3fd7e3-4016-4e95-a2f6-cbeb8f360ff2" />

---

## 4. Creating Custom Frames for my Mod or Resourcepack

### Create an empty file called ``custom_frames.json`` at ``assets/<modid>/tooltipoverhaul/custom_frames.json``
<img alt="imagen" src="https://github.com/user-attachments/assets/93c4e710-5ba0-4fad-b1ac-18efc7c2ecfe" />

### Access the custom frames tab inside Tooltip Overhaul's config
<img alt="imagen" src="https://github.com/user-attachments/assets/7357feb8-c6b4-4e4c-9255-35a9839009fa" />

### Select your detected file and press ``edit frames``
<img alt="imagen" src="https://github.com/user-attachments/assets/f56ca271-d5eb-4551-ba4f-eecd94444fc2" />

### Do your thing
<img alt="imagen" src="https://github.com/user-attachments/assets/fa6729d6-f106-4cb1-8c24-5e2ea71bf66a" />

### Save your edits
<img alt="imagen" src="https://github.com/user-attachments/assets/f865a345-c2c9-4f8d-9805-ff6d64988581" />

### Go to ``config/tooltipoverhaul/overrides/<modid>/custom_frames.json`` and copy the resulting file
<img alt="imagen" src="https://github.com/user-attachments/assets/b937fe24-30d3-406a-80c9-7c73311ae2d4" />

### Update your internal ``custom_frames.json`` file and enjoy
<img alt="imagen" src="https://github.com/user-attachments/assets/7d56ab90-2b75-4d0d-98a0-9cc114d4de23" />


As you can see, it is a very simple process. You simply have to create an empty file so that Tooltip Overhaul detects it, configure everything you want ingame, and once you are done, copy and paste it into the original file. 

This is done because modifying files at runtime is not safe for quite a few reasons, and if the mod is updated, the player's configurations are lost, so making copies is necessary. It's a system quite similar to how conventional configuration systems work (like toml). The difference is that these are created by code, and the json comes already defines inside the mod.


---

## 5. Creating Custom Templates

Templates are a simple way to allow multiple items to share several common configurations but with specific changes. For example, let's say I want to keep my Excalibur's effect and give it to the vanilla diamond sword, but with a different frame. I can create a template with the Excalibur's data, assign it to the diamond sword, and simply change the frame.

### Creating a template based off an existing item
<img alt="imagen" src="https://github.com/user-attachments/assets/93753c43-0444-47c3-bd42-4168bf909476" />

### Applying the template to a diamond sword
<img alt="imagen" src="https://github.com/user-attachments/assets/a3c4f636-890b-4bce-accc-db5059bf6476" />

### Done!
<img alt="imagen" src="https://github.com/user-attachments/assets/c6839e4e-ce3a-4195-b7c5-2e494cd150a4" />

### New templates can be created too
<img alt="imagen" src="https://github.com/user-attachments/assets/71aa65d6-a916-412e-98e2-fc94c820f840" />

You can also create new templates without necessarily being based on already configured data, and you can even create templates of templates for maximum customization.

---

## 6. Complete creative freedom
<img alt="imagen" src="https://github.com/user-attachments/assets/31a71687-1908-40a2-ba80-4121a040b9fe" />
<img alt="imagen" src="https://github.com/user-attachments/assets/4495328c-23b9-4f17-a9b7-69acb046c3af" />
<img alt="imagen" src="https://github.com/user-attachments/assets/89267b77-8341-4ba9-b86e-bcb5d8f2a58d" />
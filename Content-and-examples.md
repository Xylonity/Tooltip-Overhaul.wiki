# Content

Regarding the mod’s content, so far it includes the following:

<details>
<summary>Click here to show the frame overlays</summary>

- amber_frame.png
<img width="132" height="132" alt="amber_frame" src="https://github.com/user-attachments/assets/4ddec126-8840-4d0f-b676-e8ccbfa74a11" />

- amethyst_frame.png
- angelical_frame.png  
- battle_frame.png  
- cataclysm_frame.png
- demonic_frame.png  
- diamond_frame.png  
- emerald_frame.png  
- fire_frame.png  
- flower_frame.png
- frost_frame.png  
- futuristic_frame.png  
- gear_frame.png
- guns_and_wires.png
- king_frame.png  
- silver_frame.png  
- steampunk_frame.png  
- zombie_brain_frame.png

</details>

---
## 1. JSON examples (custom_frames.json) for specific cases

JSON to apply the metal shining effect to all axes

```json
{
  "frames": [
    {
      "tags": [
        "minecraft:axes"
      ],
      "specialEffect": "metal_shining"
    }
  ]
}
```

JSON to apply the fire frame to an iron sword and give it a single-color inner border that matches the frame

```json
{
  "frames": [
    {
      "texture": "tooltipoverhaul:textures/overlay/fire_frame.png",
      "items": [
        "minecraft:iron_sword"
      ],
      "gradientType": "custom",
      "borderType": "auto_static"
    }
  ]
}
```

JSON to apply the fire frame to an iron sword and give it a single, custom inner border color

```json
{
  "frames": [
    {
      "texture": "tooltipoverhaul:textures/overlay/fire_frame.png",
      "items": [
        "minecraft:iron_sword"
      ],
      "gradientType": "custom",
      "borderType": "static",
      "gradientColors": [
        "#6D0C0C",
        "#6D0C0C",
        "#6D0C0C"
      ]
    }
  ]
}
```

JSON to apply two different bordes and effects to different items

```json
{
  "frames": [
    {
      "texture": "tooltipoverhaul:textures/overlay/fire_frame.png",
      "items": [
        "minecraft:iron_sword"
      ],
      "gradientType": "custom",
      "borderType": "auto_static",
      "specialEffect": "stars"    
    },
    {
      "texture": "tooltipoverhaul:textures/overlay/steampunk_frame.png",
      "items": [
        "minecraft:diamond_sword"
      ],
      "gradientType": "custom",
      "borderType": "auto_static",
      "specialEffect": "ripples"
    }
  ]
}
```

---
## 2. Video examples of the effects and frames

![2025-08-18 18-31-27](https://github.com/user-attachments/assets/9488e1cb-14de-47c0-abeb-c539113d934f)
![2025-08-18 18-19-54](https://github.com/user-attachments/assets/7d4a3c4b-51be-496b-8c00-9b6b30369cc5)
![2025-08-18 18-19-23 (1)](https://github.com/user-attachments/assets/6b4616f6-ec35-4925-aaf7-67e6b787d403)

# Content
Regarding the mod’s content, so far it includes the following frames (overlays):

- amber_frame.png
- amethyst_frame.png
- angelical_frame.png
- battle_frame.png
- demonic_frame.png
- diamond_frame.png
- emerald_frame.png
- fire_frame.png
- frost_frame.png
- futuristic_frame.png
- king_frame.png
- silver_frame.png
- steampunk_frame.png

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
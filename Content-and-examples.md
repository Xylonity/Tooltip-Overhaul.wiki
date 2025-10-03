# Content

Regarding the mod’s content, so far it includes the following:

<details>
<summary>Click here to show the frame overlays</summary>

- amber_frame.png
<img width="396" height="396" alt="amber_frame" src="https://github.com/user-attachments/assets/6fb64a18-5132-4ffe-b005-ffc61cafa93b" />


- amethyst_frame.png
<img src="https://github.com/user-attachments/assets/64ec376f-2a21-4c3d-a255-c6b95f35f1e3" alt="amethyst_frame" width="396" height="396" style="image-rendering: pixelated;" />

- angelical_frame.png  
<img width="132" height="132" alt="angelical_frame" src="https://github.com/user-attachments/assets/582a6765-9a83-465c-98b3-e878e92b7a72" />

- battle_frame.png  
<img width="132" height="132" alt="battle_frame" src="https://github.com/user-attachments/assets/1663e819-d6f3-4d49-a089-690f49ed275d" />

- cataclysm_frame.png
<img width="132" height="132" alt="cataclysm_frame" src="https://github.com/user-attachments/assets/a1efe997-7dba-4805-9c5e-1c7f2b655ba0" />

- demonic_frame.png  
<img width="132" height="1848" alt="demonic_frame" src="https://github.com/user-attachments/assets/f4d34fce-bc5d-4c4e-a875-fc362600cbe8" />

- diamond_frame.png  
<img width="132" height="132" alt="diamond_frame" src="https://github.com/user-attachments/assets/b15a66bd-c580-429b-8189-5311d8493411" />

- emerald_frame.png  
<img width="132" height="132" alt="emerald_frame" src="https://github.com/user-attachments/assets/24435360-37f5-4fd3-aa8a-86f16615406a" />

- fire_frame.png  
<img width="132" height="1320" alt="fire_frame" src="https://github.com/user-attachments/assets/0fbe7418-29ae-4576-b19f-9fb3b3d0b092" />

- flower_frame.png
<img width="132" height="132" alt="flower_frame" src="https://github.com/user-attachments/assets/fc73fd00-8fd9-476a-9cb5-bbd456c6cf4f" />

- frost_frame.png  
<img width="132" height="132" alt="frost_frame" src="https://github.com/user-attachments/assets/0a1ab6f3-c2b0-4c70-915d-333469cba12c" />

- futuristic_frame.png  
<img width="132" height="132" alt="futuristic_frame" src="https://github.com/user-attachments/assets/bf276edd-e7f2-416c-89bc-7f64a7c9ef8e" />

- gear_frame.png
<img width="132" height="132" alt="gear_frame" src="https://github.com/user-attachments/assets/6078bb82-f796-4c0e-8a37-ce4c9216edbc" />

- guns_and_wires.png
<img width="132" height="132" alt="guns_and_wires" src="https://github.com/user-attachments/assets/1dbd0782-a693-4f58-a08f-b17751cd734c" />

- king_frame.png  
<img width="132" height="132" alt="king_frame" src="https://github.com/user-attachments/assets/0792fc66-afe0-4065-80da-64500afadce7" />

- silver_frame.png  
<img width="132" height="132" alt="silver_frame" src="https://github.com/user-attachments/assets/1c809642-4dc8-46d0-94ae-5f423642eb97" />

- steampunk_frame.png  
<img width="132" height="1320" alt="steampunk_frame" src="https://github.com/user-attachments/assets/9c0f0692-e631-4af0-a94d-c04b929c4597" />

- zombie_brain_frame.png
<img width="132" height="132" alt="zombie_brain_frame" src="https://github.com/user-attachments/assets/0e51a6f3-9349-44fd-86e4-68e5872f7fc8" />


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

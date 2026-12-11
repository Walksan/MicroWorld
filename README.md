# MicroWorld 2.0 – True Block Scaling

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-62B47A?style=flat-square)](https://www.minecraft.net/)
[![Forge](https://img.shields.io/badge/Forge-47.4.28-1E2A38?style=flat-square)](https://files.minecraftforge.net/)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square)](https://adoptium.net/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**MicroWorld 2.0 – True Block Scaling** is a Minecraft 1.20.1 Forge mod that lets you shrink real Minecraft blocks to **1/2**, **1/4**, and **1/8** scale and combine them inside a single block space — preserving their authentic vanilla models, textures, biome tints, lighting, scaled collision boxes, and interactive behaviors.

---

## Features

- **True Block Scaling (`1/2`, `1/4`, `1/8`):** Place multiple scaled blocks of different scales side-by-side inside the same `1×1×1` host block with accurate per-instance targeting, wireframe highlighting, and breaking.
- **Chunk-Baked Performance:** Renders scaled `BlockState`s through a thread-safe Forge `IDynamicBakedModel` (`ScaledSpaceBakedModel`) with internal face culling and LRU quad caching — no per-voxel BlockEntity spam.
- **Paired Doors (Lower + Upper):** Placing a scaled door atomically places both halves (including across vertical host block boundaries) and rejects placement if the upper space is blocked. Clicking either half toggles both together with updated collision boxes and authentic sounds; breaking either half cleanly removes both and drops one door. Iron doors respond only to redstone.
- **Redstone Controls:** Scaled **Levers**, **Stone/Wooden Buttons** (with automatic 20/30-tick server-side reset), and **Pressure Plates** power nearby scaled Doors, Iron Doors, Trapdoors, Fence Gates, and Redstone Lamps.
- **Interactive Blocks:** Scaled **Chests** (3D `BlockEntityRenderer` + persistent 27-slot inventory that drops items on break), **Ender Chests**, **Crafting Tables**, **Trapdoors**, and **Fence Gates**.
- **Slabs & Stairs:** Automatic `top`/`bottom` placement based on aim height, plus merging matching single scaled slabs into `double` slabs.
- **World Persistence & Multiplayer Sync:** Full NBT world save/load (including scaled chest inventories) and Forge `SimpleChannel` synchronization.

---

## Controls

| Action | Input |
| :--- | :--- |
| Cycle active scale (`1/2` → `1/4` → `1/8`) | **Block Scaler** — Right-Click Air |
| Shrink normal block into inventory | **Block Scaler** — Right-Click Normal Block |
| Shrink normal block in place | **Block Scaler** — `Shift` + Right-Click Normal Block |
| Rotate scaled block 90° (paired on doors) | **Block Scaler** — Right-Click Scaled Block |
| Rescale placed block | **Block Scaler** — `Shift` + Right-Click Scaled Block |
| Place scaled block (free sub-grid offset) | **Scaled Block** — Right-Click (`Shift` for free placement) |
| Interact (doors, chests, levers, buttons, crafting) | **Empty Hand** — Right-Click Scaled Block |
| Break only the targeted scaled block | Left-Click Scaled Block |

---

## Installation

1. Install **Minecraft 1.20.1** with **Forge 47.x** (tested on `47.4.28`).
2. Download `microworld-2.0.0.jar` from Modrinth or Releases.
3. Place the JAR file into your Minecraft `mods/` folder and launch the game.

---

## Building from Source

Requires **Java 17**.

```bash
git clone https://github.com/homercake/MicroWorld.git
cd MicroWorld
./gradlew build
```

The compiled mod JAR is generated at `build/libs/microworld-2.0.0.jar`.

### Running Automated Tests

```bash
./gradlew test
```

Includes 26 JUnit 5 tests covering scaled container placement/occlusion/NBT, `BakedQuad` scaling & LRU caching, `VoxelShape` collision & per-instance raycast, paired door & slab/redstone state transitions, network packet round-trips, and 8-thread concurrency stress tests.

---

## Türkçe Özet

**MicroWorld 2.0 – True Block Scaling**, Minecraft 1.20.1 Forge için gerçek Minecraft bloklarını orijinal doku, model, ışıklandırma, çarpışma kutusu ve etkileşim davranışlarıyla birlikte **1/2**, **1/4** ve **1/8** ölçeklerinde kullanmanızı sağlar.

- Eşli alt/üst **Kapılar** (Demir Kapı dâhil), **Kol**, **Buton** (otomatik sıfırlamalı), **Basınç Plakası** ve **Kızıltaş Lambası**.
- 3B modelli ve kalıcı 27 yuvalı **Sandıklar**, **Ender Sandığı**, **Çalışma Masası**, **Tuzak Kapısı**, **Çit Kapısı**, **Yarım Bloklar (Slab)** ve **Merdivenler**.

---

## Author & License

Created by **homercake**.  
Licensed under the [MIT License](LICENSE).

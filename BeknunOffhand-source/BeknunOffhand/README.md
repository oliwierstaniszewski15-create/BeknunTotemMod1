# BeknunOffhand

Client-side Fabric mod for Minecraft 1.21.11.

## Feature
- Open the normal player inventory (`E`).
- Press `C` to swap the first Totem of Undying found in the player's 36 inventory slots with the offhand item.
- If the offhand contains a shield, the shield is moved into the totem's previous inventory slot.
- If no totem is found, the mod displays a short message.
- The key is configurable under Options → Controls → Key Binds → BeknunOffhand.

## Build
Requires JDK 21 and Gradle. Run:

```bash
./gradlew build
```

The mod jar will be in `build/libs/`.

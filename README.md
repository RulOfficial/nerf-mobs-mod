# Nerf Mobs Mod

A Fabric mod for Minecraft 1.21.4 that blocks natural passive mob spawns and prevents village iron golems from generating.

## Requirements

- Minecraft 1.21.4
- Fabric Loader
- Fabric API
- Java 21 or later

## Credits

The `SpawnHelperMixin` and village `iron_golem.nbt` structure come from **Self Sustainable** by ivangeevo.

The [original mixin](https://github.com/BTWR-Team/self-sustainable/blob/1.21.1/release/src/main/java/org/btwr/self_sustainable/mixin/world/SpawnHelperMixin.java) and [NBT resource](https://github.com/BTWR-Team/self-sustainable/blob/1.21.1/release/src/main/resources/data/minecraft/structure/village/common/iron_golem.nbt) are available in the [Self Sustainable repository](https://github.com/BTWR-Team/self-sustainable), which is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The NBT matches the upstream file byte for byte and contains an entity with id `minecraft:null`, which appears intended to prevent the village structure from spawning an iron golem.

This project adapts the mixin package to `rul.nerfmobsmod.mixin.world`.

## Building

On Linux or macOS:

```sh
bash ./gradlew.sh build
```

On Windows:

```bat
gradlew.bat build
```

The built mod is output to `build/libs/`.

## License

See `LICENSE CC BY-NC-SA 4.0`.

The mixin credited above retains the attribution requirements of its source.

# BLOCKOUT

![Java](https://img.shields.io/badge/Java-25-orange)
![Gradle](https://img.shields.io/badge/Gradle-9.6.1-02303a)
![Minecraft](https://img.shields.io/badge/Minecraft-26.2-62b47a)
![License](https://img.shields.io/badge/license-see%20notices-lightgrey)
![Status](https://img.shields.io/badge/status-early%20development-red)

A Minecraft server core built for speed. World state is split into independent regions that tick in parallel, chunks are loaded and ticked by a dedicated threaded system instead of the main loop, and the hot paths were rewritten to drop allocation and indirection. The result is a core that scales with cores instead of clock speed.

## Features

- **Regionized ticking** — the world is partitioned into regions, each with its own tick loop and scheduler, so separate worlds and distant areas stop queueing on one main thread.
- **Fast chunk system** — chunk loading, generation, ticking and delivery run through a balanced, executor-backed chunk system with explicit priorities, so players get chunks without stalling the tick.
- **Reduced overhead** — specialized collections, cheaper tick paths for entities, block entities and block updates, faster random/tick bookkeeping, and native SIMD helpers for palette and bulk data work.
- **Tunable configuration** — global and per-world YAML config (`config/blockout-server.yml`, `config/blockout-worlds.yml`, per-dimension `blockout-patch.yml`) for region sizing, ticking, mob caps, view distance and related limits.
- **Live diagnostics** — subcommands for profiling and tuning a running server: tick, region data, region bar, mob caps, world distance, max players and config reload.

## Requirements

- **JDK 25 or newer.** Gradle starts on a JDK 17+, but the build configures a Java 25 toolchain and compiles with `--release 25`. The toolchain resolver downloads a matching JDK if none is installed.
- Network access on first build: Gradle pulls the distribution, the Minecraft dev bundle and dependencies from their Maven repositories.
- ~4 GB heap for Gradle, already set through `org.gradle.jvmargs` in `gradle.properties`.

## Quick start

```bash
git clone https://github.com/HytokoCpp/BLOCKOUT.git
cd BLOCKOUT

# first time only: materialize the patched Minecraft sources
./gradlew applyAllPatches

# compile and test
./gradlew build
```

Build a single distributable server jar:

```bash
./gradlew createPaperclipJar
# -> blockout-server/build/libs/
```

Run it: copy the jar `createPaperclipJar` produced into an empty directory (renamed here to `blockout.jar` for clarity) and start it.

```bash
mkdir -p server && cd server
cp ../blockout-server/build/libs/<jar> blockout.jar
java -Xms4G -Xmx4G -jar blockout.jar --nogui
```

The server writes `eula.txt`, `server.properties` and `config/` on first start; accept the EULA and restart. Size `-Xms`/`-Xmx` for the machine. For development, use the Gradle/IDE run configuration that the server project sets up.

Tests can be run on their own with `./gradlew test`.

## Project structure

| Path | Contents |
| --- | --- |
| `blockout-server/` | Server implementation: hand-written sources, tests, tracked patch sets, bundled resources and notices |
| `blockout-server/minecraft-patches/` | Patches against the server sources |
| `blockout-server/paper-patches/` | Patches against the API and the server build scripts |
| `hytoko-api/` | Public API module: events, region and world interfaces, SIMD helpers |
| `build-data/` | Access-transformer data and import lists used by the patch pipeline |
| `scripts/` | Helper scripts for working with single-file patches |
| `gradle/`, `gradlew`, `gradlew.bat` | Gradle wrapper |
| `rbp.sh`, `pre_update.sh`, `prepare_for_patch_roulette.sh` | Patch maintenance tooling |
| `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` | Build, module and version configuration |
| `blockout_title.png` | Project banner used in documentation |

The decompiled Minecraft sources are not committed. They are generated locally by applying the tracked patches, so edit patches and hand-written sources rather than generated files in `paper-api/` or `paper-server/`.

## Status

Early development. Internal APIs and configuration keys change without deprecation, builds between commits can break, and no version is a stable release yet. Test on scratch worlds and keep backups of anything you open with it.

## License

No single top-level license applies to this tree: it combines components with different terms, and the license and notice files that came with those components are kept verbatim in `blockout-server/src/main/resources/META-INF/licenses/`. Read them before building, distributing or running binaries produced from this repository.

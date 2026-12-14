# OdinFabric — Nebula compatibility fork

This is a fork of [odtheking/Odin](https://github.com/odtheking/Odin) (BSD 3-Clause) that updates
Odin's bundled Compose runtime so it can run alongside clients that ship a newer Compose UI, such as
NoRisk/NebulaClient 2.6.0.

## Why this fork exists

Odin ships its own copy of the Compose runtime as nested jars inside the mod:

- `androidx.compose.runtime:runtime-desktop`
- `androidx.compose.runtime:runtime-annotation`

At Odin 0.4.2 that runtime was **1.10.0**. Newer NoRisk/NebulaClient builds compile their Compose UI
against **Compose 1.13**, which uses APIs that do not exist in 1.10.0 (for example
`CompositionLocalKt.staticCompositionLocalWithComputedDefaultOf`). Because all Fabric mods share one
classpath, Odin's older runtime shadowed Nebula's and the client crashed at startup with:

```
java.lang.NoClassDefFoundError: Could not initialize class androidx.compose.ui.platform.CompositionLocalsKt
Caused by: java.lang.NoSuchMethodError: 'androidx.compose.runtime.ProvidableCompositionLocal
androidx.compose.runtime.CompositionLocalKt.staticCompositionLocalWithComputedDefaultOf(kotlin.jvm.functions.Function1)'
```

## What changed

- `gradle.properties`: `compose_runtime_version` bumped from `1.10.0` to `1.13.1`.
  The build's existing `bundled(...)` setup then ships `runtime-desktop` 1.13.1,
  `runtime-annotation-jvm` 1.13.1 and `collection-jvm` 1.6.0 (the runtime's own dependencies).
- `fabric.mod.json`: source/contact links point to this fork.

No Odin game logic, mixins, configs or features were changed. The mod id (`odin`) and mod version
(`0.4.2`) are intentionally unchanged so existing configs and keybinds keep working.

## Installation

Requires Minecraft **26.3** on Fabric with **Fabric API** and **Fabric Language Kotlin** — the same
dependencies as the original Odin.

Do **not** install this alongside the official `Odin-0.4.2.jar`. Both provide mod `odin` and whichever
jar loads first wins, which would defeat the fix.

For the NoRisk launcher, put the jar in the profile's `custom_mods` folder and disable the
launcher-managed Odin entry.

## Building

```bash
./gradlew build
```

The mod jar is written to `build/libs/Odin-*.jar`. You need a JDK 25 toolchain.

## Credits and license

Original project: [odtheking/Odin](https://github.com/odtheking/Odin), Copyright (c) 2025 odtheking,
BSD 3-Clause. See [LICENSE](LICENSE). This fork is distributed under the same license.

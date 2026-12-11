# RTX Remix Minecraft — Fabric 1.20.1 port

Experimental port of NVIDIA RTX Remix Minecraft integration from Minecraft 1.21.1 / Fabric to Minecraft 1.20.1 / Fabric.

> Status: port has not started yet. This repository currently contains only this README; no upstream source or build files have been imported.

## Goal

Preserve the upstream integration's functionality as far as the 1.20.1 client and its rendering stack allow:

- RTX Remix runtime/JNI bridge and native library loading
- Geometry capture and scene submission
- PBR material/texture support and resource-pack integration
- Lighting, path tracing handoff, and renderer lifecycle
- In-game configuration/menu and diagnostics
- DLSS / frame-generation integration where runtime, driver, and API compatibility permit

## Porting plan

1. Import and pin the upstream `v0.1.1` source snapshot into this repository; keep the NVIDIA upstream repository read-only.
2. Establish a clean 1.20.1 Fabric build baseline (Minecraft, mappings, Fabric Loader/API, Java and Gradle versions).
3. Inventory mixins, Minecraft/Yarn API references, renderer hooks, dependencies, JNI contracts, and bundled native/runtime assets.
4. Port compile-time incompatibilities in small, reviewable commits while preserving behavior and documenting unavoidable API differences.
5. Build on Windows, then test startup, native loading, capture, materials, rendering, menus, and failure/recovery paths in-game.
6. Track features that cannot be preserved on 1.20.1 separately; do not claim full functionality until verified.

## Upstream

- NVIDIA source: https://github.com/NVIDIAGameWorks/rtx-remix-minecraft
- Intended source snapshot: `v0.1.1`
- Target: Minecraft `1.20.1`, Fabric

## Development environment

Windows 11, NVIDIA RTX GPU, Java/Gradle toolchain, VS Code. Build and runtime verification must be performed locally on a compatible machine.

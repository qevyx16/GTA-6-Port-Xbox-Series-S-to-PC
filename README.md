# GTA VI – Xbox Series S to PC Recompilation & Compatibility Project

![Status](https://img.shields.io/badge/Status-Early_Research-orange)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-blue)
![API](https://img.shields.io/badge/Graphics-DirectX_12-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

An experimental, community-driven research project by **Qevyx** aimed at translating and running the Xbox Series S build of *Grand Theft Auto VI* natively on Windows PC.

---

## Overview
Following the console launch of *Grand Theft Auto VI*, this repository documents and implements the technical groundwork required to bridge the gap between the Xbox Series S (GDK) architecture and standard desktop x86-64 environments. Rather than relying on traditional low-level hardware emulation, this project focuses on static binary recompilation, DirectX 12 translation layers, and custom hooks for Xbox-specific system libraries.

## Core Objectives
* **Xbox GDK API Hooking:** Re-implementing and redirecting proprietary Xbox Game Development Kit (GDK) calls to native Win32 equivalents.
* **Graphics & Shader Translation:** Adapting Xbox Series S DirectX 12 extensions, unified memory layouts, and FSR upscaling pipelines for standard PC GPUs.
* **Asset & File System Mounting:** Parsing and streaming RAGE engine archives, textures, and audio containers directly from user-supplied console dumps.
* **Input & Controller Mapping:** Translating Xbox input APIs to XInput, DualSense, and keyboard/mouse bindings.

## Planned Repository Structure
```text
GTA-6-Port-Xbox-Series-S-to-PC/
├── docs/               # Reverse-engineering notes, GDK API tables & memory maps
├── include/            # Custom Win32/GDK shim headers
├── src/
│   ├── core/           # Binary loader, threading & virtual memory management
│   ├── graphics/       # DirectX 12 wrapper & shader translation layer
│   ├── audio/          # XMA2 / console audio decoding hooks
│   └── input/          # Controller & keyboard/mouse mapping
├── tools/              # Archive inspection & hash lookup utilities
├── game_data/          # Local directory for user-supplied game files (ignored by Git)
└── CMakeLists.txt      # Root CMake build configuration

# Jet Engine VR Training Project

An interactive Virtual Reality (VR) and 3D simulation training application built with **Unreal Engine 4.27**. Designed for enterprise training, industrial inspection, and interactive product visualization of jet engine assemblies.

---

## 📌 Project Overview

This project provides an immersive VR experience allowing users to inspect, disassemble, interact with, and learn about jet engine components. It features interactive UI controls, dynamic component highlighting, cross-section visualization, and custom VR interaction mechanisms.

- **Engine Version:** Unreal Engine 4.27
- **Target Platforms:** Windows (VR / Desktop), Android (Oculus Quest Standalone ready)
- **Primary Input:** VR Motion Controllers & Keyboard/Mouse fallback

---

## ✨ Key Features

- **Interactive 3D Jet Engine Assembly:** Detailed 3D model components including:
  - Front Fan & Main Fan Axle
  - High-Pressure Compressor (HPC) & Low-Pressure Compressor (LPC)
  - Fuel Manifold & External Brackets
  - Engine Mounts & Filter Assemblies
- **VR Interaction System:**
  - Controller Ray Beams & Teleportation Visualizers
  - Object Grabbing (`GrabComponent`) for modular engine parts
  - Dynamic Haptic Feedback (`GrabHapticEffect`)
- **Inspection & Material Controls:**
  - Dynamic Object Highlighting & Occluded Pixel rendering
  - Cross-section viewing material functions (`Mat_CrossSection`, `MF_OccludedPixels`)
  - X-Ray view modes & flicker animations for item identification
- **Interactive UI & Audio:**
  - Custom VR 3D Menu System (`BP_VeroUI`, `WMenu`)
  - Spatial audio cues & click feedback
  - HDRI Skybox lighting options (Hangar & Airport environments)

---

## 📁 Repository Structure

```text
Jet_Engine_Training/
├── Config/                  # Engine, Game, Input, and Hardware configuration INI files
│   ├── DefaultEngine.ini
│   ├── DefaultGame.ini
│   └── DefaultInput.ini
├── Content/
│   ├── Vero/                # Core project assets
│   │   ├── Blueprints/      # UI & interactive blueprints
│   │   ├── Levels/          # Main level: Jet_Engine_Training.umap
│   │   ├── Materials/       # Highlighting, X-Ray, HDRI materials
│   │   ├── Models/          # Jet Engine 3D parts & geometries
│   │   └── Textures/        # Environment & surface textures
│   └── VRTemplate/          # VR pawn, motion controllers, audio, and visual effects
├── Jet_Engine_Training.uproject  # Unreal Engine project file
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

1. **Unreal Engine 4.27** installed via Epic Games Launcher.
2. Supported VR Headset (Meta Quest 2/3/Pro via Link/AirLink, HTC Vive, OpenXR compatible device) or Windows PC for Desktop mode.
3. Git with LFS enabled (if asset tracking is configured).

### Opening the Project

1. Clone or download the repository:
   ```bash
   git clone https://github.com/VERO-Rep/Jet_Engine_Training.git
   ```
2. Double-click `Jet_Engine_Training.uproject` or open it through Unreal Engine 4.27.
3. Open the main training level located at:
   `Content/Vero/Levels/Jet_Engine_Training.umap`
4. Select **VR Preview** or **Play in Selected Viewport** to test the project.

---

## 🔐 Security & Privacy Audit

- **API Keys & Credentials:** Verified clean. No public or private API keys, cloud credentials, tokens, or passwords exist within tracked repository files.
- **Ignored Files:** Temporary build folders (`Saved/`, `Intermediate/`, `Binaries/`, `DerivedDataCache/`, `.vs/`) are properly ignored by `.gitignore`.

---

## 📄 License & Credits

- **Developer:** VERO
- **Copyright:** All rights reserved for VERO.

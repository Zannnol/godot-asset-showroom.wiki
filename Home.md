# Godot Asset Viewer

**Godot Asset Viewer** is a lightweight, interactive 3D showroom developed with **Godot 4**. It is designed for technical inspection, real-time PBR visualization, and quality control of 3D assets.

**Godot Asset Viewer** 
<img width="100%" align="center" alt="Godot-asset-viewer-demo" src="https://github.com/user-attachments/assets/89f32491-be8c-48c2-ae54-13b8fda4b5d3" />

---

## Key Features

* **Drag & Drop Import :** Instantly drag and drop your 3D files (`.glb`, `.gltf`) into the app.
* **Auto-Centering & Alignment :** Automatic re-cutting and alignment at the bottom center of the display base.
* **Real-time Technical Metrics :** Real-time inspection of the number of triangles, vertices, surfaces, and actual dimensions (Bounding Box, AABB).
* **Lighting Studio :** 
  * Full control over directional lighting (brightness, color temperature in Kelvin).
  * HDRI Environment Management.
  * View-anchored PBR reference spheres (Chrome & Matte).
* **Orbit Camera :** Smooth controls with orbit, pan, and zoom management, as well as automatic focus adjustment.

---

## Supported Formats

| Format | Runtime Import | Notes |
| :--- | :---: | :--- |
| **`.glb` / `.gltf`** | Native | Recommended format |
| **`.obj`** | Planned | Included in the roadmap (`#12`) |

---

## Quick Navigation

* **[User Guide](User%E2%80%90Guide)** : Learn how to use the app, camera shortcuts, and inspection tools.
* **[Technical Documentation](Technical%E2%80%90Documentation)** : Learn about the project's architecture, the main scripts (`AssetImporter`, `OrbitCamera`), and the compilation process.
* **[FAQ & Troubleshooting](FAQ%E2%80%90Troubleshooting)** : Solutions to common import and performance issues.

---

## Contributing & Feedback

Do you want to report a bug or suggest a feature? 
Feel free to open a ticket in the **[Issues](https://github.com/Zannnol/godot-asset-showroom/issues)** or visit our **[Project Board](https://github.com/users/Zannnol/projects/3)** to see the features currently in development!
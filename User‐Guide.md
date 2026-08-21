# User Guide

This guide provides comprehensive instructions on operating the Godot Asset Showroom utility, importing 3D models, controlling the camera, and adjusting environment lighting settings.

---

## Quickstart

1. Navigate to the **Releases** section on the GitHub repository.
2. Download the latest standalone archive for your operating system (`Windows`, `Linux`, or `macOS`).
3. Extract the archive contents to a folder of your choice.
4. Run the executable file (`Showroom.exe` on Windows or the equivalent binary on Linux/macOS).
5. The showroom environment will initialize immediately with default lighting and reference objects.

---

## Assets Import

The showroom supports direct runtime importing of 3D models without requiring pre-compilation or engine editor access.

### Supported File Formats
* **`.glb` / `.gltf`**: Recommended format. Fully supports PBR material assignments, texture maps, node hierarchies, and mesh data.
* **`.obj`**: Supported via custom runtime parsing. Generates geometry dynamically with automatic surface normal generation and double-sided material rendering.

### Import Workflow
1. Drag and drop any supported 3D file directly into the application window.
2. The active asset will automatically replace any existing model in the stage.
3. The importer performs automatic bounding box (AABB) calculation:
   * Centers the model on the horizontal plane ($X=0, Z=0$).
   * Aligns the base of the model to the top of the pedestal ($Y=0$).
   * Adjusts camera focus offset to match object scale.

---

## Camera Controls

The camera operates on a 3D target-focused orbit system centered around the loaded asset's bounding box center.

| Action | Control Input | Description |
| :--- | :--- | :--- |
| **Orbit Camera** | Right Click + Drag | Rotates the camera around the active focal point. |
| **Pan Camera** | Middle Mouse Button (MMB) + Drag | Translates the camera focus point vertically and horizontally. |
| **Zoom In / Out** | Mouse Wheel Scroll | Adjusts the distance relative to the asset focus point. |
| **Reset View** | Spacebar / F Key *(Planned)* | Resets camera distance, angle, and focal position to default values. |

---

## Studio & Lighting

The Studio Controls panel on the left interface allows real-time manipulation of the rendering environment and reference elements.

### Visibility Settings
* **Show Pedestal**: Toggles the visibility of the floor exhibition base.
* **Show Reference Spheres**: Toggles the display of viewport-anchored PBR spheres (Chrome and Matte) used for reflection and roughness evaluation.

### Environment & HDRI
* **HDRI Energy**: Adjusts the ambient skybox illumination intensity.

### Directional Light
* **Light Energy**: Controls the intensity of the primary sun/key light source.
* **Color Temp (Kelvin)**: Adjusts light color temperature on the Kelvin scale ($1000\text{ K}$ to $40000\text{ K}$), ranging from warm tungsten to cold skylight.

---

## Inspect Mods

The Asset Info panel on the top-right overlay provides real-time technical metrics of the active mesh. Verifying these values is critical for maintaining performance budgets and ensuring seamless engine integration:

* **Name**: File name of the imported asset. Useful for confirming correct naming conventions and version tracking across asset pipelines.
* **Triangles**: Total index polygon count. Vital for budget tracking across target hardware. High triangle counts directly impact vertex processing overhead on the GPU.
* **Vertices**: Total vertex count processed in the mesh surface. Evaluating vertex density helps detect unmerged vertices, unnecessary hard edges, or split UV borders, all of which increase memory consumption and vertex shader load.
* **Surfaces**: Quantity of individual surface materials contained within the node structure. Each additional surface material generates an extra **Draw Call** on the GPU. Minimizing surface splits (e.g., via texture atlasing) is key to reducing CPU-to-GPU communication overhead.
* **Size**: Precise bounding box dimensions measured in meters ($X \times Y \times Z$). Ensures scale consistency across different modeling packages (Blender, Maya, 3ds Max) to prevent scaling bugs upon engine import.
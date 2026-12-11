# Godot fracture spike

One street, one breakable wall, one hit. Built with Godot 4.8 + GAMS (Mesh Shatterer, MIT).

- `main.gd` builds the scene in code: ground, a 6x3x0.4 m wall as `ShatterableMesh3D` with the concrete-wall preset,
  `break_radius = 1.2` so a hit breaks locally, camera, sun.
- One hit fires automatically 2 s after start; taps and clicks fire again through a camera ray.
- Web export: Compatibility renderer, single-threaded (`variant/thread_support=false`), no COOP/COEP needed.

Rebuild:

    godot --headless --path . --import
    godot --headless --path . --export-release "Web" build/index.html

Deploy: `render.yaml` above publishes `./build` as a Render static site from this repo.

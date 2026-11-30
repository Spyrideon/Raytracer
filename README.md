# Raytracer

A small C++ raytracer I wrote for a university course. Mostly so I'd pass, partly because shooting light rays at boxes is fun once it finally works.

![Cornell Box render](docs/render.png)

*A Cornell box with a mirror sphere, a red sphere and a small yellow one. It's not Pixar, but it's mine.*

## What it does

- **Spheres and triangles.** Walls are just two triangles pretending to be a quad.
- **Diffuse (Lambertian) shading** with inverse-square light falloff
- **Soft shadows.** 64 shadow rays per light toward a small spherical light, so the shadows get blurry edges instead of looking cut out with scissors.
- **Reflections**, computed recursively and capped at a few bounces so the mirror sphere doesn't stare into itself forever
- **Gamma correction**, because linear colors look like a basement
- **Output as `.ppm`**, the simplest image format there is

## Starting point

The math and geometry code (`rt_math.*`, `geometry.*`) came from earlier coursework, and I had to use it. Most of it isn't mine. Everything built on top of it (camera, scene, materials, shading, the Cornell box) is.

## Project structure

Sources live in `src/`, headers in `include/`.

| File | What's in it |
|------|--------------|
| `raytracer.cc` | Entry point. Sets up the camera, renders and saves the image |
| `Scene.h` | Finding the closest hit, shading, shadows, reflections |
| `CornellBox.h` | The scene itself |
| `Camera.*` | Turns pixel coordinates into rays |
| `Object.h`, `SphereObject.h`, `TriangleObject.h` | Wrappers that let objects carry a material |
| `Material.h` | Ambient, diffuse and reflective colors plus a few presets |
| `Screen.*` | Pixel buffer and PPM writer |
| `rt_math.*`, `geometry.*` | The inherited math and geometry library |

## Build & run

You need CMake 3.16+ and a C++20 compiler.

```bash
mkdir -p output
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build && ./raytracer
```

The image is saved to `output/render.ppm`. Run it from inside `build/` (the path is relative), and use a Release build, or you'll be waiting a while.
Yes, it prints every single pixel coordinate to the console. Call it a progress bar.

## Things it doesn't do (yet?)

Refraction, textures, anti-aliasing, acceleration structures, or being fast.

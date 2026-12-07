# Hi, I'm Maximilian Lipski 👋

**Graphics & Engine Programmer**  
C++23 · Vulkan · Direct3D 12 · HLSL

I'm a master's student focused on real-time rendering, GPU programming,
and engine architecture. I build rendering systems from low-level GPU
abstractions to scene rendering and editor tools.

[Portfolio](https://maxlipski.dev) ·
[LinkedIn](https://linkedin.com/in/maximilian-lipski)

## Projects

### [Iryven — 3D Game Engine](https://github.com/LipskiDev/Iryven)

A game engine built on my custom Velos RHI, with a deferred renderer
running on Vulkan and Direct3D 12.

- Meshlet-based rendering with mesh and task shaders
- Hi-Z occlusion culling and compute-queue depth-pyramid generation
- Frame graph with GPU timeline synchronization
- Bindless textures and shared samplers
- ImGui editor with scene editing, asset import, and play mode
- HLSL shaders compiled for both graphics backends
### [Iskra — GPU Research Environment](https://github.com/LipskiDev/Iskra)

A GPU research environment for implementing scientific papers and
experimenting with algorithms in rendering and simulation.

Built with C++20, NVRHI, and Direct3D 12.

**Implemented experiments:**

- Dynamic Diffuse Global Illumination (DDGI), based on
  [Majercik et al. (2019)](https://jcgt.org/published/0008/02/01/)
- Real-time path tracing

### [Velos — Render Hardware Interface](https://github.com/LipskiDev/velos)

An explicit graphics abstraction that provides the GPU foundation for
my rendering projects.

- Vulkan backend and core Direct3D 12 backend
- Graphics, compute, and transfer queue submissions
- Explicit resource barriers and deferred resource deletion
- Graphics, compute, and mesh pipelines
- Shader compilation and reflection
- Descriptor arrays and partially bound resources

Direct3D 12 support is under development; full RHI feature parity is ongoing.

### [Rodan — Real-Time Renderer](https://github.com/LipskiDev/Rodan)

A rendering project exploring physically based materials and real-time
graphics techniques using C++23, Vulkan, and Velos.

- Physically based rendering with image-based lighting
- HDR environments, directional shadows, and tonemapping
- glTF 2.0 loading with transmission and volume material extensions
- Opaque, alpha-blended, and transmission render queues
- ImGui tooling and material debug views

## Technical Focus

Real-time rendering · Engine architecture · GPU resource management ·
Synchronization · Shader systems

**Languages & graphics:** C++23 · Vulkan · Direct3D 12 · HLSL · GLSL  
**Tools & platforms:** Git · ImGui · Tracy · Premake · Windows · Linux

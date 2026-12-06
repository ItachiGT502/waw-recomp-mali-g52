# Mali-G52 renderer decision: Vulkan fallback before OpenGL ES

Status: design investigation; no OpenGL backend or Mali-G52 support is implemented.

## Device and project facts

The OPPO CPH2579 uses a Mali-G52 MC2. The current Android renderer is Vulkan-only: the runtime creates a Vulkan presentation context and the GPU code lives under runtime/gpu/vulkan. The Android guide says the renderer requires Vulkan 1.1 plus descriptor indexing, because one descriptor set contains the texture cache and shaders index it non-uniformly.

The guide explicitly lists Mali-G52 as refused: the driver exposes 256 sampled images per shader stage and does not expose descriptor indexing. The current global texture binding uses 65,536 image slots (plus sampler descriptors).

The guide also records that before 29 October the renderer bound a draw's textures per draw. That older path was exercised in earlier Mali investigations. This is the most direct existing design to study because it addresses the missing bindless texture-array requirement without replacing the graphics API.

## Is OpenGL ES a shortcut?

No. This repository does not currently contain an OpenGL ES game renderer; its Android game process creates a Vulkan presentation context. Switching to OpenGL ES would require a new backend, not a driver setting:
- translate the guest shaders to GLSL ES (or another supported shader form);
- implement texture and sampler binding, render targets, depth/stencil, blending, barriers/synchronisation, and presentation;
- preserve Xbox 360 texture formats, tiling, sampling and shader semantics;
- test every shader and render path on the Mali-G52.

OpenGL ES 3.2 does not provide Vulkan descriptor indexing. A GLES backend would still need a bounded per-draw/per-material texture binding design and shader changes. Therefore it does not remove the central engineering work and is not the fastest route to first pixels.

## Recommended order

1. Keep the Vulkan capability gate. Do not fake descriptor-indexing support.
2. Recover and inspect the pre-29-October per-draw Vulkan binding implementation from repository history or the documented Mali investigation branches.
3. Prototype that binding model behind a capability-selected path, preserving bindless for devices that support it.
4. Add a device self-test that verifies actual texture sampling and reports limits before allowing a game start.
5. Only if the old Vulkan path cannot be recovered or made correct, estimate a separate OpenGL ES backend.

## 30 FPS target

Thirty FPS is a target, not a prediction. First establish correct rendering and stability. Then profile CPU and GPU time on the OPPO CPH2579 and tune internal resolution, texture upload, shader compilation and frame pacing. Do not claim a 30 FPS result without an on-device measurement.

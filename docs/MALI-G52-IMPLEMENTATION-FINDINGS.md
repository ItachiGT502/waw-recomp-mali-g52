# Mali-G52 compatibility: implementation findings

Date: 2026-12-06
Status: source investigation; no renderer changes or APK have been made.

## Target

OPPO CPH2579, MediaTek MT6769V/CZ, Mali-G52 MC2, Android 15. The goal is correct rendering first, then measure whether a stable 30 FPS is achievable.

## What the current source actually requires

The current Vulkan renderer checks the following before creating the device:
- Vulkan 1.1;
- descriptor indexing: sampled-image update-after-bind, partially-bound and update-unused-while-pending;
- dynamically and non-uniformly indexed sampled-image arrays;
- shader draw parameters;
- limits sufficient for the configured texture and sampler descriptor sets.

The global texture array is 65,536 images. The current Android compatibility guide explicitly lists Mali-G52 as refused because its driver reports no descriptor indexing and 256 sampled images per stage.

A bypass of the refusal check is not a compatibility fix: the shader and descriptor layout would still depend on unsupported functionality.

## Historical renderer recovered from Git history

The commit immediately before the bindless conversion is:
- pre-conversion parent: a7fc89e0a66eaccbb2f6479f214a0755afd3dc7c
- conversion commit: 64fb131f0b6f6b7d1d609c648d1f46c31e7fcbba
- conversion date: 2026-10-29

The pre-conversion `runtime/gpu/vulkan/bindings.h` used:
- set 1 with one combined image sampler per texture fetch slot;
- 32 texture slots;
- shaders declared only the slots they sampled;
- descriptor sets were obtained from `vk::textures::DescriptorSet(...)`, keyed by the draw's texture IDs and sampler states.

The conversion commit changed the renderer to bind the whole texture cache in one global descriptor set, remove per-draw texture-set binding, and require descriptor indexing. The commit touched 22 files across bindings, pipeline/device checks, recorder, renderer draw path, shader translator/SPIR-V and texture cache. Therefore restoring the old design is a coordinated renderer change, not a one-line rollback.

The current docs also say the earlier per-draw path was the one exercised in the historical Mali investigations. This supports investigating it as the first compatibility path, but does not prove that the historical code will run on this OPPO's driver without further fixes.

## Why OpenGL ES is not the first milestone

The current Android game renderer is Vulkan-based. There is no drop-in GLES switch in the inspected renderer files. A GLES backend would require a separate implementation of the renderer, shader translation, texture formats/sampling, render targets, synchronization and presentation. GLES would not automatically solve the texture-indexing problem; it would still need a per-draw or per-material binding strategy.

## Safe implementation plan

1. Keep the current device refusal intact.
2. Use the pre-conversion commit as a reference, not as a blind full rollback.
3. Design a capability-selected Vulkan path: bind only the draw's used textures through the historical 32-slot combined-image-sampler set on devices that cannot use bindless.
4. Port and review the necessary changes in coordinated pieces: bindings/layout, shader translator, texture-cache descriptor-set cache, draw recorder, pipeline layout/device feature checks, and self-tests.
5. Add tests that prove texture slots, samplers, cube/volume textures, descriptor lifetime and updates work; do not start the game until those pass.
6. Build Android arm64 and run on the actual OPPO. Collect game.log, device feature/limit report, frame-time and thermal data.
7. Tune for 30 FPS only after correct rendering is established.

## Performance considerations

Per-draw descriptor sets may cost CPU time compared with the current one-set-per-command-buffer bindless path. The old commit's motivation includes reducing recorder overhead by eliminating per-draw texture-set binds. Thus the fallback must be benchmarked; 30 FPS is a target, not a guaranteed outcome.

The OPPO's Mali-G52 is a small GPU. Begin device testing at a low internal render scale (for example 50%) with MSAA and shadows off, then raise quality only if measured frame times allow it.

## Current state

- Only documentation files have been added to the experiment branch so far.
- No Vulkan renderer source has been modified.
- No Android build has been run by this investigation.
- No 30 FPS result has been measured.

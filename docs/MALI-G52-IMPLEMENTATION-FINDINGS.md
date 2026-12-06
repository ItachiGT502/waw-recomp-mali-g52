# Mali-G52 compatibility: implementation findings

Date: 2026-12-06
Status: device diagnosis complete; per-draw Vulkan port in progress.

## Target and device evidence

Target: OPPO CPH2579 / OP5759L1, MediaTek MT6769V/CZ, Mali-G52 MC2, Android 15, arm64.

The user's device log confirms:
- Vulkan 1.3.278 and OpenGL ES 3.2 are exposed by the system driver.
- sampled-image update-after-bind = 0;
- partially-bound descriptors = 0;
- update-unused-while-pending = 0;
- sampled-image array dynamic indexing = 1;
- non-uniform sampled-image indexing = 0;
- shader draw parameters = 1;
- max sampled images per stage = 256;
- no update-after-bind descriptor pool capacity.

The launcher can load the recompiled game library, locate the World at War ISO, enter guest execution and initialize AAudio. The Vulkan renderer refuses the system driver before creating a graphics device. After Continue Anyway, the touch overlay appears but the game reports that nothing can be shown; the log says no GPU device came up to render on. This is a renderer initialization failure, not an ISO/install failure.

The inaccessible /sys/module/mali_kbase/parameters/large_page_conf file is not the reported cause.

## Current branch implementation

Branch: experiment/mali-g52-per-draw-fallback.

The branch contains:
- Vulkan capability/descriptor-limit diagnostics in pipeline.cpp.
- A shader translator parameter, perDrawTextures, and a static per-slot sampled-image declaration path in shader_translator.cpp.
- The per-draw shader path avoids the bindless image-array handle decode when enabled.
- A successful Android ARM64 debug APK build (workflow 47683018686, commit 1b91b268231dc390f398ac3ffadcea6c59bd8316). The user installed and ran it; the device log above is the actual runtime result.

Important gap: no caller currently selects perDrawTextures=true, the pipeline still rejects the Mali before device creation, the pipeline set 1 layout is still the global bindless sampled-image/sampler arrays, and texture_cache.cpp still writes the global bindless set. Therefore the translator work is only one part of the fallback, not a working renderer yet.

## Historical implementation recovered

The parent of the bindless conversion is a7fc89e0a66eaccbb2f6479f214a0755afd3dc7c; the conversion commit is 64fb131f0b6f6b7d1d609c648d1f46c31e7fcbba.

The historical per-draw path provides a concrete reference:
- bindings.h defines 32 texture fetch slots and one combined-image-sampler descriptor per slot in set 1.
- pipeline.cpp creates 32 VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER bindings, with no descriptor-indexing flags.
- texture_cache.h exposes DescriptorSet(ids, kinds).
- texture_cache.cpp caches descriptor sets by all 32 texture IDs plus declared image kinds, fills unused/mismatched slots with a 1x1 fallback of the correct kind, and writes combined image/sampler descriptors.
- renderer_draw.cpp obtains the descriptor set for each draw and binds set 1 before drawing.
- the old texture cache recycles/retire sets and uses descriptor pools; this lifetime handling must be adapted to the current cache's segmented uploads and frame-in-flight model.

The historical code is a reference, not a safe blind rollback: current cache code has newer texture staging, readback, gamma, volume/cube, memory-watch, resolve, and lifetime behavior that must be preserved.

## Remaining coordinated port

1. Add an explicit pipeline mode/capability result: bindless when all required features and limits are present; per-draw otherwise.
2. Create the non-bindless set 1 layout: 32 combined image samplers, no update-after-bind layout or pool flags.
3. Add a descriptor-set cache to the current texture cache, keyed by the 32 image/sampler IDs and declared kinds. Use valid fallbacks for all slots, including cube and volume views. Preserve sampler state, sRGB/gamma views, adopted resolve views, and image lifetimes.
4. Expose the selected renderer mode and pass perDrawTextures=true into shader::Translate for both stages. Confirm generated SPIR-V has no descriptor-indexing extension, NonUniform decoration, or bindless-array access chain in per-draw mode.
5. Bind set 1 per draw and prevent draw gathering/multi-draw merging across draws whose texture descriptor sets differ. Keep set 0/set 2 arena behavior and dynamic offsets intact.
6. Ensure descriptor pools/sets are not reset or updated while command buffers using them are pending. Retire/recycle only after the relevant frame slot/fence is complete.
7. Make feature enabling conditional. Never set unsupported descriptor-indexing features to VK_TRUE and never bypass the refusal before the fallback is complete.
8. Add a headless/device self-test for 32 descriptors, all fallback kinds, 2D/cube/3D sampling, sampler states, gamma views, and set lifetime. Then build Android arm64 and test on the actual OPPO.

## Performance and acceptance

The fallback increases descriptor-set binding and may increase CPU/recorder work versus bindless. Keep multi-draw batching disabled or split whenever texture sets differ; benchmark any later optimization.

Acceptance order:
1. Device initializes Vulkan without descriptor indexing.
2. A test scene renders with correct textures and no validation errors.
3. The game reaches a visible menu and a campaign scene.
4. Measure frame time, memory, thermal behavior and only then tune toward 30 FPS.

Stable 30 FPS is a target, not a measured or guaranteed result. Start with low internal resolution, MSAA off and shadows off.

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

## Current-code integration map (verified on 2026-12-06)

The current implementation was inspected at the following exact seams:

### Pipeline
- `CreateDevice` queries `VkPhysicalDeviceDescriptorIndexingFeatures` and descriptor-indexing properties.
- It currently refuses the device before creating a VkDevice if update-after-bind, partially-bound, update-unused-while-pending, dynamic indexing, shader draw parameters, non-uniform indexing, or the large bindless descriptor limits are missing.
- The current feature-enable block sets the bindless descriptor-indexing features to VK_TRUE unconditionally after the refusal test. A legacy mode must instead enable only features actually supported and must not chain unsupported feature bits into VkDeviceCreateInfo.
- `CreateSetLayouts` currently makes set 1 as two arrays (sampled images and samplers) and attaches UPDATE_AFTER_BIND, UPDATE_UNUSED_WHILE_PENDING and PARTIALLY_BOUND flags. The legacy layout must be 32 bindings, one COMBINED_IMAGE_SAMPLER each, with no binding flags and no UPDATE_AFTER_BIND_POOL layout flag.
- Set 0 and set 2 remain the existing constants/arena layouts and must not be renumbered.

### Texture cache
- Current `State` owns a single `bindlessPool` and `bindless` set. `MakeBindlessSet` allocates the single global set.
- Current `Image` separates the image's current `view` from `written`, stores the sampler handle and sampler slot, tracks whether a view is borrowed, and records volume/layer information and reciprocal texel dimensions.
- `FallbackOf(kind)` already supplies 2D, cube and 3D fallback images. These must be used when a slot is empty, released, or declared with a different image kind.
- Current `Handle(id, kind, perTexel)` returns the bindless image/sampler indices packed for the draw record; it does not expose a descriptor set.
- `Adopt(key, view, fetch, width, height, depth)` may change a borrowed resolve view only after the renderer calls `ForgetViews`. Any per-draw descriptor cache must be invalidated at this boundary, otherwise a cached set can keep a stale view.
- The current cache has multiple upload slots and segment-end restaging. Descriptor sets must not be updated or freed while a submitted draw can still reference them. Reusing the historical cache's frame-only retirement logic without mapping it to current upload/submission completion would be unsafe.

### Draw recording and batching
- `TexturesFor(...)` already has the per-stage texture IDs and each translation's `textureKinds`; it currently writes packed `Handle` values into the draw record.
- `DrawOp` currently has no texture descriptor-set member. It binds the arena set when pixel constants change, and gathers adjacent compatible draws.
- `Gathering` combines indexed draws into one indexed draw and non-indexed draws into `vkCmdDrawMultiEXT`. Its current join test checks command buffer, indexed mode, and state-change bits; it has no texture-set equality test.
- In per-draw mode, the texture descriptor set must be captured in `DrawOp`, bound at set 1, and included in the join predicate. Different texture sets must end the run. For a draw with no texture state change, the descriptor set can remain bound; for every run, all gathered draws must share the same set.
- The texture IDs and declared kinds are available during draw construction; the implementation should pass them into a descriptor-set lookup before the `DrawOp` is submitted to the recorder. It must not reconstruct IDs from the packed shader record, because that record is intentionally a bindless handle format.

### Historical implementation reference
The pre-bindless implementation at `a7fc89e0a66eaccbb2f6479f214a0755afd3dc7c` implemented `DescriptorSet(ids, kinds)`. It keyed sets on all 32 IDs plus the declared kind for each slot, filled invalid/mismatched slots with a kind-correct fallback, and wrote one combined-image-sampler descriptor to each binding. This is a useful source for the descriptor writer and cache key, but its pool retirement and frame accounting must not be copied unchanged into the current segmented uploader.

### Safe implementation order
1. Add a pipeline capability query and mode flag, but keep the refusal until all downstream legacy pieces are ready.
2. Create both set-1 layouts conditionally and ensure the chosen layout is the one used by pipeline layouts.
3. Add legacy descriptor pools/cache with explicit retirement tied to completed renderer submissions; invalidate on `ForgetViews`, image destruction/reuse, and sampler lifetime changes.
4. Add `DescriptorSet(ids, kinds)` to both Vulkan and no-Vulkan declarations.
5. Add descriptor-set identity to `DrawOp` and its gather compatibility check; bind set 1 before the draw run.
6. Make shader translation select static per-slot variables in legacy mode for both vertex and fragment modules. The existing translator branch alone is insufficient until this caller selection is wired.
7. Only then allow device creation without bindless features and run SPIR-V checks plus an actual Mali device test.


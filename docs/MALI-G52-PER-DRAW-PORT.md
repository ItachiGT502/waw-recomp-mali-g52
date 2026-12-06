# Mali-G52 per-draw texture binding fallback

## Goal

Keep the current bindless path for devices that support descriptor indexing, and
add a legacy per-draw descriptor path for devices that do not. This is not a
driver workaround: shaders and descriptor layouts must genuinely stop requiring
descriptor indexing on the fallback path.

## Verified baseline

The bindless conversion is commit
`64fb131f0b6f6b7d1d609c648d1f46c31e7fcbba`; its parent is
`a7fc89e0a66eaccbb2f6479f214a0755afd3dc7c`. Comparing those revisions shows
22 changed files. The old implementation used one combined image sampler per
texture slot (32 slots) and built/bound a descriptor set for the draw. The
current implementation uses an image array (65,536 entries), a sampler array
(4,096 entries), and draw-record handles.

The pre-bindless design is therefore a real historical implementation to port,
not a hypothetical GLES backend. It still needs to be reconciled with changes
made after that commit.

## Files in the bindless conversion

- `runtime/gpu/vulkan/bindings.h`: descriptor-set bindings and push-constant
  layout changed.
- `runtime/gpu/vulkan/pipeline.cpp`, `pipeline.h`: feature requirements,
  descriptor layouts, pools, and device capability decisions changed.
- `runtime/gpu/vulkan/shader_translator.cpp`, `shader_translator.h`,
  `spirv.cpp`, `spirv.h`: shader declarations and sampled-image indexing
  changed.
- `runtime/gpu/vulkan/texture_cache.cpp`, `texture_cache.h`: image/sampler
  descriptor storage and per-draw descriptor-set creation changed.
- `runtime/gpu/vulkan/renderer_draw.cpp`, `renderer_state.h`: draw texture
  lookup, descriptor binding, and draw-record handling changed.
- `runtime/gpu/vulkan/recorder.cpp`, `recorder.h`: draw record and command
  recording interfaces changed.
- `runtime/gpu/vulkan/renderer.cpp`, `renderer_frame.cpp`,
  `renderer_resolve.cpp`, `renderer_diagnostics.cpp`,
  `display_table.cpp`: lifecycle, resolve, and diagnostics integration changed.
- `tools/upload_texture.cpp`: texture test path changed.
- `docs/rendering.md`, `docs/shaders.md`, `docs/textures.md`: design docs
  changed.

## Port strategy

1. Keep device probing and logging independent of the selected texture mode.
   A device without the required descriptor-indexing features must be allowed
   only when the legacy shader/layout path is selected.
2. Restore the old descriptor-set layout and push-constant declarations in a
   compatibility mode. Do not simply lower the bindless array size: a 256-entry
   array still needs the indexing features the Mali-G52 lacks.
3. Make shader translation produce statically declared per-slot combined
   image samplers in compatibility mode. No runtime indexing into a descriptor
   array is permitted in the generated SPIR-V.
4. Reintroduce per-draw descriptor-set assembly from the current texture-cache
   entries, preserving present-day upload, resolve, memory-write, and lifetime
   rules.
5. Bind that descriptor set for each draw and ensure draw-record / recorder
   code is bypassed only where its texture-handle data is no longer required.
6. Keep the bindless path unchanged for capable GPUs; select the fallback from
   queried capabilities, with an optional diagnostic override for testing.

## Correctness gates

- The fallback must create a Vulkan device and pipeline layout without enabling
  unsupported descriptor-indexing features.
- Generated vertex and fragment SPIR-V must contain no descriptor-array
  non-uniform indexing requirements on the fallback path.
- All 32 texture slots, 2D/cube/volume views, sampler state, empty-slot
  stand-ins, render-target resolves, and texture replacement must retain their
  current semantics.
- Run existing texture upload/readback tests and Android ARM64 build.
- On the OPPO Mali-G52, capture the device summary and first successful frame
  before performance tuning. Only then measure frame pacing and adjust quality
  settings toward 30 FPS.

## Performance note

Per-draw descriptor binding adds CPU/driver work compared with the bindless
path. It is a compatibility trade-off, not a promised performance improvement.
The 30 FPS target must be measured on the actual device.


## Follow-up inspection: current bindless boundary (2026-12-06)

The old pre-bindless revision is useful as a reference, but the current renderer cannot
be made compatible by restoring its old `bindings.h` or `renderer_draw.cpp` alone.

### Confirmed current dependencies

- `shader_translator.cpp` declares one image array per sampled kind at set 1 /
  binding 0, plus the sampler array at set 1 / binding 1. Its texture fetch path
  extracts image and sampler indices from the draw record and emits
  `OpAccessChain` + `OpLoad` + `OpSampledImage`. For paths without the pixel
  waterfall it explicitly requires `SPV_EXT_descriptor_indexing`,
  `ShaderNonUniform`, and `SampledImageArrayNonUniformIndexing`.
- `renderer_draw.cpp` writes `vk::textures::Handle(...)` values into
  `kRecordTextures` (and the pixel-texel record where enabled). Those values
  are indices into the global image/sampler arrays, not descriptor bindings.
- `texture_cache.cpp` owns one global bindless descriptor set. Images are
  written individually to binding 0; samplers are written individually to
  binding 1. The cache's ids encode an image id and sampler index.
- `pipeline.cpp` creates the update-after-bind / partially-bound set layout
  and rejects devices missing descriptor-indexing features and descriptor
  limits. The feature checks are not the only incompatibility: the translated
  SPIR-V itself uses runtime descriptor-array indexing.

### Compatibility seam

The smallest safe first milestone is a *separate legacy texture-binding mode*,
not a global rollback:

1. Keep the current texture upload, resolve adoption, gamma-view, volume-view,
   and sampler-key logic. Add a legacy descriptor-set materialization API that
   takes the current texture ids plus the shader's per-slot `textureKinds`.
2. Build a per-draw set with 32 statically numbered combined-image-sampler
   bindings (empty slots receive valid 1x1 stand-ins of the correct kind).
   The set must own/reference image views and samplers until every command
   buffer using it has completed; cache eviction and resolve-view replacement
   must not invalidate in-flight sets.
3. Add a legacy shader translation branch. For each sampled slot, declare a
   single `OpTypeSampledImage` variable at binding = slot, then load that
   variable directly. The fetch must not emit image/sampler index extraction,
   `OpAccessChain` into a descriptor array, NonUniform decorations, or the
   descriptor-indexing extension/capabilities.
4. Give legacy pipelines a matching set layout and bind the returned per-draw
   set before the draw. Keep bindless layouts and translation unchanged for
   devices that pass the existing capability checks.
5. Initially disable draw merging / hardware draw aggregation for the legacy
   path unless each merged guest draw can supply a compatible descriptor set.
   This avoids silently sampling one draw's textures for another draw.

### Risks and explicit non-goals

- Do not simply remove the feature checks: it would leave invalid SPIR-V and
  incompatible descriptor layouts on Mali.
- Do not reintroduce the old texture cache wholesale. The current cache has
  newer resolve, volume, gamma readback, memory-write invalidation, and image
  lifetime handling that the fallback must preserve.
- The old descriptor-set cache implementation may be adapted for pool reuse,
  but its assumptions about image ownership and cache invalidation need review.
- Do not enable the fallback until tests cover 32 bindings, 2D/cube/3D view
  kinds, empty-slot stand-ins, sampler state, descriptor lifetime, and shader
  modules free of descriptor-indexing capabilities.

### Next implementation slice

Implement and test the legacy shader declaration/fetch path behind a compile-time
or runtime mode first. This is independent of the Vulkan descriptor pool and gives
a testable guarantee that Mali-targeted SPIR-V no longer indexes descriptor arrays.
Only then wire the per-draw descriptor allocator and pipeline-layout selection.


### Translator implementation notes (2026-12-06)

A second source-level comparison narrows the first code change:

- In the current `DeclareInterface`, `m_result.textureKinds[slot]` is already resolved from `m_textureDimensions[slot]` before descriptor declarations. This is the right point to declare one legacy variable per used slot, with `Binding = slot` and type `OpTypeSampledImage` for that slot's 2D, cube, or 3D image.
- The pre-bindless translator did exactly this: one `UniformConstant` `OpVariable` per sampled slot, decorated with set 1 and binding equal to the slot. Its fetch path loaded that combined sampled image and used `OpImage` only when it needed the underlying image for size queries.
- The current fetch path has a distinct bindless-only section: it reads the handle from `kRecordTextures`, extracts image and sampler indices, applies the piecewise-readback bit, indexes the image and sampler arrays, then combines them with `OpSampledImage`. In legacy mode this should become a direct `OpLoad` of the slot variable. `OpImage` remains available for `OpImageQuerySizeLod`; the loaded sampled-image object remains the operand for sampling.
- `m_result.textureKinds` and `m_result.textureMask` already provide the exact descriptor bindings and view kinds needed by a later per-draw binder. This avoids trying to infer dimensions again in renderer code.

The translator branch can therefore be isolated behind an explicit mode: keep the existing bindless arrays and handle path byte-for-byte in the default mode; in legacy mode declare per-slot combined samplers and bypass all handle decoding. The renderer must not select this mode until the pipeline layout and per-draw descriptor writer exist. This first slice alone is not a runnable Mali fallback.

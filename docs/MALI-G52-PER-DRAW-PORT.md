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

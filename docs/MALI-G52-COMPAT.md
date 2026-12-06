# Mali-G52 compatibility experiment

Status: investigation only; Mali-G52 support is not yet implemented.

## Goal
Investigate a safe Vulkan renderer fallback for Mali-G52 without weakening the existing capability checks.

## Constraints to verify
- Descriptor indexing feature support reported by the device.
- Sampled-image and sampler descriptor limits.
- Shader use of non-uniform texture indexing.
- Texture-cache and descriptor-set update behavior.

## Performance target
Aim for a stable 30 FPS on OPPO CPH2579 (Mali-G52 MC2), subject to successful rendering and device testing. This is a target, not a measured result.

## First milestone
Collect an exact Vulkan capability report and trace all bindless texture assumptions before changing renderer behavior.

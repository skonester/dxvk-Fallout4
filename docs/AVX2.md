# AVX2 Status

This document is the reference for AVX2/FMA work in this Fallout 4 DXVK branch.

## Build

AVX2 and FMA are on by default through the Meson option `dxvk_avx2`. The flags apply to all project code:

- MSVC/clang-cl gets `/arch:AVX2` and `/clang:-mfma`.
- GCC/Clang-style compilers get `-mavx2` and `-mfma`.

Set `DXVK_AVX2=0` before running `build_dx11.ps1`, or pass `-Ddxvk_avx2=false` to Meson, to build for CPUs without AVX2.

Do not enable AVX2 for selected source files only. Inline functions such as `DxvkGraphicsPipelineStateInfo::hash()` return different values with and without AVX2, so files built with different flags could disagree about the hash of the same object.

Several header-only helpers contain AVX2 code paths that activate when included from AVX2-enabled translation units:

- `src/util/util_vector.h`
- `src/util/util_string.h`
- `src/util/util_bit.h`
- `src/dxvk/dxvk_hash.h`
- `src/dxvk/dxvk_graphics.h`
- `src/dxvk/dxvk_graphics_state.h`

## Implemented AVX2 Areas

### Matrix Operations

File: `src/util/util_matrix.cpp`

Status: implemented.

Implemented work:

- AVX2 matrix `operator+`
- AVX2 matrix `operator-`
- AVX2 scalar `operator*`
- AVX2 scalar `operator/`
- AVX2 component-wise `operator*`
- AVX2 in-place `operator+=`
- AVX2 in-place `operator-=`
- AVX2 transpose path
- AVX2 determinant helper work
- AVX2/FMA inverse path

### Vector Helpers

File: `src/util/util_vector.h`

Status: implemented as header-only helpers.

Implemented work:

- `Vector4x2` helper for processing two `Vector4` values in one 256-bit register.
- Batch load/store helpers.
- Component-wise add, subtract, multiply, scalar multiply, and in-place variants.

### SPIR-V Decompression

File: `src/spirv/spirv_compression.cpp`

Status: implemented.

Implemented work:

- AVX2 block decode in `SpirvCompressedBuffer::decompress()`.
- Parallel shift/mask operations for packed compressed data.
- `_mm256_permutevar8x32_epi32` use where suitable.
- Scalar fallback for unsupported builds and remainder cases.

### Image Data Packing

File: `src/dxvk/dxvk_util.cpp`

Status: implemented.

Implemented work:

- `copyRowAVX2` copies 32-byte chunks with `_mm256_loadu_si256` and `_mm256_storeu_si256`.
- Used by `packImageData` paths where row copying is suitable.
- Scalar fallback handles tails and non-AVX2 builds.

### Hashing and Packed State Equality

Files:

- `src/dxvk/dxvk_hash.h`
- `src/dxvk/dxvk_graphics_state.h`
- `src/util/util_bit.h`

Status: implemented for packed graphics and compute pipeline-state hashing/equality.

Implemented work:

- `DxvkHashState4` batches four 64-bit hash lanes with AVX2.
- Packed graphics and compute pipeline-state hashes feed aligned 32-byte chunks into the SIMD hash helper.
- Final hash folds SIMD lanes with XOR.
- `bit::bcmpeq()` uses AVX2 byte comparison over 32-byte chunks where struct layout is suitable.

### Meta Shader and Shader Key Helpers

Files:

- `src/dxvk/dxvk_meta_clear.cpp`
- `src/dxvk/dxvk_shader_builtin.cpp`
- `src/dxvk/dxvk_shader_key.cpp`

Status: implemented.

Implemented work:

- `determineWorkgroupSize()` uses AVX2 comparison against candidate `VkImageViewType` values.
- `emitFormatVector()` uses a branch-minimized active-lane path.
- `DxvkShaderHash::eq()` uses `std::memcmp()` under AVX2 builds.
- `DxvkShaderHash::hash()` packs metadata and shader hash data into 64-bit chunks before hashing.

### Pipeline Manager and Pipeline State Lookups

Files:

- `src/dxvk/dxvk_graphics.h`
- `src/dxvk/dxvk_graphics_state.h`
- `src/dxvk/dxvk_constant_state.cpp`

Status: implemented.

Implemented work:

- `DxvkGraphicsPipelineShaders::eq()` uses `std::memcmp()` under AVX2 builds.
- `DxvkGraphicsPipelineShaders::hash()` is scalar on purpose. An earlier version packed two shader cookies into each 64-bit word, which kept the vertex shader out of the low hash bits. All pipelines that shared a pixel shader then used the same slot in the pipeline lookup cache.
- Packed graphics and compute pipeline-state structs use AVX2 equality and hash batching.
- `DxvkBlendMode::normalize()` has an AVX2 comparison helper for blend-state normalization.
- Depth/stencil normalization remains scalar.

### Descriptor Update List Processing

File: `src/dxvk/dxvk_descriptor_info.cpp`

Status: implemented.

Implemented work:

- `copy_nontemporal<32u>()` uses `_mm256_stream_si256`.
- `clear_nontemporal()` uses AVX2 streaming zero stores for 32-byte chunks.

### Memory Allocator Page Management

File: `src/dxvk/dxvk_allocator.cpp`

Status: implemented for page-mask initialization and clearing.

Implemented work:

- AVX2 helper fills full 32-bit page-mask words eight at a time.
- `getPageAllocationMask()` uses AVX2 stores where the mask layout is naturally vectorizable.
- Free-list traversal, range merging, and pool allocation remain scalar because those paths mutate pointer/index structures.

### String Processing

File: `src/util/util_string.h`

Status: implemented as guarded header-only AVX2 paths.

Implemented work:

- AVX2 `length()` fast paths for 1-byte and 2-byte strings.
- AVX2 ASCII-to-wide expansion in `transcodeString()`.
- Scalar fallback remains for unsupported encodings, tails, and non-AVX2 builds.

### Implicit Resolve Tracking

File: `src/dxvk/dxvk_implicit_resolve.cpp`

Status: implemented.

Implemented work:

- AVX2 age comparisons for resolve-view cleanup with `_mm256_cmpgt_epi64`.
- Four tracking IDs are processed per vectorized chunk.
- Scalar fallback handles tails and non-AVX2 builds.

### Statistics Counter Operations

File: `src/dxvk/dxvk_stats.cpp`

Status: implemented.

Implemented work:

- AVX2 `diff()`, `merge()`, and `reset()` loops process four 64-bit counters per iteration.
- Scalar tail loop handles category-count changes.

## Relationship to the D3D11 Governor

The AVX2/SIMD work is separate from the D3D11 frame governor.

Current governor options include:

```ini
d3d11.governorMode
d3d11.governorPacing
d3d11.governorDrawShedding
d3d11.governorDrawBudget
d3d11.governorMaxSkipsPerFrame
d3d11.governorTargetPercent
d3d11.governorSkipMaxVertices
d3d11.governorRecoveryFrames
```

The older plateau compatibility options also still exist:

```ini
d3d11.drawPlateauMode
d3d11.drawPlateauBaseline
d3d11.drawPlateauTargetPercent
d3d11.drawPlateauSkipMaxVertices
```

Current testing guidance for the settlement scene is to use the newer governor keys and avoid `d3d11.drawPlateauMode`.

Recommended active test config:

```ini
[Fallout4.exe]
dxvk.maxFrameRate = 60
dxgi.maxFrameLatency = 1
dxgi.syncInterval = 1

d3d11.governorMode = True
d3d11.governorPacing = True
d3d11.governorDrawShedding = True
d3d11.governorDrawBudget = 6500
d3d11.governorMaxSkipsPerFrame = 500
d3d11.governorSkipMaxVertices = 24
d3d11.governorTargetPercent = 110
d3d11.governorRecoveryFrames = 30

dxvk.hud = fps,drawcalls
```

The governor HUD is surfaced through the draw-call HUD item:

- `Governor sleep:` shows early governor sleep and limiter sleep in microseconds.
- `Governor skip:` shows skipped draw calls when shedding is active.

The HUD also shows `AVX2: on` or `AVX2: off` for the build in use. `dxvk.showAvx2 = False` hides that line and does not change which code runs.

## Deferred or Not Implemented

These are still candidates but are not implemented in the current tree:

- `src/dxvk/dxvk_staging.cpp`: memory-copy/reset specialization.
- `src/dxvk/dxvk_barrier.cpp`: barrier interval/tree traversal.
- `src/dxvk/dxvk_shader_io.cpp`: shader IO sorting and compatibility checks.
- `src/dxvk/dxvk_format.cpp`: format lookup/prefetch experiments.
- `src/dxvk/dxvk_meta_blit.cpp`: meta shader generation swizzle experiments.
- `src/dxvk/dxvk_meta_copy.cpp`: meta shader generation swizzle experiments.
- `src/dxvk/dxvk_meta_mipgen.cpp`: meta shader generation swizzle experiments.

## Removed After Regression Testing

The following draw-path experiments were removed or should remain out of the current AVX2 strategy because they touched stateful D3D11/DXVK draw submission paths and caused or risked frame-time regressions:

- AVX2 `HasDirtyGraphicsBindings()` replacement.
- AVX2 dirty binding mask early-outs in D3D11 context binding application.
- CPU-side per-draw frustum culling.
- Vertex-buffer bounds copying/scanning and `ComputeBounds()` support.
- AVX2 gather-based multi-draw batching checks.
- `DirectMultiDrawBatchSize` increase from 256 to 512.
- Draw-count downscaling through `d3d11.downscaleFactor`.
- Experimental config options `d3d11.mergeDrawCalls`, `d3d11.frustumCull`, `d3d11.occlusionCull`, and `d3d11.downscaleFactor`.

Current rule: keep speculative SIMD work out of the draw submission path unless it has narrow profiling data, a correctness proof, and a clean runtime gate.

## Implementation Guidelines

- Prefer SIMD in naturally batchable helper code.
- Avoid stateful draw-submission paths for SIMD experiments.
- Keep scalar fallbacks for every AVX2 path.
- Use unaligned loads/stores unless alignment is guaranteed.
- Avoid gathers in hot loops unless profiling proves they win.
- Avoid adding memory copies, locks, resource scans, or extra synchronization to render-thread paths.
- Hash values must differ in their low bits, since look-up tables index with them.

## Testing Strategy

1. Build with the default settings, and with `DXVK_AVX2=0` for comparison.
2. Use `dxvk.hud = fps,drawcalls` in both runs.
3. Benchmark Fallout 4 with consistent saves, camera direction, weather, time of day, and settlement load.
4. Compare frame-time lows and stutter, not only average FPS.

## Current Next Steps

1. Keep the newer D3D11 governor separate from AVX2 experiments.
2. Tune `d3d11.governorDrawBudget`, `d3d11.governorMaxSkipsPerFrame`, and `d3d11.governorSkipMaxVertices` for the 39 FPS settlement case.
3. Preserve only SIMD changes that improve real frame-time consistency.
4. Leave draw submission scalar unless future profiling proves a narrow AVX2 path is worth the risk.

# render3d

English | [简体中文](README.zh-CN.md)

Pure-Lin (`[pure]`) 3D scene graph, procedural geometry, glTF 2.0 scene importer & CPU Linear Blend Skinning, flat-arena SAH BVH ray picking & sliding collision, **scanline `@NoGC` SIMD software rasterizer** (`SoftRenderer3d` outputting directly to `draw2d.SurfaceRgba`), and **`LWG3` WebGPU** little-endian binary command stream encoder.

Zero FFI, zero `@Extern` / `@Link` — compiles cleanly to Native (x86_64 / ARM64), `wasm32`, and JS targets.

## Installation

```toml
[dependencies]
"lin-community/render3d" = "0.2.0"
```

Requires Lin `>=0.22.0`.

## Conventions

- **Coordinate System**: Right-handed, `+X` right, `+Y` up, `-Z` forward.
- **Matrices**: Column-major `vecmath.Mat4` (`m[col * 4 + row]`), right-multiplied `proj * view * model * point`.
- **Depth Range**: `PerspectiveZO` (`z ∈ [0, 1]`) + `Frustum3.FromViewProjZO` for `SoftRenderer3d`, WebGPU (`LWG3`), and Vulkan; `Perspective` (`z ∈ [-1, 1]`) + `Frustum3.FromViewProj` for OpenGL 3.3 Core (`gfx-ffi`).
- **Pixels**: `RGBA8888` packed `U32` (`0xRRGGBBAA`, straight alpha, top-down row order). `Texture3d.FromImage` explicitly byte-packs `image.Image.pixels` (no little-endian `*U32` cast).
- **Winding**: Counter-clockwise (`CCW`) front faces with default backface culling.

## Quick Start

```lin
import draw2d
import render3d
import vecmath

fun RenderDemo(var target: draw2d.SurfaceRgba) -> Unit ! render3d.Render3dError {
	var scene = render3d.Scene3d.New()
	_ = try scene.AddLight(render3d.Light3d.Directional{
		direction: vecmath.Vec3.New(-0.5, -1.0, -0.4)
		color: vecmath.Vec3.One()
		intensity: 1.5f32
		castShadow: true
	})
	let mat = try scene.AddMaterial(render3d.Material3d.DefaultPbrLite(
		vecmath.Vec4.New(0.22, 0.74, 0.97, 1.0),
		0.6f32,
		0.3f32
	))
	let mesh = try scene.AddMesh(render3d.Mesh3d.Box(1.5, 1.5, 1.5))
	let node = try scene.AddNode("cube", render3d.NodeId.Invalid())
	try scene.AttachMesh(node, mesh, mat)

	let cam = render3d.Camera3d{
		eye: vecmath.Vec3.New(2.5, 2.0, 4.0)
		target: vecmath.Vec3.Zero()
		up: vecmath.Vec3.UnitY()
	}
	var renderer = try render3d.SoftRenderer3d.New(render3d.SoftRenderConfig{
		width: target.Width()
		height: target.Height()
	})
	try renderer.RenderScene(var scene, cam, var target)
	.Ok(.())
}
```

## Exported Modules & Key Types

- **Errors & Limits**: `Render3dErrorKind`, `Render3dError`, `Render3dLimits`
- **Scene Graph**: `Scene3d`, `NodeId`, `Node3d`, `Transform3d`, `Camera3d`, `CameraProjection3d`, `OrbitControls`
- **Assets & Shading**: `Mesh3d` (`Box`, `Sphere`, `Plane`, `Cylinder`, `Torus`, `Grid`, `Axes`), `Texture3d`, `Material3d` (`.Unlit`, `.BlinnPhong`, `.PbrLite`), `Light3d` (`.Directional`, `.Point`, `.Hemisphere`), `FogMode3d`, `Fog3d`
- **glTF & Skinning**: `FromGltfScene`, `ApplySkinningInto`
- **Render Queue**: `RenderList`, `DrawCall3d` (`PackFrameUniformsInto`, `PackObjectUniformInto`)
- **Software Rasterizer**: `SoftRenderer3d`, `SoftRenderConfig` (tight scanline incremental half-space edge functions, clip-bypass & early backface/screen culling, Top-Left fill rule, Sutherland-Hodgman near-plane clip, Early-Z, perspective-correct interpolation, vertex-interpolated directional shadow map, 3x3 PCF, `@NoGC` flat-scalar shaders with `FastInvSqrtF32` / `FastPowIntF32`, bilinear sampling)
- **Spatial Picking**: `Bvh3d`, `PickHit3d` (SAH flat-arena BVH with stack-allocated raycast traversal eliminating per-ray heap allocations, Möller-Trumbore `Raycast`, `OverlapSphere`, `SlideSphere`, `SlideCapsule`)
- **WebGPU Wire Protocol**: `Lwg3Writer`, `Lwg3Header`, `ParseLwg3Header`, `ValidateLwg3Stream` (`"LWG3"` v1, opcodes `0x01`–`0x0A`)
- **KTX2 Container Metadata (`0.2.0`, `src/ktx2.lin`)**: `ParseKtx2Header`, `ParseKtx2`, `ParseKtx2WithLimits`, `Ktx2LevelSlice`, `EncodeKtx2Container`, `InspectKtx2Format` (BC7, ETC2, ASTC 4×4/8×8, RGBA8/RGBA16F, BasisUniversal), `Ktx2Supercompression`, and Khronos Basic DFD descriptor validation (`0 unsafe`, `0` external deps)
- **Frame Profiler & HUD (`0.2.0`, `src/profiler_hud.lin`)**: `FrameProfiler` ring buffer (`BeginFrame`/`RecordPass`/`RecordCounters`/`EndFrame`/`PushFrame`), zero-alloc `ComputePercentilesInto` (P50 / P95 / P99.9 / FPS), `HudSnapshot`, and `FormatHudText`

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
```

## Performance Baselines (`0.1.3` → `0.1.4`)

Measured serially on Apple Silicon (`aarch64-macos`) with official `Lin 0.22.0-rc.1` (`--opt speed --samples 5 --time 300ms`), comparing `0.1.3` (Before) vs `0.1.4` (After):

| Benchmark | `0.1.3` Median | `0.1.4` Median | Speedup | Variance | Allocs / op | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchTransformVerticesSimd4096` | `16.3 µs` | **`1.9 µs`** | **`8.58×`** | `±0.1%` | `0 B / 0` | 4,096 verts SoA clip-space transform (`2.16B verts/s`, 2× unrolled pinned `F32x4.Load`/`Store`; `clang -O3` C ref: `0.47 µs`) |
| `BenchSoftRenderSphereShadow640x360` | `45.5 ms` | **`9.1 ms`** | **`5.00×`** | `±1.3%` | `0 B / 0` | PBR-Lite sphere + floor + 512×512 3×3 PCF shadow (`110 FPS` pure-Lin CPU) |
| `BenchApplySkinning1000Verts` | `193.2 µs` | **`41.8 µs`** | **`4.62×`** | `±0.2%` | `0 B / 0` | 64-joint LBS skinning + full validation over 1,000 verts (`F32x4` column-major matrix blend; `clang -O3` C ref without validation: `1.85 µs`) |
| `BenchSoftRenderSceneMultiLightFog640x360` | `57.9 ms` | **`13.7 ms`** | **`4.23×`** | `±0.6%` | `0 B / 0` | 1 Dir + 2 Point + 1 Hemi + Linear Fog + 512×512 3×3 PCF shadow (`73 FPS` pure-Lin CPU) |
| `BenchSoftRenderSphereShadow320x180` | `11.0 ms` | **`3.1 ms`** | **`3.55×`** | `±1.4%` | `0 B / 0` | PBR-Lite sphere + floor + 256×256 shadow map (`323 FPS`) |
| `BenchSoftRenderTexturedCube320x180` | `3.6 ms` | **`1.2 ms`** | **`3.00×`** | `±4.6%` | `0 B / 0` | Textured Blinn-Phong cube, 320×180 (`833 FPS`, 4-wide `F32x4` scanline + 4-channel SIMD bilinear) |
| `BenchBvhRaycast1000Rays` | `232.9 µs` | **`188.3 µs`** | **`1.24×`** | `±2.3%` | `0 B / 0` | 1,000 rays against 2k-tri sphere BVH (leaf-contiguous triangles + front-to-back `@NoGC` stack traversal) |

### `0.2.0` KTX2 & Frame Profiler Baselines (`Lin 0.22.0`, `aarch64-macos`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseKtx2HeaderOnly` | **`68.7 ns`** | `69.2 ns` | **`1.08 GB/s`** | **`0 B`** | **`0`** |
| `BenchParseKtx2Bc7WithDfd` | **`610.6 ns`** | `611.0 ns` | **`805.9 MB/s`** | `129 B` | `2` |
| `BenchProfilerPercentiles120Frames` | **`5.4 us`** | `5.4 us` | — | **`0 B`** | **`0`** |

`0.1.4` upgrades the hot geometry, skinning, BVH, and software rasterizer pipelines to 4-pixel-wide `core.simd.F32x4` (and `F32x8` AVX2 on x86_64) at `0 B / 0 allocs/op`:
- **Exact Top-Left Horizontal Span Clipping + 4-wide `F32x4` Scanline Shaders** (`soft_simd_span.lin`, `soft_simd_pt2.lin`, `soft_raster_loops.lin`, `soft_raster_blinn_dir.lin`, `soft_raster_pbr_dir.lin`, `soft_raster_pt2.lin`, `soft_raster_pbr_pt2.lin`, `soft_raster_hf.lin`): computes exact `[xStart, xEnd]` per scanline (zero empty pixels scanned, bit-exact Top-Left coverage), steps linearized perspective gradients across 4-pixel `F32x4` chunks with 4-wide Early-Z skip, hardware `F32x4.Sqrt()` normal/view/half normalization, 4-wide binary-exponentiation Blinn specular, 4-wide Cook-Torrance PBR GGX/Smith/Schlick, 4-wide point lights / hemisphere / fog, cross-arch NaN-safe clamps (`lo.Max(hi.Min(v))`), and 4-channel `F32x4` bilinear texture filtering.
- **4-wide SIMD Shadow Map Rasterizer & Depth Clears** (`soft_shadow.lin`, `simd_dispatch_other.lin`, `simd_dispatch_x64.lin`): `@NoGC` exact-span `F32x4.Min` shadow depth writing, 4× unrolled pinned `ClearF32BufferSimd`, and 2× unrolled pinned `TransformVerticesSoaSimd`.
- **SIMD Linear Blend Skinning** (`skinning.lin`, `gltf_import.lin`): single-pin raw pointers + 4-wide `F32x4` finiteness pre-validation + `F32x4` column-major joint matrix transform reusing `c0..c2` for position and normal blends.
- **Compact Leaf-Contiguous Front-to-Back BVH Raycast** (`bvh.lin`, `bvh_build.lin`, `bvh_geom.lin`): reorders triangles into compact 72-byte `BvhTriGeom` + `BvhTriMeta` arrays at build time and runs `@NoGC` front-to-back child-ordered stack traversal with `stackDist` early subtree culling and delayed-division Möller-Trumbore intersection (zero per-ray heap allocation).
- Differential parity verified in `soft_opt_diff_test.lin` and `soft_opt_diff2_test.lin` across all modes `fastMode 1–7` & `3` vs reference `ShadeFragment` (`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left zero cracks, Early-Z depth match).

## Known Limitations

- Single-threaded CPU software rasterizer suited for 320x180–960x540 previews and headless golden-image tests; use `LWG3` WebGPU or `gfx-ffi` OpenGL 3.3 Core for high-resolution real-time scenes.
- Only 1-level directional shadow mapping is implemented in v0.1; point lights do not cast omnidirectional cube shadows.
- Normal maps in `SoftRenderer3d` fall back to interpolated geometric normals when tangents are not present (hardware backends may sample full tangent-space normal maps).
- Morph targets, GPU block-texture transcoding (BasisLZ/BC7/ETC2/ASTC decompression to RGBA; `0.2.0` parses KTX2 container headers, DFD, and mip indices), Draco, IBL, SSAO, and Bloom are out of scope.

## License

Apache-2.0. See [LICENSE](LICENSE).

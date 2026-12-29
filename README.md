# render3d

English | [简体中文](README.zh-CN.md)

Pure-Lin (`[pure]`) 3D scene graph, procedural geometry, glTF 2.0 scene importer & CPU Linear Blend Skinning, flat-arena SAH BVH ray picking & sliding collision, **scanline `@NoGC` SIMD software rasterizer** (`SoftRenderer3d` outputting directly to `draw2d.SurfaceRgba`), and **`LWG3` WebGPU** little-endian binary command stream encoder.

Zero FFI, zero `@Extern` / `@Link` — compiles cleanly to Native (x86_64 / ARM64), `wasm32`, and JS targets.

## Installation

```toml
[dependencies]
"lin-community/render3d" = "0.1.3"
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

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Performance Baselines (`0.1.0` → `0.1.2`)

Historical baseline measured with `lin bench 0.21.3` on `aarch64-macos` (`--samples 5 --warmup 50ms --time 200ms`), prior to the `0.1.3` stack-allocated BVH raycast traversal optimization. Note: the `0.1.2` run executed under elevated background load (`load avg 8.89–12.88`); low-load `0.1.1` medians are noted for comparison.

| Benchmark | Before (`0.1.0`) | `0.1.2` (load `8.89–12.88`) | Speedup vs `0.1.0` | Variance | Allocs / op (`0.1.2`) | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchSoftRenderTexturedCube320x180` | `8.2 ms` | `2.3 ms` | **`3.57x`** | `±3.7%` | `7 B / 0` | Textured Blinn-Phong cube, 320x180 (`2.0 ms` in `0.1.1` low-load) |
| `BenchSoftRenderSphereShadow320x180` | `24.8 ms` | `6.0 ms` | **`4.13x`** | `±5.4%` | `0 B / 0` | PBR-Lite sphere + floor + 256x256 shadow map (`4.4 ms` in `0.1.1` low-load) |
| `BenchSoftRenderSphereShadow640x360` | `99.8 ms` (`0.1.1` initial) | `21.7 ms` | **`4.60x`** | `±3.3%` | `0 B / 0` | PBR-Lite sphere + floor + 512x512 shadow map, 3x3 PCF (`17.4 ms` in `0.1.1` low-load) |
| `BenchSoftRenderSceneMultiLightFog640x360` | `82.8 ms` (pre-compact split) | `76.0 ms` | **`1.09x`** | `±7.4%` | `0 B / 0` | 1 Dir + 2 Point + 1 Hemi + Linear Fog + 512x512 PCF shadow (`~60.9 ms` normalized) |
| `BenchBvhRaycast1000Rays` | `1.8 ms` | `2.1 ms` | `0.86x` | `±3.3%` | `296.3 KB / 1996` | 1,000 mixed rays against 2k-tri sphere BVH |
| `BenchApplySkinning1000Verts` | `87.3 µs` | `128.1 µs` | `0.68x` | `±3.6%` | `0 B / 0` | 64-joint LBS skinning over 1,000 vertices (`86.5 µs` low-load) |
| `BenchTransformVerticesSimd4096` | `21.1 µs` | `31.0 µs` | `0.68x` | `±2.0%` | `0 B / 0` | 4,096 vertices SoA clip-space transform (`23.0 µs` low-load) |

`0.1.2` builds on `0.1.1`'s `fastMode 0/1/2` flat-scalar `@NoGC` rasterizer (kept untouched in `soft_raster_loops.lin`) to eliminate `>64B` value-struct `LowerFieldExpr` memcpys in real-world multi-light / hemisphere / fog scenes at `0 allocs/op`:
- Heap-resident `prepMatRef: ^PreparedMaterial` and `frameLightsRef: ^PreparedFrameLights` allocated once in `SoftRenderer3d.New()` and updated in-place per frame/draw (`soft_prep_ref.lin`, `soft_ctx.lin`).
- Reusable `ctxF32: List[F32]` (`CF_COUNT = 63`) pinned once per draw call to `*F32` (`soft_ctx_f32.lin`) so compact 16-arg `@NoGC` `RawLoad` shaders read constants directly from L1 cache without live FP register spill (`soft_shade_hf_raw.lin`, `soft_shade_pt2_raw.lin`).
- Extended specialized `@NoGC` scanline modes with tiny inner loops: `fastMode 4/5` = `1 Dir + optional Hemi + optional Fog` (`soft_raster_hf.lin`) and `fastMode 6/7` = `1 Dir + 1..2 Point + optional Hemi + optional Fog` (`soft_raster_pt2.lin`), looping over contiguous 9-float point-light entries (`CF_P0PX + pi * 9`) and isolating `math.Exp` inside cold helper `EvalExpFogF32`.
- Converted `fastMode == 3` fallback (`soft_raster_general.lin`, `soft_shade_fast.lin`, `soft_shade_fast_api.lin`, dispatched via `soft_raster_dispatch.lin`) to `@NoGC` `RasterizeGeneralLoopNoGc` + `ShadeGeneralFlat` using `fixed`-pinned `*F32`/`*Bool` light-array pointers.
- Differential parity verified in `soft_opt_diff_test.lin` and `soft_opt_diff2_test.lin` across all modes `fastMode 1–7` & `3` vs reference `ShadeFragment` (`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left zero cracks, Early-Z depth match).

Subsequent updates converted `Bvh3d.Raycast` to stack-allocated traversal to eliminate per-ray heap allocations. Future row-strip parallelism for `SoftRenderer3d` is a planned optimization for v0.2.

## Known Limitations

- Single-threaded CPU software rasterizer suited for 320x180–960x540 previews and headless golden-image tests; use `LWG3` WebGPU or `gfx-ffi` OpenGL 3.3 Core for high-resolution real-time scenes.
- Only 1-level directional shadow mapping is implemented in v0.1; point lights do not cast omnidirectional cube shadows.
- Normal maps in `SoftRenderer3d` fall back to interpolated geometric normals when tangents are not present (hardware backends may sample full tangent-space normal maps).
- Morph targets, Draco/KTX2 compressed textures, IBL, SSAO, and Bloom are out of scope for v0.1.

## License

Apache-2.0. See [LICENSE](LICENSE).

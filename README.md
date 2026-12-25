# render3d

Pure-Lin (`[pure]`) 3D scene graph, procedural geometry, glTF 2.0 scene importer & CPU Linear Blend Skinning, flat-arena SAH BVH ray picking & sliding collision, **scanline `@NoGC` SIMD software rasterizer** (`SoftRenderer3d` outputting directly to `draw2d.SurfaceRgba`), and **`LWG3` WebGPU** little-endian binary command stream encoder.

Zero FFI, zero `@Extern` / `@Link` — compiles cleanly to Native (x86_64 / ARM64), `wasm32`, and JS targets.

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
- **Spatial Picking**: `Bvh3d`, `PickHit3d` (SAH flat-arena BVH, Möller-Trumbore `Raycast`, `OverlapSphere`, `SlideSphere`, `SlideCapsule`)
- **WebGPU Wire Protocol**: `Lwg3Writer`, `Lwg3Header`, `ParseLwg3Header`, `ValidateLwg3Stream` (`"LWG3"` v1, opcodes `0x01`–`0x0A`)

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Performance Baselines (`0.1.0` → `0.1.1`)

Measured with `lin bench 0.21.3` on `aarch64-macos` (`--samples 5 --warmup 50ms --time 200ms`):

| Benchmark | Before (`0.1.0`) | After (`0.1.1`) | Speedup | Variance | Allocs / op (`0.1.1`) | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchSoftRenderTexturedCube320x180` | `8.2 ms` | `2.0 ms` | **`4.10x`** | `±4.5%` | `9 B / 0` | Textured Blinn-Phong cube, 320x180 |
| `BenchSoftRenderSphereShadow320x180` | `24.8 ms` | `4.4 ms` | **`5.64x`** | `±0.0%` | `9 B / 0` | PBR-Lite sphere + floor + 256x256 shadow map |
| `BenchSoftRenderSphereShadow640x360` | `99.8 ms` (`0.1.1` initial) | `17.4 ms` | **`5.74x`** | `±0.2%` | `0 B / 0` | PBR-Lite sphere + floor + 512x512 shadow map (3x3 PCF) |
| `BenchBvhRaycast1000Rays` | `1.8 ms` | `1.8 ms` | `1.00x` | `±0.3%` | `297.0 KB / 2001` | 1,000 mixed rays against 2k-tri sphere BVH |
| `BenchApplySkinning1000Verts` | `87.3 µs` | `86.7 µs` | `1.01x` | `±0.1%` | `0 B / 0` | 64-joint LBS skinning over 1,000 vertices |
| `BenchTransformVerticesSimd4096` | `21.1 µs` | `22.0 µs` | `0.96x` | `±0.6%` | `0 B / 0` | 4,096 vertices SoA clip-space transform |

`0.1.1` achieves `4.10x`–`5.74x` faster software rendering with `0 allocs/op` on steady-state frames via:
- Pre-unpacked `PreparedFrameLights`, `PreparedMaterial`, `PreparedShadowMatF32`, and reusable `^DrawShaderCtx` (`soft_prep.lin`, `soft_ctx.lin`).
- Clip-bypass + early near/degenerate/backface/screen-bounds culling before `LoadClipVert` / `LoadShadowVert` (`soft_draw_mesh.lin`, `soft_raster.lin`, `soft_shadow.lin`).
- `@NoGC` mode-specialized scanline loops (`RasterizeSolidUnlitLoopNoGc`, `RasterizeBlinnDirLoopNoGc`, `RasterizePbrDirLoopNoGc`) hoisting all context scalars out of pixel loops (`soft_raster_loops.lin`, `soft_raster_color.lin`).
- Flat-scalar `@NoGC` shading kernels with `FastInvSqrtF32` (2-iter Newton via `core.mem.BitCast`, `<1e-6` error), `FastPowIntF32`, pure-`F32` `WrapUvCoord`, vertex-interpolated orthographic shadow coordinates, and `fixed` raw pointer depth/shadow/texture reads (`soft_shade_dir.lin`).
- Differential parity verified in `soft_opt_diff_test.lin` over 240 random triangles vs reference `ShadeFragment` (`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left zero cracks, Early-Z depth match).

Per-ray stack scratch reuse for `Bvh3d.Raycast` and future row-strip parallelism for `SoftRenderer3d` are planned optimizations for v0.2.

## Known Limitations

- Single-threaded CPU software rasterizer suited for 320x180–960x540 previews and headless golden-image tests; use `LWG3` WebGPU or `gfx-ffi` OpenGL 3.3 Core for high-resolution real-time scenes.
- Only 1-level directional shadow mapping is implemented in v0.1; point lights do not cast omnidirectional cube shadows.
- Normal maps in `SoftRenderer3d` fall back to interpolated geometric normals when tangents are not present (hardware backends may sample full tangent-space normal maps).
- Morph targets, Draco/KTX2 compressed textures, IBL, SSAO, and Bloom are out of scope for v0.1.

## License

Apache-2.0. See [LICENSE](LICENSE).

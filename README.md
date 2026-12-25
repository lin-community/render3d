# render3d

Pure-Lin (`[pure]`) 3D scene graph, procedural geometry, glTF 2.0 scene importer & CPU Linear Blend Skinning, flat-arena SAH BVH ray picking & sliding collision, **2x2 Quad SIMD software rasterizer** (`SoftRenderer3d` outputting directly to `draw2d.SurfaceRgba`), and **`LWG3` WebGPU** little-endian binary command stream encoder.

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
- **Software Rasterizer**: `SoftRenderer3d`, `SoftRenderConfig` (2x2 Quad half-space edge functions, Top-Left fill rule, Sutherland-Hodgman near-plane clip, Early-Z, perspective-correct interpolation, 1-level directional shadow map, bilinear sampling)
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

## Performance Baselines

Measured with `lin bench 0.21.3` on `aarch64-macos` (`--samples 5 --warmup 50ms --time 200ms`):

| Benchmark | Median | Variance | Allocs / op | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `BenchSoftRenderTexturedCube320x180` | `8.2 ms` | `±0.7%` | `0 B / 0` | Textured Blinn-Phong cube, 320x180 |
| `BenchSoftRenderSphereShadow320x180` | `24.8 ms` | `±0.3%` | `51 B / 0` | PBR-Lite sphere + floor + 256x256 shadow map |
| `BenchBvhRaycast1000Rays` | `1.8 ms` | `±0.3%` | `297.1 KB / 2002` | 1,000 mixed rays against 2k-tri sphere BVH |
| `BenchApplySkinning1000Verts` | `87.3 µs` | `±0.4%` | `0 B / 0` | 64-joint LBS skinning over 1,000 vertices |
| `BenchTransformVerticesSimd4096` | `21.1 µs` | `±0.4%` | `0 B / 0` | 4,096 vertices SoA clip-space transform |

`SoftRenderer3d` runs single-threaded with `0 allocs/op` on steady-state frame rendering on `aarch64-macos`; `BenchApplySkinning1000Verts` (`87.3 µs`, `0 B / 0`) and `BenchTransformVerticesSimd4096` (`21.1 µs`, `0 B / 0`) are well inside the soft target. Per-ray stack scratch reuse for `Bvh3d.Raycast` and future row-strip parallelism for `SoftRenderer3d` are planned optimizations for v0.2.

## Known Limitations

- Single-threaded CPU software rasterizer suited for 320x180–960x540 previews and headless golden-image tests; use `LWG3` WebGPU or `gfx-ffi` OpenGL 3.3 Core for high-resolution real-time scenes.
- Only 1-level directional shadow mapping is implemented in v0.1; point lights do not cast omnidirectional cube shadows.
- Normal maps in `SoftRenderer3d` fall back to interpolated geometric normals when tangents are not present (hardware backends may sample full tangent-space normal maps).
- Morph targets, Draco/KTX2 compressed textures, IBL, SSAO, and Bloom are out of scope for v0.1.

## License

Apache-2.0. See [LICENSE](LICENSE).

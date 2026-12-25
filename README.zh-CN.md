# render3d

纯 Lin（`[pure]`）3D 场景图、程序化几何体、glTF 2.0 场景导入与 CPU 线性混合蒙皮（LBS）、扁平 Arena SAH BVH 射线拾取与滑动碰撞、**扫描线 `@NoGC` SIMD 软件光栅化器**（`SoftRenderer3d`，直出 `draw2d.SurfaceRgba`），以及 **`LWG3` WebGPU** 小端二进制命令流编码器。

零 FFI、零 `@Extern` / `@Link`，可无缝编译至 Native（x86_64 / ARM64）、`wasm32` 与 JS 目标。

## 全局数学与色彩约定

- **坐标系**：右手系，`+X` 向右，`+Y` 向上，`-Z` 向前。
- **矩阵布局**：列主序 `vecmath.Mat4`（`m[col * 4 + row]`），右乘 `proj * view * model * point`。
- **深度区间**：`SoftRenderer3d` / WebGPU（`LWG3`）/ Vulkan 使用 `PerspectiveZO`（`z ∈ [0, 1]`）与 `Frustum3.FromViewProjZO`；OpenGL 3.3 Core（`gfx-ffi`）使用 `Perspective`（`z ∈ [-1, 1]`）与 `Frustum3.FromViewProj`。
- **像素格式**：`RGBA8888` 打包 `U32`（`0xRRGGBBAA`，straight alpha，自顶向下行序）；`Texture3d.FromImage` 显式按字节打包 `image.Image.pixels`，禁止小端 `*U32` 强转。
- **三角形绕序**：正面逆时针 `CCW`，默认背面剔除。

## 快速开始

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

## 核心导出符号

- **错误与预算**：`Render3dErrorKind`, `Render3dError`, `Render3dLimits`
- **场景图**：`Scene3d`, `NodeId`, `Node3d`, `Transform3d`, `Camera3d`, `CameraProjection3d`, `OrbitControls`
- **资产与材质**：`Mesh3d`（`Box` / `Sphere` / `Plane` / `Cylinder` / `Torus` / `Grid` / `Axes`）, `Texture3d`, `Material3d`（`.Unlit` / `.BlinnPhong` / `.PbrLite`）, `Light3d`（`.Directional` / `.Point` / `.Hemisphere`）, `FogMode3d`, `Fog3d`
- **glTF 与蒙皮**：`FromGltfScene`, `ApplySkinningInto`
- **渲染队列**：`RenderList`, `DrawCall3d`（`PackFrameUniformsInto`, `PackObjectUniformInto`）
- **软件光栅**：`SoftRenderer3d`, `SoftRenderConfig`（紧致扫描线增量半空间边函数、裁剪旁路与提前背面/视口剔除、Top-Left 填充规则、Sutherland-Hodgman 近平面裁剪、Early-Z、透视校正插值、顶点插值方向光阴影、3x3 PCF、`@NoGC` 扁平标量着色核 + `FastInvSqrtF32` / `FastPowIntF32`、双线性采样）
- **BVH 拾取**：`Bvh3d`, `PickHit3d`（SAH 扁平 Arena BVH、Möller-Trumbore `Raycast`、`OverlapSphere`、`SlideSphere`、`SlideCapsule`）
- **WebGPU 二进制流**：`Lwg3Writer`, `Lwg3Header`, `ParseLwg3Header`, `ValidateLwg3Stream`（`"LWG3"` v1，操作码 `0x01`–`0x0A`）

## 本地验证

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Performance Baselines（性能基准：`0.1.0` → `0.1.1`）

实测环境：`lin bench 0.21.3` | `aarch64-macos`（`--samples 5 --warmup 50ms --time 200ms`）：

| 基准项 | 优化前 (`0.1.0`) | 优化后 (`0.1.1`) | 加速比 | 波动 | 分配 / 次 (`0.1.1`) | 说明 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchSoftRenderTexturedCube320x180` | `8.2 ms` | `2.0 ms` | **`4.10x`** | `±4.5%` | `9 B / 0` | 双线性纹理 Blinn-Phong 立方体，320x180 |
| `BenchSoftRenderSphereShadow320x180` | `24.8 ms` | `4.4 ms` | **`5.64x`** | `±0.0%` | `9 B / 0` | PBR-Lite 球体 + 地面 + 256x256 阴影贴图 |
| `BenchSoftRenderSphereShadow640x360` | `99.8 ms`（`0.1.1` 初版） | `17.4 ms` | **`5.74x`** | `±0.2%` | `0 B / 0` | PBR-Lite 球体 + 地面 + 512x512 阴影贴图（3x3 PCF） |
| `BenchBvhRaycast1000Rays` | `1.8 ms` | `1.8 ms` | `1.00x` | `±0.3%` | `297.0 KB / 2001` | 2k 三角形球体 BVH 上 1,000 条射线 |
| `BenchApplySkinning1000Verts` | `87.3 µs` | `86.7 µs` | `1.01x` | `±0.1%` | `0 B / 0` | 64 关节骨骼 1,000 顶点稳态蒙皮 |
| `BenchTransformVerticesSimd4096` | `21.1 µs` | `22.0 µs` | `0.96x` | `±0.6%` | `0 B / 0` | 4,096 顶点 SoA 裁剪空间变换 |

`0.1.1` 在稳态 `0 allocs/op` 下实现 **`4.10x`–`5.74x`** 软光栅提速：
- 预解包 `PreparedFrameLights`、`PreparedMaterial`、`PreparedShadowMatF32` 与可复用 `^DrawShaderCtx`（`soft_prep.lin`, `soft_ctx.lin`）。
- 裁剪旁路 + 在 `LoadClipVert` / `LoadShadowVert` 之前执行提前近平面/退化/背面/视口剔除（`soft_draw_mesh.lin`, `soft_raster.lin`, `soft_shadow.lin`）。
- `@NoGC` 按材质特化扫描线循环（`RasterizeSolidUnlitLoopNoGc`, `RasterizeBlinnDirLoopNoGc`, `RasterizePbrDirLoopNoGc`），将全部上下文标量提升到像素循环之外（`soft_raster_loops.lin`, `soft_raster_color.lin`）。
- 扁平标量 `@NoGC` 着色核：`FastInvSqrtF32`（`core.mem.BitCast` 两轮牛顿迭代，误差 `<1e-6`）、`FastPowIntF32`、纯 `F32` `WrapUvCoord`、顶点阶段正交阴影坐标插值及 `fixed` 原始指针读写深度/阴影/纹理缓冲（`soft_shade_dir.lin`）。
- `soft_opt_diff_test.lin` 对 240 个随机三角形与参考 `ShadeFragment` 对拍通过（`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left 零裂缝, Early-Z 深度一致）。

`Bvh3d.Raycast` 栈复用与 `SoftRenderer3d` 分带并行将作为 v0.2 优化方向。

## Known Limitations（已知限制）

- v0.1 软光栅采用单线程 CPU 执行，适合 320x180–960x540 预览与无头 CI 黄金图验证；大分辨率高帧率场景请切换 `LWG3` WebGPU 或 `gfx-ffi` OpenGL 3.3 Core 硬件后端。
- v0.1 仅支持 1 级方向光阴影贴图，点光源暂不投射全向立方体阴影。
- 当无预存切线时，`SoftRenderer3d` 中的法线贴图退化为几何插值法线（硬件后端可完整采样）。
- 暂不支持 Morph Targets、Draco/KTX2 压缩纹理、IBL、SSAO 与 Bloom。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

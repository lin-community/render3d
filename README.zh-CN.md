# render3d

[English](README.md) | 简体中文

纯 Lin（`[pure]`）3D 场景图、程序化几何体、glTF 2.0 场景导入与 CPU 线性混合蒙皮（LBS）、扁平 Arena SAH BVH 射线拾取与滑动碰撞、**扫描线 `@NoGC` SIMD 软件光栅化器**（`SoftRenderer3d`，直出 `draw2d.SurfaceRgba`），以及 **`LWG3` WebGPU** 小端二进制命令流编码器。

零 FFI、零 `@Extern` / `@Link`，可无缝编译至 Native（x86_64 / ARM64）、`wasm32` 与 JS 目标。

## 安装

```toml
[dependencies]
"lin-community/render3d" = "0.1.3"
```

要求 Lin `>=0.22.0`。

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
- **BVH 拾取**：`Bvh3d`, `PickHit3d`（SAH 扁平 Arena BVH，采用栈分配射线遍历消除逐射线堆分配；Möller-Trumbore `Raycast`、`OverlapSphere`、`SlideSphere`、`SlideCapsule`）
- **WebGPU 二进制流**：`Lwg3Writer`, `Lwg3Header`, `ParseLwg3Header`, `ValidateLwg3Stream`（`"LWG3"` v1，操作码 `0x01`–`0x0A`）

## 本地验证

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Performance Baselines（性能基准：`0.1.0` → `0.1.2`）

历史基线，实测环境：`lin bench 0.21.3` | `aarch64-macos`（`--samples 5 --warmup 50ms --time 200ms`），早于 `0.1.3` 栈分配 BVH 射线遍历优化。注：本次 `0.1.2` 基准在后台高负载下执行（`load avg 8.89–12.88`），括号内附 `0.1.1` 低负载参考值。

| 基准项 | 优化前 (`0.1.0`) | `0.1.2`（load `8.89–12.88`） | 较 `0.1.0` 加速比 | 波动 | 分配 / 次 (`0.1.2`) | 说明 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchSoftRenderTexturedCube320x180` | `8.2 ms` | `2.3 ms` | **`3.57x`** | `±3.7%` | `7 B / 0` | 双线性纹理 Blinn-Phong 立方体，320x180（`0.1.1` 低负载 `2.0 ms`） |
| `BenchSoftRenderSphereShadow320x180` | `24.8 ms` | `6.0 ms` | **`4.13x`** | `±5.4%` | `0 B / 0` | PBR-Lite 球体 + 地面 + 256x256 阴影贴图（`0.1.1` 低负载 `4.4 ms`） |
| `BenchSoftRenderSphereShadow640x360` | `99.8 ms`（`0.1.1` 初版） | `21.7 ms` | **`4.60x`** | `±3.3%` | `0 B / 0` | PBR-Lite 球体 + 地面 + 512x512 阴影贴图，3x3 PCF（`0.1.1` 低负载 `17.4 ms`） |
| `BenchSoftRenderSceneMultiLightFog640x360` | `82.8 ms`（拆分前） | `76.0 ms` | **`1.09x`** | `±7.4%` | `0 B / 0` | 1 方向光 + 2 点光 + 1 半球光 + 线性雾 + 512x512 PCF 阴影（归一化约 `60.9 ms`） |
| `BenchBvhRaycast1000Rays` | `1.8 ms` | `2.1 ms` | `0.86x` | `±3.3%` | `296.3 KB / 1996` | 2k 三角形球体 BVH 上 1,000 条射线 |
| `BenchApplySkinning1000Verts` | `87.3 µs` | `128.1 µs` | `0.68x` | `±3.6%` | `0 B / 0` | 64 关节骨骼 1,000 顶点稳态蒙皮（低负载 `86.5 µs`） |
| `BenchTransformVerticesSimd4096` | `21.1 µs` | `31.0 µs` | `0.68x` | `±2.0%` | `0 B / 0` | 4,096 顶点 SoA 裁剪空间变换（低负载 `23.0 µs`） |

`0.1.2` 在保留 `0.1.1` `fastMode 0/1/2` 扁平标量 `@NoGC` 快路径（`soft_raster_loops.lin` 字节不变）基础上，在 `0 allocs/op` 下消除真实多光源/半球光/雾效场景中的 `>64B` 值结构体 `LowerFieldExpr` 拷贝：
- 堆常驻可复用 `prepMatRef: ^PreparedMaterial` 与 `frameLightsRef: ^PreparedFrameLights`，于 `SoftRenderer3d.New()` 一次性分配并按帧/按 Draw Call 原地更新（`soft_prep_ref.lin`, `soft_ctx.lin`）。
- 可复用 `ctxF32: List[F32]`（`CF_COUNT = 63`）按 Draw Call 固定为 `*F32`（`soft_ctx_f32.lin`），供紧凑 16 参数 `@NoGC` `RawLoad` 着色核直接从 L1 读取常量，避免活跃浮点寄存器溢出（`soft_shade_hf_raw.lin`, `soft_shade_pt2_raw.lin`）。
- 扩展特化 `@NoGC` 紧致扫描线模式：`fastMode 4/5` = `1 方向光 + 可选半球光 + 可选雾效`（`soft_raster_hf.lin`），`fastMode 6/7` = `1 方向光 + 1..2 点光 + 可选半球光 + 可选雾效`（`soft_raster_pt2.lin`）；点光源按连续 9 浮点步幅 `CF_P0PX + pi * 9` 循环，并将 `math.Exp` 隔离至冷路径 `EvalExpFogF32`。
- `fastMode == 3` 通用回退路径（`soft_raster_general.lin`, `soft_shade_fast.lin`, `soft_shade_fast_api.lin`，经 `soft_raster_dispatch.lin` 分发）升级为 `@NoGC` `RasterizeGeneralLoopNoGc` + `ShadeGeneralFlat`，并通过 `fixed` 原始 `*F32`/`*Bool` 指针访问光源数组。
- `soft_opt_diff_test.lin` 与 `soft_opt_diff2_test.lin` 覆盖全部 `fastMode 1–7` 与 `3` 与参考 `ShadeFragment` 对拍通过（`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left 零裂缝, Early-Z 深度一致）。

后续更新已将 `Bvh3d.Raycast` 改为栈分配遍历以消除逐射线堆分配；`SoftRenderer3d` 分带并行将作为 v0.2 优化方向。

## Known Limitations（已知限制）

- v0.1 软光栅采用单线程 CPU 执行，适合 320x180–960x540 预览与无头 CI 黄金图验证；大分辨率高帧率场景请切换 `LWG3` WebGPU 或 `gfx-ffi` OpenGL 3.3 Core 硬件后端。
- v0.1 仅支持 1 级方向光阴影贴图，点光源暂不投射全向立方体阴影。
- 当无预存切线时，`SoftRenderer3d` 中的法线贴图退化为几何插值法线（硬件后端可完整采样）。
- 暂不支持 Morph Targets、Draco/KTX2 压缩纹理、IBL、SSAO 与 Bloom。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

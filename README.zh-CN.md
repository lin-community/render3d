# render3d

[English](README.md) | 简体中文

纯 Lin（`[pure]`）3D 场景图、程序化几何体、glTF 2.0 场景导入与 CPU 线性混合蒙皮（LBS）、扁平 Arena SAH BVH 射线拾取与滑动碰撞、**扫描线 `@NoGC` SIMD 软件光栅化器**（`SoftRenderer3d`，直出 `draw2d.SurfaceRgba`），以及 **`LWG3` WebGPU** 小端二进制命令流编码器。

零 FFI、零 `@Extern` / `@Link`，可无缝编译至 Native（x86_64 / ARM64）、`wasm32` 与 JS 目标。

## 安装

```toml
[dependencies]
"lin-community/render3d" = "0.2.0"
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
- **KTX2 容器解析（`0.2.0`，`src/ktx2.lin`）**：`ParseKtx2Header`、`ParseKtx2`、`ParseKtx2WithLimits`、`Ktx2LevelSlice`、`EncodeKtx2Container`、`InspectKtx2Format`（BC7/ETC2/ASTC/RGBA8/RGBA16F/BasisUniversal）、`Ktx2Supercompression` 与 Khronos Basic DFD 描述符校验（零 `unsafe`、零外部依赖）
- **帧耗时分析与 HUD（`0.2.0`，`src/profiler_hud.lin`）**：`FrameProfiler` 环形缓冲（`BeginFrame`/`RecordPass`/`RecordCounters`/`EndFrame`/`PushFrame`）、零分配 `ComputePercentilesInto`（P50 / P95 / P99.9 / 平均 FPS）、`HudSnapshot` 与 `FormatHudText`

## 本地验证

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
```

## Performance Baselines（性能基准：`0.1.3` → `0.1.4`）

在 Apple Silicon (`aarch64-macos`) 上使用官方 `Lin 0.22.0-rc.1`（`--opt speed --samples 5 --time 300ms`）单队列串行实测，对比 `0.1.3`（Before）与 `0.1.4`（After）：

| 基准项 | `0.1.3` 中位数 | `0.1.4` 中位数 | 加速比 | 波动 | 分配 / 次 | 说明 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BenchTransformVerticesSimd4096` | `16.3 µs` | **`1.9 µs`** | **`8.58×`** | `±0.1%` | `0 B / 0` | 4,096 顶点 SoA 裁剪空间变换（`2.16B verts/s`，2× 展开固定指针 `F32x4.Load`/`Store`；`clang -O3` C 参考：`0.47 µs`） |
| `BenchSoftRenderSphereShadow640x360` | `45.5 ms` | **`9.1 ms`** | **`5.00×`** | `±1.3%` | `0 B / 0` | PBR-Lite 球体 + 地面 + 512×512 3×3 PCF 阴影（纯 Lin CPU 达 `110 FPS`） |
| `BenchApplySkinning1000Verts` | `193.2 µs` | **`41.8 µs`** | **`4.62×`** | `±0.2%` | `0 B / 0` | 64 关节骨骼 1,000 顶点完整校验 + LBS 蒙皮（`F32x4` 列主序矩阵混合；无校验 `clang -O3` C 参考：`1.85 µs`） |
| `BenchSoftRenderSceneMultiLightFog640x360` | `57.9 ms` | **`13.7 ms`** | **`4.23×`** | `±0.6%` | `0 B / 0` | 1 方向光 + 2 点光 + 1 半球光 + 线性雾 + 512×512 3×3 PCF 阴影（纯 Lin CPU 达 `73 FPS`） |
| `BenchSoftRenderSphereShadow320x180` | `11.0 ms` | **`3.1 ms`** | **`3.55×`** | `±1.4%` | `0 B / 0` | PBR-Lite 球体 + 地面 + 256×256 阴影贴图（`323 FPS`） |
| `BenchSoftRenderTexturedCube320x180` | `3.6 ms` | **`1.2 ms`** | **`3.00×`** | `±4.6%` | `0 B / 0` | 双线性纹理 Blinn-Phong 立方体，320×180（`833 FPS`，4 像素宽 `F32x4` 扫描线 + 4 通道 SIMD 双线性滤波） |
| `BenchBvhRaycast1000Rays` | `232.9 µs` | **`188.3 µs`** | **`1.24×`** | `±2.3%` | `0 B / 0` | 2k 三角形球体 BVH 上 1,000 条射线（叶子连续三角形布局 + 从近到远 `@NoGC` 栈遍历） |

### `0.2.0` KTX2 与帧分析器基线（`Lin 0.22.0`，`aarch64-macos`）

实测命令：`lin bench --opt speed --time 100ms --samples 3 .`：

| 基准项 | 中位数 | 均值 | 吞吐率 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseKtx2HeaderOnly` | **`68.7 ns`** | `69.2 ns` | **`1.08 GB/s`** | **`0 B`** | **`0`** |
| `BenchParseKtx2Bc7WithDfd` | **`610.6 ns`** | `611.0 ns` | **`805.9 MB/s`** | `129 B` | `2` |
| `BenchProfilerPercentiles120Frames` | **`5.4 us`** | `5.4 us` | — | **`0 B`** | **`0`** |

`0.1.4` 将几何变换、骨骼蒙皮、BVH 射线拾取与软件光栅核心全面升级至 4 像素宽 `core.simd.F32x4`（x86_64 下同步支持 `F32x8` AVX2），全程 `0 B / 0 allocs/op`：
- **精确 Top-Left 水平 Span 裁剪 + 4 像素宽 `F32x4` 扫描线着色器**（`soft_simd_span.lin`, `soft_simd_pt2.lin`, `soft_raster_loops.lin`, `soft_raster_blinn_dir.lin`, `soft_raster_pbr_dir.lin`, `soft_raster_pt2.lin`, `soft_raster_pbr_pt2.lin`, `soft_raster_hf.lin`）：逐行代数求解精确 `[xStart, xEnd]` 跨度（零空像素扫描、与 Top-Left 填充规则逐像素一致），按 4 像素 `F32x4` 步进线性化透视属性，内置 4 像素 Early-Z 跳过、硬件 `F32x4.Sqrt()` 法线/视线/半程归一化、4 路二进制快速幂 Blinn 高光、4 路 Cook-Torrance PBR（GGX/Smith/Schlick）、4 路点光源/半球光/雾效、跨架构 NaN 安全截断（`lo.Max(hi.Min(v))`）以及 4 通道 `F32x4` 双线性纹理采样。
- **4 路 SIMD 阴影贴图光栅化与深度缓冲清零**（`soft_shadow.lin`, `simd_dispatch_other.lin`, `simd_dispatch_x64.lin`）：`@NoGC` 精确 Span `F32x4.Min` 阴影深度写入、4× 展开固定指针 `ClearF32BufferSimd` 以及 2× 展开固定指针 `TransformVerticesSoaSimd`。
- **SIMD 线性混合蒙皮**（`skinning.lin`, `gltf_import.lin`）：单次固定原始指针 + 4 路 `F32x4` 有限值预校验 + `F32x4` 列主序关节矩阵变换（复用 `c0..c2` 同步完成位置与法线混合）。
- **紧凑叶子连续内存 + 从近到远 BVH 射线拾取**（`bvh.lin`, `bvh_build.lin`, `bvh_geom.lin`）：构建期将三角形重排为紧凑 72 字节 `BvhTriGeom` + `BvhTriMeta` 数组，射线遍历采用 `@NoGC` 从近到远栈分配、`stackDist` 提前子树剔除与延迟除法 Möller-Trumbore 相交（零逐射线堆分配）。
- `soft_opt_diff_test.lin` 与 `soft_opt_diff2_test.lin` 覆盖全部 `fastMode 1–7` 与 `3` 与参考 `ShadeFragment` 对拍通过（`max |ΔRGB| <= 2`, `PSNR >= 45 dB`, Top-Left 零裂缝, Early-Z 深度一致）。

## Known Limitations（已知限制）

- v0.1 软光栅采用单线程 CPU 执行，适合 320x180–960x540 预览与无头 CI 黄金图验证；大分辨率高帧率场景请切换 `LWG3` WebGPU 或 `gfx-ffi` OpenGL 3.3 Core 硬件后端。
- v0.1 仅支持 1 级方向光阴影贴图，点光源暂不投射全向立方体阴影。
- 当无预存切线时，`SoftRenderer3d` 中的法线贴图退化为几何插值法线（硬件后端可完整采样）。
- 暂不支持 Morph Targets、GPU 块压缩纹理解码（`0.2.0` 解析 KTX2 容器头、DFD 与 mip 索引，不含 BasisLZ/BC7/ETC2/ASTC 像素转码）、Draco、IBL、SSAO 与 Bloom。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

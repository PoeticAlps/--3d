# 🏯 重生·圆明园 — AI数字文化遗产3D重建

> 2026第19届全国3D大赛 · 方案C：数字文化遗产3D重生

---

## 📋 参赛信息

| 项目 | 内容 |
|------|------|
| **比赛** | 2026第19届全国3D数字化创新设计大赛 |
| **方案** | 方案C：数字文化遗产3D重建 |
| **主题** | 重生·圆明园 — AI数字文化遗产3D重建 |
| **报名截止** | 2026年6月30日 |
| **作品提交** | 2026年7月20日 |
| **报名平台** | 微信小程序「3D大赛」/ https://ds.3ddl.net |

---

## 🎨 项目简介

圆明园，始建于康熙四十六年（1707年），由圆明园、长春园、绮春园三园组成，占地5200余亩，是清代大型皇家园林，被誉为"万园之园"。1860年遭英法联军焚毁后，仅余残垣断壁。

本项目以**AI辅助3D重建**为核心技术手段，通过历史文献研究、古画参考、AI图像生成与3D建模相结合的方式，对圆明园6大核心景区进行数字复原（其中方壶胜境、大水法、海晏堂三处为考据级精细复原），并以**Web端实时3D交互展示**的形式，让观者身临其境感受这座"万园之园"的辉煌盛景。

---

## 🖥️ 三个展示入口

本仓库提供**三套入口**，页面主题一致、定位互补：

| 入口 | 定位 | 说明 |
|------|------|------|
| **v4/index.html** | 🌟 **旗舰版（主线）** | 6 大景区 + 3 个考据级精细复原 GLB + AI 导游「小桂」跨景区问答 + 白天/黄昏氛围模式；Three.js r180，需 WebGL2，不支持时自动降级到 v3 并保留深链景区 |
| **v3/index.html** | 🏞️ **经典轻量版** | WebGL1 兼容的纯程序化场景（全景、九州清晏、大水法、方壶胜境、正大光明），零模型依赖、零外部网络请求，单文件即可打开 |
| **圆明园.html**（根目录） | 🏛️ **实景模型版** | 程序化重建的景区环境 + 加载真实扫描级四合院实体 GLB 模型（`v3/models/chinese_courtyard_optimized.glb`），通过 GLTFLoader + MeshoptDecoder 本地解码加载 |

根目录 `index.html` 是跳转页，3 秒后自动进入 **v4/index.html**。

三版均使用本地 Three.js 运行时 + 内联 OrbitControls 实现，无 CDN 依赖，可离线运行。

### 🔗 v4 深链参数

| 参数 | 取值 | 说明 |
|------|------|------|
| `scene` | `overview` / `jiuzhou` / `fangpu` / `zhengda` / `dashuifa` / `haiyantang` | 直达指定景区 |
| `fine` | `1` | 直达景区并自动开启精细复原模式（方壶胜境 / 大水法 / 海晏堂） |
| `tour` | `1` | 印象片模式：跳过开场与飞行动画，直接落位并渲染单帧 |

示例：`v4/index.html?scene=haiyantang&fine=1`

### 🏯 v4 精细复原模型（考据级 GLB）

| 景区 | 文件 | 体积 | 说明 |
|------|------|------|------|
| 方壶胜境 | `v4/models/fangpu_high.glb` | 8.7 MB | 逐构件考据建模（须弥座/斗拱/瓦垄/栏杆），琼华楼构件 127 处 |
| 大水法 | `v4/models/dashuifa_high.glb` | 931 KB | 喷泉群与西洋楼立面精细复原 |
| 海晏堂 | `v4/models/haiyantang_high.glb` | 1.2 MB | 十二兽首喷泉与蓄水楼精细复原 |

> 三个精细模型由 `v4/blender/` 下的 bpy 脚本程序化生成，共 4,236 行脚本、含 484 处考据注释。

---

## 🌐 在线访问（GitHub Pages）

仓库已启用 GitHub Pages，访问地址：

```
https://poeticalps.github.io/--3d/
```

| 页面 | URL |
|------|-----|
| 旗舰版 v4 | `https://poeticalps.github.io/--3d/v4/index.html` |
| 经典版 v3 | `https://poeticalps.github.io/--3d/v3/index.html` |
| 实景模型版 | `https://poeticalps.github.io/--3d/圆明园.html` |

> 注：Pages 首页即仓库根目录的 `index.html` 跳转页，3 秒后自动进入 v4；也可直接访问上述具体 URL。

---

## 🗜️ 模型优化（98MB → 10.3MB）

`v3/models/chinese_courtyard_optimized.glb` 由原版 `chinese_courtyard.glb`（Sketchfab 导出）经 [gltf-transform](https://gltf-transform.dev/) 优化而来：

| 指标 | 原版 | 优化版 |
|------|------|--------|
| **文件体积** | 98 MB（102,934,464 字节） | **10.3 MB**（10,331,484 字节，↓ 90%） |
| **几何数据** | f32 全精度，最多 9 套 UV 坐标（大量未使用） | Meshopt 压缩（`EXT_meshopt_compression`）+ 顶点量化（`KHR_mesh_quantization`），未使用 UV 通道已清除 |
| **纹理** | JPEG/PNG 混合，≤1024×1024 | 43 张全部转为 WebP（`EXT_texture_webp`），**分辨率保持不变** |
| **材质** | PBR + `KHR_materials_specular` | 保持不变（未做调色板合并） |

优化命令：

```bash
npx @gltf-transform/cli optimize v3/models/chinese_courtyard.glb \
  v3/models/chinese_courtyard_optimized.glb \
  --compress meshopt --texture-compress webp \
  --texture-size 2048 --palette false --simplify false
```

- `--simplify false`：不做网格简化，保留全部几何细节
- 运行时解码依赖本地 `MeshoptDecoder.js`（主线程 WASM 解码，约 1.6s，无 Worker 依赖）
- 已通过浏览器实测：模型正常渲染、纹理无丢失发黑、交互正常

---

## ✨ 功能特性

### 🏞️ 六大核心景区（v4 旗舰版）

| 景区 | 说明 | 特色 |
|------|------|------|
| **圆明三园 · 全景** | 三园总览 | 整体水系、地势与云雾氛围 |
| **九州清晏** | 后湖核心，九岛环水，象征华夏九州 | 黄琉璃瓦主殿、九岛桥梁系统 |
| **大水法** | 西洋楼核心，巴洛克+洛可可风格 | 三拱门+十二生肖铜首喷泉群；精细复原 GLB |
| **方壶胜境** | 仿神仙仙境，水上楼阁 | 七层宝塔、九座桥梁、假山群；精细复原 GLB |
| **正大光明** | 圆明园正殿，朝政举行地 | 重檐庑殿顶、华表、石狮 |
| **海晏堂** | 十二生肖水力钟西洋楼 | 兽首按时报时、蓄水楼；精细复原 GLB |

### 🧑‍🏫 v4 旗舰版新增能力

- **AI 导游「小桂」** — 6 景区讲解词 + 考据问答（跨景区全局检索，命中时标注出处景区），支持语音朗读
- **🌗 氛围模式** — 白天 / 黄昏一键切换，太阳高度角、色温、雾色、曝光、水面反射全链联动
- **🏯 精细复原模式** — 考据级 GLB 与意向版场景随时切换（未启用精细模式时释放 GPU 资源）
- **🔗 深链直达** — `?scene=` / `?fine=1` / `?tour=1`，可分享到具体景区与精细形态
- **🎞️ 印象片模式** — `?tour=1` 跳过开场动画，直接落位并渲染单帧，便于录屏

### 🎮 交互体验
- 🖱️ **鼠标左键旋转** — 360°全景浏览
- 🔄 **滚轮缩放** — 远近细节切换
- 🖐️ **右键平移** — 自由视角探索
- ✈️ **飞行动画** — 景区切换平滑过渡（easeInOutCubic缓动）
- 📊 **数字滚动** — 景区数据动态展示
- 🏷️ **详情面板** — 点击景区查看历史介绍与标签

### 🌤️ 视觉效果
- **自定义天空穹顶** — GLSL着色器渐变天空（深蓝→蓝灰→地平线白灰）
- **体积云层** — 半透明球体模拟积云（15组云团散布）
- **ACES色调映射** — 电影级色彩表现
- **PCFSoft阴影** — 柔和自然的光影效果
- **四光源系统** — 环境光+半球光+主光源+补光+背光
- **固定屋顶颜色** — 按历史等级严格区分（黄色/绿色/灰色/红色/蓝色/黑色）

### 🏗️ 程序化建筑建模
- **歇山顶** — 完整八面屋顶+山花+屋脊+脊兽
- **庑殿顶** — 四坡攒尖+正脊+垂脊
- **攒尖顶** — 宝塔顶部结构
- **桥/廊/亭** — 程序化生成辅助建筑
- **植被系统** — 8种树木类型+多层叶簇+花圃+荷花

---

## 📊 技术栈

| 模块 | 技术 | 说明 |
|------|------|------|
| **Web 3D渲染** | Three.js (r160, 内联OrbitControls) | 浏览器端实时渲染，无外部依赖 |
| **模型加载** | GLTFLoader + MeshoptDecoder | 实景 GLB 模型本地解码加载 |
| **模型优化** | gltf-transform CLI | Meshopt 几何压缩 + WebP 纹理压缩（98MB→10.3MB） |
| **3D建模** | Blender + Python | Cycles渲染引擎，程序化场景构建 |
| **AI图像转3D** | TripoSR / Meshy API | 图片驱动的3D模型生成 |
| **AI纹理生成** | Stable Diffusion | 建筑材质与纹理辅助生成 |
| **着色器** | GLSL (自定义) | 天空穹顶渐变效果 |
| **色彩管理** | AgX (ACES替代) | Blender端自然色彩转换 |
| **降噪** | OpenImageDenoise | 双重降噪（渲染时+后期） |
| **模型格式** | GLB/GLTF | Web端高效3D模型格式 |

---

## 📁 项目结构

```
yuanmingyuan-3d/
├── index.html                   # 🏠 跳转页（3 秒后自动进入 v4/index.html）
├── v4/                          # 🌟 旗舰版（当前主线）
│   ├── index.html               # v4 入口（6 景区 + 精细 GLB + AI 导游 + 氛围模式）
│   ├── lib/                     # Three.js r180 打包运行时（three180.js + addons）
│   ├── three.min.js             # Three.js 运行时（v4 版）
│   ├── models/
│   │   ├── fangpu_high.glb      # 方壶胜境 考据级精细模型（8.7MB）
│   │   ├── dashuifa_high.glb    # 大水法 考据级精细模型（931KB）
│   │   └── haiyantang_high.glb  # 海晏堂 考据级精细模型（1.2MB）
│   ├── blender/                 # 三个精细模型建模脚本（bpy，4,236 行含考据注释）
│   └── reference/               # 《四十景图咏》等参考图
├── 圆明园.html                 # 🏛️ 实景模型版入口（程序化景区 + 实体四合院GLB）
├── three.min.js                # Three.js r160 运行时（根目录版）
├── GLTFLoader.js               # GLTF 加载器（根目录版）
├── MeshoptDecoder.js           # Meshopt 解码器（WASM, 主线程）
├── logo.svg / ico.jpg / compass.svg  # 品牌素材
├── v3/
│   ├── index.html              # 🏞️ 经典轻量版入口（WebGL1 兼容，5 景区）
│   ├── three.min.js            # Three.js 运行时（v3版）
│   ├── logo.svg / ico.jpg / compass.svg / UI_DESIGN_PLAN.md
│   └── models/
│       ├── chinese_courtyard_optimized.glb  # 🌟 优化后实体模型（10.3MB）
│       └── chinese_courtyard.glb            # 原版模型（98MB，仅在git历史中保留）
├── models/                     # 历史参考图片（圆明园四十景图等，6.3MB）
├── docs/                       # 项目文档（进度/工作流/UI设计方案/参赛说明书/视频等）
├── scripts/                    # Blender 场景构建与渲染脚本
│   ├── build_scene.py          # 场景构建
│   ├── build_scene_ultra.py    # 完整场景超级建模
│   ├── create_yuanmingyuan.py  # 基础场景创建
│   └── export_glb.py / render_quality_upgrade.py ...
├── src/                        # 源码（blender脚本/AI重建/前端/后端）
├── 创作过程文档.docx / .pdf     # 创作过程文档
└── README.md                   # 📖 本文件
```

---

## 🚀 使用方法

### 方式一：旗舰版 v4（推荐，需本地服务器）

v4 需要通过 HTTP 加载精细 GLB 模型（浏览器对 `file://` 协议下的模型加载有限制）：

```bash
# 在仓库根目录启动本地服务器
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080/v4/index.html
# 深链示例：http://localhost:8080/v4/index.html?scene=haiyantang&fine=1
```

### 方式二：经典轻量版 v3（可直接打开）

```bash
# v3/index.html 零模型依赖，直接双击打开即可
open v3/index.html
```

### 方式三：实景模型版（需本地服务器）

`圆明园.html` 需要通过 HTTP 加载 GLB 模型（浏览器对 `file://` 协议下的模型加载有限制）：

```bash
# 在仓库根目录启动本地服务器
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080/圆明园.html
```

### 方式四：Blender场景构建

```bash
# 在Blender中运行场景构建脚本
blender --background --python scripts/build_scene.py
```

### 操作指南

| 操作 | 效果 |
|------|------|
| 🖱️ 鼠标左键拖动 | 旋转视角 |
| 🔄 滚轮 | 缩放远近 |
| 🖐️ 鼠标右键拖动 | 平移视角 |
| 📍 点击景区按钮 | 切换景区（带飞行动画） |
| 📖 点击详情面板 | 查看景区历史介绍 |
| 🖼️ 点击顶部Logo | 查看高清大图 |

---

## 🔧 自定义配置

### 调整场景参数

在 `v3/index.html` 中修改配置：

```javascript
// 修改相机初始位置
camera.position.set(80, 55, 80);

// 修改场景雾效
scene.fog = new THREE.Fog(0x9bb8cc, 60, 280);

// 修改色调映射曝光
renderer.toneMappingExposure = 1.35;
```

v4 旗舰版的同名参数集中在 `v4/index.html` 的 `SCENES` / `FINE_DEF` / `GUIDE_DATA` 三个配置对象中。

### 添加新景区

在 `SCENES` 配置对象中添加（以 v3 为例）：

```javascript
SCENES['newScene'] = {
  cam: [x, y, z],       // 相机位置
  look: [x, y, z],       // 注视点
  title: '景区名称',
  year: '历史年代',
  desc: '景区描述',
  tags: ['标签1', '标签2'],
  stats: { buildings: '100', area: '20', docs: '500', models: '100', extra: null }
};
```

---

## 📝 设计说明（200字以内）

作品以"重生·圆明园"为主题，用AI辅助3D重建圆明园全景、九州清晏、大水法、方壶胜境、正大光明、海晏堂六大景区数字复原。TripoSR/Meshy图片转3D，Blender完成组装与考据建模，Three.js r180实现Web端交互。含歇山顶、庑殿顶古建结构、GLSL天空穹顶着色器、植被水体假山系统，以及AI导游问答与昼夜氛围切换。以数字化重现"万园之园"，探索AI在文化遗产传承中的创新应用。

---

## ⚠️ AIGC使用声明

本作品在以下环节使用了AIGC技术：
1. **图片转3D模型** — TripoSR / Meshy API
2. **建筑纹理生成** — Stable Diffusion
3. **代码辅助开发** — 大语言模型（Three.js/Python代码生成）
4. **历史文献整理** — 大语言模型辅助归纳

**人机参与比例：** 人工创意与构架 65%，AI辅助生成 35%

---

## 📚 参考资料

- 《圆明园四十景图》— 乾隆九年(1744年)宫廷画师唐岱、沈源绘制
- 清华大学数字圆明园项目 — 郭黛姮教授团队
- 《圆明园的故事》— 刘阳著，故宫出版社
- 《远逝的辉煌》— 郭黛姮编

---

## 👥 作者信息

- **作者**：[待填写]
- **学校**：[待填写]
- **指导教师**：[待填写]

---

*重生·圆明园 · AI数字文化遗产3D重建 · 2026全国3D大赛参赛作品*

## 📦 作品物料

- 📄 [参赛作品说明书](docs/参赛作品说明书.md) — 作品概述 / 考据依据 / 技术路线 / AI 辅助工作流
- 🎬 [漫游印象片](docs/video/圆明园漫游印象.mp4) — 全景 → 方壶胜境 → 大水法 → 海晏堂(15 秒)
- 🧾 建模脚本(工作量证明):[方壶胜境](v4/blender/fanghu_build.py) · [大水法](v4/blender/dashuifa_build.py) · [海晏堂](v4/blender/haiyantang_build.py) — 共 4,236 行脚本,含 484 处考据注释
- 🖼 参考图:《圆明园四十景图咏》绢画([v4/reference/](v4/reference/))

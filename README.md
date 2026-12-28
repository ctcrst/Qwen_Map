# 中国三维地形 · Qwen_Map

基于 SRTM 高程数据的交互式 3D 中国地形图：青藏高原、喜马拉雅、昆仑山与东部平原的海拔落差以立体模型呈现，可旋转、缩放、搜索地名、测量、剖面分析，并按海拔分级着色。

> **全部由 Qwen4-35B-A3B 本地大模型生成**（在本地运行的开源模型上完成，未调用云端 API）。

## ▶ 在线试玩

👉 **[直接打开，在浏览器里玩：https://ctcrst.github.io/Qwen_Map/china-3d-terrain.html](https://ctcrst.github.io/Qwen_Map/china-3d-terrain.html)**

无需下载、无需安装，点开即用（由 GitHub Pages 托管）。

![斜视：青藏高原与喜马拉雅山脉明显隆起，东部平原低平](screenshots/china-3d-terrain-tilt.png)

*斜视 · 垂直夸大 25×（非真实比例，为让数公里高的山脉在数千公里的平面上可见）*

![俯视：等距圆柱投影下的中国全境与周边地区](screenshots/china-3d-terrain-top.png)

*俯视 · 0–8000 m 海拔分级着色*

## 功能一览

| 功能 | 说明 |
|---|---|
| 🖱️ 自由操作 | 右键旋转、滚轮/双指缩放、左键平移、双击缩放到点、点按拾取坐标/海拔/区划 |
| 🔍 地名搜索 | 输入地名（如「拉萨」）即可飞往该点 |
| 🎛️ 垂直缩放 | 1×–25× 调节地形夸张程度 |
| 💡 灯光控制 | 方位与高度滑块，改变山坡明暗与阴影 |
| 🗂️ 图层开关 | 省名、湖泊、城市、河流、山脉、自动旋转、经纬网 |
| 📐 视角与工具 | 俯视 / 斜视 / 高程剖面 / 测量距离 / 存图导出 |
| ⌨️ 快捷键 | 方向键平移 · `+`/`−` 缩放 · `1` 俯视 · `2` 斜视 · `R` 复位 · `Esc` 关闭 |

## 数据来源与技术

- 地形数据：**SRTM 30 m**（AWS Terrarium）
- 行政区划：**DataV.GeoAtlas**
- 湖泊 / 城市 / 河流：**Natural Earth**
- 投影：等距圆柱投影
- 技术：Three.js r128，单文件、离线可用（地形高程数据已内嵌）

## 本地运行

`china-3d-terrain.html` 是自包含的单文件，无需构建或安装依赖：

```bash
# 直接用浏览器打开
open china-3d-terrain.html
```

也可以通过任意静态服务器托管，例如：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/china-3d-terrain.html
```

> 注：仓库中的 `china-3d-terrain.html` 与原始文件 `中国三维地形.html` 字节完全一致（仅为便于 GitHub Pages 访问而改用英文文件名）。

## 文件结构

```text
.
├── china-3d-terrain.html    # 完整应用（单文件）
├── README.md
├── LICENSE                  # MIT
└── screenshots/
    ├── china-3d-terrain-tilt.png   # 斜视截图
    └── china-3d-terrain-top.png    # 俯视截图
```

## 许可

本项目采用 [MIT License](LICENSE) 发布：可自由用于任何场景（包括商业用途），包括复制、修改、分发与再授权，唯一要求是保留原作者署名与许可声明。

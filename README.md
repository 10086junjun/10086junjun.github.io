# Grand Luxury Tree v17.6.5（依赖本地化版）

单文件 Three.js + MediaPipe 手势控制圣诞树，**零外网依赖**版本。

## 与上游的差异

上游 `Hwescon/christmas-tree-v17.6` 运行时从 jsdelivr / storage.googleapis.com / fonts.googleapis.com
拉取 four 类资源，国内网络下会卡在 `SYSTEM INITIALIZING`。本仓库把这些资源全部内置：

| 资源 | 上游地址 | 本仓库位置 |
| --- | --- | --- |
| three.js 0.160.0 + addons | cdn.jsdelivr.net | `vendor/three/` |
| @mediapipe/tasks-vision 0.10.3 | cdn.jsdelivr.net | `vendor/mediapipe/tasks-vision.mjs` |
| MediaPipe wasm（SIMD + 非 SIMD） | cdn.jsdelivr.net | `vendor/mediapipe/wasm/` |
| hand_landmarker 手势模型 | storage.googleapis.com | `vendor/models/hand_landmarker.task` |
| Google Fonts（5 族 104 分片） | fonts.googleapis.com | `vendor/fonts/` |

业务逻辑、UI、粒子参数**未做任何改动**，仅替换 4 处资源地址（字体 @import、importmap、wasm 根路径、模型路径）。

## 运行

摄像头要求安全上下文，`file://` 打开不给摄像头，必须走 http：

```bash
python -m http.server 8124 --bind 127.0.0.1
# 打开 http://127.0.0.1:8124/index.html
```

## 操作

- 手势：张开手掌=散开，握拳=聚合，捏合=抓照片（距离 20–30 cm，手倾斜约 45°）
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转
- 移动端：底部五键工具条，单指拖动旋转，双指捏合缩放

## 体积

首屏约 18 MB（wasm 8.7 + 模型 7.8 + three 1.3 + esm 0.9），资源由 GitHub Pages CDN 提供，
浏览器缓存后再次访问为 0 请求。

## 首屏优化（本地改动，非上游）

上游页面在初始化时无条件加载 MediaPipe（wasm 8.7 MB + 手势模型 7.8 MB），
访客只为看树也要先下 18 MB。本版本改为**按需加载**：

1. 初始化只调用 `initGestureEntry()`，显示"点『镜头』开启手势"，不发起任何手势相关请求；
2. 手势库 `@mediapipe/tasks-vision` 由静态 `import` 改为 `await import()` 动态导入（再省 879 KB）；
3. 点「镜头」或「重试」触发 `bootGesture()`，此时才拉 wasm + 模型并启动摄像头；
4. 其余逻辑（粒子、bloom、照片、音乐、手势识别本身）未改动。

**效果**：首屏从约 18 MB 降到约 **1.37 MB**（index.html + three.js + 9 个 addon），
4G 下 3–5 秒出画面；手势功能完整保留。

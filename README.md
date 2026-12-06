# 心形时钟 · Heart Clock

**🔗 在线演示 Live demo → <https://iamsad3508.github.io/heart-clock/>**

一个用红心拼成的数字时钟：纯 Canvas、零依赖、单个 HTML 文件。背景会跟着真实时间自动在**白昼/夜晚**之间平滑切换。

A heart-shaped dot-matrix clock. Plain Canvas, no dependencies, one HTML file. The background fades automatically between **light and dark** according to local time.

<p align="center">
  <img src="screenshots/demo.gif" width="720" alt="心形时钟动画演示 / heart clock demo">
</p>

| 白天 Day | 夜晚 Night |
|---|---|
| ![day](screenshots/day.png) | ![night](screenshots/night.png) |

## 特性 / Features

- 4×7 心形点阵显示 `HH:MM:SS`，冒号也是心
- 秒数变化时，落位的心会飘散开来，被风吹着慢慢下落（每颗心大小、旋转都不同）
- **昼夜主题**：07:00–18:00 白底，其余时间深色底，两端各留 1 小时渐变，不会硬切
- 背景空心心形矩阵、星光、红心辉光都会跟着主题一起过渡
- 高度自适应：按窗口宽高分别二分求最大尺寸，手机/桌面都铺满
- 无构建、无框架、无网络请求，双击 `index.html` 就能跑

## 用法 / Usage

把 `index.html` 丢到任意静态服务器即可：

```nginx
server {
    server_name your.domain;
    root /var/www/heart-clock;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

也可以直接本地打开 `file:///path/to/index.html`。

## 配置 / Configuration

时间规则在文件顶部 `THEME`：

```js
const THEME = {
  dayStart: 7,    // 白天开始（本地时间，07:00）
  dayEnd:   18,   // 夜晚开始（18:00）
  fade:     1,    // 天亮/天黑各用多少小时平滑过渡
};
```

配色在 `PAL` 里，每个颜色给出「夜」「日」两端，运行时按白昼程度插值：

```js
bg / hollow / stroke / star / glow / edge
```

尺寸占比（默认 70%）：

```js
const MAX_WIDTH_RATIO  = 0.70;
const MAX_HEIGHT_RATIO = 0.70;
```

## 预览指定主题 / Force a theme

不想等到白天才能看白底，可用 URL 参数强制：

- `index.html?theme=day` — 白底
- `index.html?theme=night` — 深色底

## 实现要点 / How it works

- `daylightAt()` 把本地时间映射成 0–1 的白昼程度，`smooth()` 做平滑过渡；`syncTheme()` 每帧检查，只有变化超过阈值才更新 CSS 变量和爱心精灵，避免每帧重绘开销
- 心形精灵（空心/实心）在离屏 canvas 上预渲染，绘制时只做 `drawImage` 缩放
- 飘散的粒子在出生时固定尺寸系数（`sizeMul`），不会每帧重新随机——否则会形成每秒 60 次的大小闪烁
- `clearRect` 留透明，底色由 `--bg` CSS 变量提供，主题切换时不会闪黑

## 许可证 / License

MIT © 2026 iamsad3508。

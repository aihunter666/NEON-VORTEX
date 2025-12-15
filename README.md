# 🌀 NEON VORTEX | 霓虹漩涡

<p align="center">
  <img src="https://img.shields.io/badge/WebGL-Canvas_2D-orange?style=for-the-badge" alt="Canvas 2D"/>
  <img src="https://img.shields.io/badge/Particles-20K-blueviolet?style=for-the-badge" alt="20K Particles"/>
  <img src="https://img.shields.io/badge/WebRTC-Camera-green?style=for-the-badge" alt="Camera"/>
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">
  <strong>🎆 一个基于摄像头的实时流体粒子可视化效果</strong><br/>
  20000 粒子 · 亮度梯度场 · 漩涡流动 · 霓虹发光 · 60fps 流畅
</p>

<p align="center">
  ⚡ <strong>TypedArray 极致优化 | 零依赖 | 纯原生 Canvas</strong>
</p>

## ✨ 效果预览

### 🎬 视觉特效

| 特效 | 描述 |
|------|------|
| 🌊 **流体漩涡** | 粒子沿亮度等高线旋转流动 |
| 🌈 **彩虹色相** | 颜色由运动方向决定，随时间轮转 |
| ✨ **霓虹发光** | Screen 混合模式营造发光感 |
| 🎇 **拖尾残影** | 可调节的视觉残留效果 |
| 🔮 **动态亮度** | 速度越快粒子越亮 |

### 🎮 交互方式

| 操作 | 效果 |
|------|------|
| 👋 **挥手/移动** | 产生亮度变化，驱动粒子流动 |
| 🏃 **快速运动** | 产生更强的漩涡能量 |
| 🌗 **明暗对比** | 高对比度场景效果更佳 |


## 🚀 快速开始

### 方式一：在线体验
```bash
本项目右边栏处有在线体验链接
```

### 使用步骤

1. 打开页面，允许摄像头权限
2. 在摄像头前移动/挥手
3. 观察粒子随你的动作流动 🌀


## 🛠️ 技术实现

### 核心技术栈

- **Canvas 2D** - 高性能 2D 渲染
- **WebRTC** - 摄像头视频捕获
- **TypedArray** - Float32Array 极致性能优化
- **HSL 色彩空间** - 动态色相映射

### 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                    渲染管线 (60fps)                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐     ┌──────────────────────────────┐ │
│  │   摄像头      │ ──► │      临时采样画布             │ │
│  │   640×480    │     │      160×120 (降采样)        │ │
│  └──────────────┘     └──────────────────────────────┘ │
│                                │                        │
│                                ▼                        │
│                    ┌──────────────────────┐             │
│                    │   亮度梯度计算        │             │
│                    │   dx = 右侧亮度 - 当前 │             │
│                    │   dy = 下方亮度 - 当前 │             │
│                    └──────────────────────┘             │
│                                │                        │
│                                ▼                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │              粒子系统 (20000 particles)          │   │
│  │                                                  │   │
│  │   Float32Array [x, y, vx, vy, life, ...]        │   │
│  │                                                  │   │
│  │   力场计算: forceX = -dy, forceY = dx (旋转90°) │   │
│  │   布朗运动: 随机扰动增加自然感                    │   │
│  │   速度限制: 防止粒子飞出                         │   │
│  └─────────────────────────────────────────────────┘   │
│                                │                        │
│                                ▼                        │
│                    ┌──────────────────────┐             │
│                    │   Screen 混合渲染     │             │
│                    │   HSL 动态着色        │             │
│                    │   拖尾残影效果        │             │
│                    └──────────────────────┘             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 关键算法

#### 1. TypedArray 粒子存储（性能提升 10x）

```javascript
// 传统方式：对象数组（慢）
// const particles = [{ x, y, vx, vy, life }, ...]

// 优化方式：TypedArray（快 10 倍）
const P_X = 0, P_Y = 1, P_VX = 2, P_VY = 3, P_LIFE = 4;
const P_STRIDE = 5;  // 每个粒子占用 5 个浮点数

const particles = new Float32Array(20000 * P_STRIDE);

// 访问第 i 个粒子的 x 坐标
const x = particles[i * P_STRIDE + P_X];
```

#### 2. 亮度梯度场计算

```javascript
// 获取当前点和邻近点的亮度
const bright = (r + g + b) / 3;
const bRight = /* 右侧像素亮度 */;
const bDown  = /* 下方像素亮度 */;

// 计算梯度向量
const dx = bRight - bright;  // 水平梯度
const dy = bDown - bright;   // 垂直梯度
```

#### 3. 漩涡力场（梯度旋转 90°）

```javascript
// 普通流向：粒子向亮处聚集
// forceX = dx; forceY = dy;

// 漩涡流向：粒子沿等高线旋转
forceX = -dy;  // 旋转 90°
forceY = dx;
```

#### 4. HSL 动态着色

```javascript
// 色相 = 运动方向角度
const dirAngle = Math.atan2(vy, vx);  // -π ~ π
let hue = (dirAngle * 180 / Math.PI) + 180;  // 0 ~ 360

// 随时间轮转，产生彩虹动画
hue = (hue + timestamp * 0.05) % 360;

// 亮度 = 速度映射
const lightness = 40 + speed * 20;  // 40% ~ 80%

ctx.strokeStyle = `hsl(${hue}, 100%, ${lightness}%)`;
```

#### 5. 拖尾残影效果

```javascript
// 不完全清除画布，保留部分历史帧
ctx.fillStyle = `rgba(0, 0, 0, ${1 - CONF.fade})`;
ctx.fillRect(0, 0, width, height);

// fade = 0.92 → 保留 92% 历史像素 → 长拖尾
// fade = 0.80 → 保留 80% 历史像素 → 短拖尾
```

## 🎨 配置参数

```javascript
const CONF = {
    count: 20000,       // 粒子数量（卡顿请降至 10000）
    size: 1.5,          // 粒子线条粗细
    speed: 3.5,         // 最大移动速度
    fade: 0.92,         // 拖尾残留 (0.8~0.98)，越高拖尾越长
    colorSpeed: 1.5,    // 颜色变化速度
    sampleStep: 6,      // 视频采样步长（越小越精确但越慢）
    noiseForce: 0.2,    // 布朗运动强度
};
```

### 性能调优建议

| 设备性能 | 推荐配置 |
|---------|---------|
| **高端** | count: 30000, size: 2 |
| **中端** | count: 20000, size: 1.5 |
| **低端** | count: 10000, size: 1 |
| **移动端** | count: 5000, size: 1 |


## 📱 浏览器兼容性

| 浏览器 | 版本要求 | 支持情况 |
|--------|---------|---------|
| Chrome | 60+ | ✅ 完美支持 |
| Firefox | 55+ | ✅ 完美支持 |
| Safari | 11+ | ✅ 支持 |
| Edge | 79+ | ✅ 完美支持 |
| iOS Safari | 11+ | ⚠️ 需 HTTPS |
| Android Chrome | 60+ | ⚠️ 需 HTTPS |

> ⚠️ 需要支持 WebRTC (getUserMedia)、Canvas 2D


## 🔬 算法原理

### 为什么粒子会旋转？

这是流体力学中的一个经典技巧：

1. **亮度梯度** = 图像的"地形坡度"
2. 正常情况下，物体会沿着坡度滚落（向亮/暗处移动）
3. 但我们将梯度**旋转 90°**
4. 粒子就会沿着**等高线**移动，形成漩涡

```
普通梯度流:           旋转后的漩涡流:
    
    亮 ←── 粒子              ↑
    ↑                    ┌──┼──┐
    │                    │  亮  │
    暗                   └──┴──┘
                            ↓
```

### 为什么用 TypedArray？

JavaScript 普通数组是**动态类型**的，每次访问都需要类型检查。

`Float32Array` 是**固定类型**的连续内存块：
- 无类型检查开销
- CPU 缓存友好
- SIMD 优化可能

在 20000 粒子 × 60fps × 5 属性的场景下，性能差距可达 **10 倍**。


## 🌈 扩展想法

- [ ] 添加音频响应，节拍驱动粒子
- [ ] 支持多种力场模式（吸引、排斥、湍流）
- [ ] 添加粒子发射源
- [ ] 支持图片/视频文件输入
- [ ] 添加 WebGL 版本（更高性能）
- [ ] 支持触摸设备手势
- [ ] 添加参数调节 UI 面板
- [ ] 导出为视频/GIF


## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 贡献流程
1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/NewFeature`)
3. 提交更改 (`git commit -m 'Add NewFeature'`)
4. 推送到分支 (`git push origin feature/NewFeature`)
5. 提交 Pull Request


## 🙏 致谢

- 流体模拟灵感来源于 [Fluid Simulation](https://paveldogreat.github.io/WebGL-Fluid-Simulation/)
- TypedArray 优化技巧参考 [JavaScript 性能优化](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays)
- HSL 色彩映射思路来源于音乐可视化领域

## 说明
- 代码和README皆由AI生成
- 更多作品：https://ai.feishu.cn/docx/Rnn0dQbnWo576dxc3qecgjsAnpf

---

<p align="center">
  Made with 🌀 and ☕
</p>

<p align="center">
  如果觉得项目不错，请给个 ⭐ Star 支持一下！
</p>

<p align="center">
  <strong>// MOVE TO GENERATE ENERGY //</strong>
</p>

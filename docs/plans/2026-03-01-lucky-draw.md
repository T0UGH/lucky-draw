# 年会抽奖页面 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 一个纯静态单页面年会抽奖工具，输入总人数，点击开始数字滚动，点击停止显示中奖号码，带烟花彩带特效。

**Architecture:** 单文件 `index.html`，内联所有 CSS 和 JS，零依赖，双击即可在浏览器打开运行。Canvas 绘制烟花粒子，CSS 动画实现彩带飘落，`setInterval` 驱动数字滚动。

**Tech Stack:** 原生 HTML5 + CSS3 + JavaScript (ES6)，Canvas API，无任何外部依赖。

---

### Task 1: 基础 HTML 结构 + 红金配色样式

**Files:**
- Create: `index.html`

**Step 1: 创建 index.html 基础骨架**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>年会抽奖</title>
  <style>/* 样式在此 */</style>
</head>
<body>
  <!-- 烟花 canvas -->
  <canvas id="fireworks"></canvas>
  <!-- 彩带容器 -->
  <div id="confetti-container"></div>
  <!-- 主内容 -->
  <div class="container">
    <h1 class="title">🎊 年会抽奖 🎊</h1>
    <div class="input-section">
      <label>总人数</label>
      <input type="number" id="total" value="100" min="1">
    </div>
    <div class="number-display" id="display">--</div>
    <button class="btn" id="mainBtn">开始抽奖</button>
    <div class="result" id="result"></div>
    <button class="btn-reset" id="resetBtn" style="display:none">再抽一次</button>
  </div>
  <script>/* JS 在此 */</script>
</body>
</html>
```

**Step 2: 写入红金配色 CSS 样式**

关键样式规则：
- `body`: 背景深红渐变 `linear-gradient(135deg, #8B0000, #1a0000)`，`min-height:100vh`
- `.title`: 金色 `#FFD700`，字号 `3rem`，text-shadow 金色发光
- `.number-display`: 字号 `8rem`，金色，border `2px solid #FFD700`，圆角，发光阴影，`min-width:280px` 居中
- `.btn`: 背景红色 `#cc0000`，金色边框，字色金色，`font-size:1.5rem`，hover 时亮度+20%
- `.result`: 金色大字，`font-size:2rem`，淡入动画
- `canvas#fireworks`: 全屏 fixed，pointer-events none，z-index 999

**Step 3: 在浏览器打开确认布局正确**

```bash
open /Users/haha/workspace/github/lucky-draw/index.html
```

预期：深红背景，金色标题，数字显示框，红色按钮，页面居中布局。

**Step 4: Commit**

```bash
cd /Users/haha/workspace/github/lucky-draw
git init
git add index.html
git commit -m "feat: 基础 HTML 结构和红金配色样式"
```

---

### Task 2: 数字滚动核心逻辑

**Files:**
- Modify: `index.html` — `<script>` 部分

**Step 1: 实现状态管理和滚动逻辑**

```javascript
let rolling = false;
let timer = null;
let finalNumber = null;

const display = document.getElementById('display');
const mainBtn = document.getElementById('mainBtn');
const result = document.getElementById('result');
const resetBtn = document.getElementById('resetBtn');

function getTotal() {
  return Math.max(1, parseInt(document.getElementById('total').value) || 100);
}

function randomNum() {
  return Math.floor(Math.random() * getTotal()) + 1;
}

function startRolling() {
  rolling = true;
  mainBtn.textContent = '停 止';
  mainBtn.classList.add('stopping');
  result.textContent = '';
  resetBtn.style.display = 'none';
  document.getElementById('total').disabled = true;

  timer = setInterval(() => {
    display.textContent = randomNum();
  }, 50);
}

function stopRolling() {
  rolling = false;
  clearInterval(timer);
  finalNumber = parseInt(display.textContent);
  mainBtn.textContent = '开始抽奖';
  mainBtn.classList.remove('stopping');
  document.getElementById('total').disabled = false;

  // 显示结果
  result.textContent = `🎉 恭喜 ${finalNumber} 号获奖！🎉`;
  result.classList.add('show');
  resetBtn.style.display = 'inline-block';

  // 触发特效
  launchFireworks();
  launchConfetti();
}

mainBtn.addEventListener('click', () => {
  if (!rolling) startRolling();
  else stopRolling();
});

resetBtn.addEventListener('click', () => {
  display.textContent = '--';
  result.textContent = '';
  result.classList.remove('show');
  resetBtn.style.display = 'none';
  finalNumber = null;
});
```

**Step 2: 验证滚动功能**

打开页面，点击「开始抽奖」数字应快速滚动，再次点击「停止」数字定格，显示中奖结果和「再抽一次」按钮。

---

### Task 3: 烟花粒子特效（Canvas）

**Files:**
- Modify: `index.html` — `<script>` 部分追加

**Step 1: 实现 Canvas 烟花粒子系统**

```javascript
const canvas = document.getElementById('fireworks');
const ctx = canvas.getContext('2d');

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resizeCanvas();
window.addEventListener('resize', resizeCanvas);

class Particle {
  constructor(x, y, color) {
    this.x = x;
    this.y = y;
    this.color = color;
    this.vx = (Math.random() - 0.5) * 12;
    this.vy = (Math.random() - 0.5) * 12 - 4;
    this.alpha = 1;
    this.radius = Math.random() * 4 + 2;
    this.gravity = 0.2;
  }
  update() {
    this.x += this.vx;
    this.y += this.vy;
    this.vy += this.gravity;
    this.alpha -= 0.018;
  }
  draw() {
    ctx.save();
    ctx.globalAlpha = this.alpha;
    ctx.fillStyle = this.color;
    ctx.beginPath();
    ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
}

const COLORS = ['#FFD700', '#FF4444', '#FF69B4', '#00CFFF', '#7FFF00', '#FF8C00', '#FF1493'];
let particles = [];
let animFrame = null;

function createExplosion(x, y) {
  const color = COLORS[Math.floor(Math.random() * COLORS.length)];
  for (let i = 0; i < 80; i++) {
    particles.push(new Particle(x, y, color));
  }
}

function animateFireworks() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  particles = particles.filter(p => p.alpha > 0);
  particles.forEach(p => { p.update(); p.draw(); });
  if (particles.length > 0) {
    animFrame = requestAnimationFrame(animateFireworks);
  }
}

function launchFireworks() {
  // 3次爆炸，随机位置
  const positions = [
    { x: canvas.width * 0.25, y: canvas.height * 0.3 },
    { x: canvas.width * 0.5,  y: canvas.height * 0.2 },
    { x: canvas.width * 0.75, y: canvas.height * 0.3 },
  ];
  positions.forEach((pos, i) => {
    setTimeout(() => createExplosion(pos.x, pos.y), i * 300);
  });
  if (animFrame) cancelAnimationFrame(animFrame);
  animateFireworks();
}
```

**Step 2: 验证烟花效果**

停止滚动后应看到三处彩色粒子爆炸，粒子受重力下落并逐渐消失。

---

### Task 4: 彩带飘落特效（CSS + JS）

**Files:**
- Modify: `index.html` — CSS 追加 + `<script>` 追加

**Step 1: 追加彩带 CSS 动画**

```css
.confetti-piece {
  position: fixed;
  top: -20px;
  width: 10px;
  height: 20px;
  border-radius: 2px;
  opacity: 0.9;
  animation: confetti-fall linear forwards;
  z-index: 998;
  pointer-events: none;
}

@keyframes confetti-fall {
  0%   { transform: translateY(0) rotate(0deg); opacity: 1; }
  100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
}
```

**Step 2: 实现彩带生成函数**

```javascript
const CONFETTI_COLORS = ['#FFD700', '#FF4444', '#FF69B4', '#00CFFF', '#7FFF00', '#FF8C00', '#fff'];
const confettiContainer = document.getElementById('confetti-container');

function launchConfetti() {
  for (let i = 0; i < 80; i++) {
    setTimeout(() => {
      const el = document.createElement('div');
      el.className = 'confetti-piece';
      el.style.left = Math.random() * 100 + 'vw';
      el.style.backgroundColor = CONFETTI_COLORS[Math.floor(Math.random() * CONFETTI_COLORS.length)];
      el.style.animationDuration = (Math.random() * 2 + 2) + 's';
      el.style.animationDelay = Math.random() * 0.5 + 's';
      el.style.width = (Math.random() * 8 + 6) + 'px';
      el.style.height = (Math.random() * 12 + 10) + 'px';
      confettiContainer.appendChild(el);
      // 动画结束后移除 DOM
      el.addEventListener('animationend', () => el.remove());
    }, i * 30);
  }
}
```

**Step 3: 完整验证**

打开页面完整测试：
1. 修改总人数为 50
2. 点击「开始抽奖」，数字滚动
3. 点击「停止」，数字定格
4. 烟花爆炸 + 彩带飘落同时触发
5. 显示「恭喜 XX 号获奖！」
6. 点击「再抽一次」，重置正常

**Step 4: 最终 Commit**

```bash
git add index.html
git commit -m "feat: 完成烟花彩带特效，年会抽奖页面完整实现"
```

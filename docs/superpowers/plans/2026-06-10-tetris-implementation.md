# 经典 HTML 俄罗斯方块 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建单文件 HTML 俄罗斯方块游戏并上传到 GitHub 仓库 `elsi`

**Architecture:** 单个 `index.html` 文件内嵌 HTML/CSS/JavaScript，使用 Canvas 渲染游戏，localStorage 保存最高分

**Tech Stack:** 纯前端：HTML5 + CSS3 + JavaScript (Canvas API, 无外部依赖)

---

### Task 1: 编写完整的俄罗斯方块游戏（index.html）

**Files:**
- Create: `C:\Users\小丁\Desktop\俄罗斯方块\index.html`

- [ ] **Step 1: 创建 index.html 文件，包含完整游戏**

```html
<!-- index.html 包含： -->
<!-- 1. HTML 结构：游戏容器、侧边面板（下一个方块、分数、最高分） -->
<!-- 2. CSS 样式：暗色主题、方块颜色、响应式适配 -->
<!-- 3. JavaScript 游戏逻辑： -->
<!--    - 7种标准方块形状定义 (I/O/T/S/Z/J/L) -->
<!--    - 10×20 游戏网格 -->
<!--    - 完整游戏类：移动、旋转、碰撞检测、消行、计分 -->
<!--    - Canvas 渲染 -->
<!--    - 键盘控制（方向键 + 空格） -->
<!--    - 下一个方块预览 -->
<!--    - localStorage 最高分 -->
<!--    - 游戏结束 / 重新开始 -->
```

具体实现代码：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>俄罗斯方块 - Tetris</title>
<style>
/* === 全局重置 === */
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  background: #1a1a2e;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: 'Segoe UI', sans-serif;
  color: #fff;
  user-select: none;
}

/* === 游戏容器 === */
.game-wrapper {
  background: #16213e;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.5);
  display: flex;
  gap: 30px;
  align-items: flex-start;
}

/* === 主游戏区域 === */
.game-area {
  text-align: center;
}
.game-title {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 16px;
  letter-spacing: 4px;
  background: linear-gradient(135deg, #e94560, #0f3460);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
canvas#gameCanvas {
  background: #0f3460;
  border: 2px solid #e94560;
  border-radius: 4px;
  display: block;
}

/* === 侧边面板 === */
.side-panel {
  min-width: 140px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}
.panel-box {
  background: #0f3460;
  border-radius: 10px;
  padding: 14px;
  text-align: center;
}
.panel-box h3 {
  font-size: 14px;
  color: #aaa;
  margin-bottom: 8px;
  letter-spacing: 2px;
}
.panel-box .value {
  font-size: 24px;
  font-weight: 700;
  color: #e94560;
}
canvas#nextCanvas {
  background: #0f3460;
  border-radius: 6px;
  margin-top: 4px;
}

/* === 操作提示 === */
.controls {
  margin-top: 16px;
  font-size: 13px;
  color: #666;
  text-align: center;
  line-height: 1.8;
}
.controls kbd {
  background: #0f3460;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  color: #e94560;
  border: 1px solid #1a1a2e;
}

/* === Game Over 覆盖层 === */
.overlay {
  display: none;
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.75);
  border-radius: 4px;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 16px;
}
.overlay.show { display: flex; }
.overlay h2 {
  font-size: 32px;
  color: #e94560;
  font-weight: 800;
  letter-spacing: 3px;
}
.overlay .final-score {
  font-size: 18px;
  color: #ccc;
}
.overlay button {
  background: #e94560;
  color: #fff;
  border: none;
  padding: 10px 32px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s;
}
.overlay button:hover { background: #c73650; }

/* === 游戏区域容器（用于 overlay 定位） === */
.game-container {
  position: relative;
  display: inline-block;
}

/* === 移动端适配 === */
@media (max-width: 560px) {
  .game-wrapper {
    flex-direction: column;
    align-items: center;
    padding: 16px;
    gap: 16px;
  }
  .side-panel {
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
    min-width: unset;
  }
  .panel-box { padding: 10px; min-width: 100px; }
  canvas#gameCanvas { max-width: 100%; height: auto; }
}
</style>
</head>
<body>
<div class="game-wrapper">
  <div class="game-area">
    <div class="game-title">俄 罗 斯 方 块</div>
    <div class="game-container">
      <canvas id="gameCanvas" width="300" height="600"></canvas>
      <div class="overlay" id="overlay">
        <h2>GAME OVER</h2>
        <div class="final-score">得分: <span id="finalScore">0</span></div>
        <button id="restartBtn">重新开始</button>
      </div>
    </div>
    <div class="controls">
      <kbd>←</kbd> <kbd>→</kbd> 移动 &nbsp;|&nbsp; <kbd>↑</kbd> 旋转 &nbsp;|&nbsp; <kbd>↓</kbd> 加速 &nbsp;|&nbsp; <kbd>Space</kbd> 落底
    </div>
  </div>
  <div class="side-panel">
    <div class="panel-box">
      <h3>下一个</h3>
      <canvas id="nextCanvas" width="120" height="120"></canvas>
    </div>
    <div class="panel-box">
      <h3>分数</h3>
      <div class="value" id="score">0</div>
    </div>
    <div class="panel-box">
      <h3>最高分</h3>
      <div class="value" id="highScore">0</div>
    </div>
  </div>
</div>

<script>
// ============================================
// 俄罗斯方块 - 完整游戏逻辑
// ============================================

// === 常量 ===
const COLS = 10;
const ROWS = 20;
const BLOCK_SIZE = 30;
const COLORS = [
  null,           // 0: 空白
  '#00f0f0',      // 1: I - 青色
  '#f0f000',      // 2: O - 黄色
  '#a000f0',      // 3: T - 紫色
  '#00f000',      // 4: S - 绿色
  '#f00000',      // 5: Z - 红色
  '#0000f0',      // 6: J - 蓝色
  '#f0a000',      // 7: L - 橙色
];

// 7 种方块形状 (每个方块用 4×4 矩阵表示)
const SHAPES = {
  1: [ // I
    [0,0,0,0],
    [1,1,1,1],
    [0,0,0,0],
    [0,0,0,0],
  ],
  2: [ // O
    [1,1],
    [1,1],
  ],
  3: [ // T
    [0,1,0],
    [1,1,1],
    [0,0,0],
  ],
  4: [ // S
    [0,1,1],
    [1,1,0],
    [0,0,0],
  ],
  5: [ // Z
    [1,1,0],
    [0,1,1],
    [0,0,0],
  ],
  6: [ // J
    [1,0,0],
    [1,1,1],
    [0,0,0],
  ],
  7: [ // L
    [0,0,1],
    [1,1,1],
    [0,0,0],
  ],
};

// === 游戏状态 ===
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const nextCanvas = document.getElementById('nextCanvas');
const nextCtx = nextCanvas.getContext('2d');
const scoreEl = document.getElementById('score');
const highScoreEl = document.getElementById('highScore');
const overlay = document.getElementById('overlay');
const finalScoreEl = document.getElementById('finalScore');

let board, score, highScore, gameOver, dropInterval, dropTimer;
let currentPiece, nextPiece;

// === 工具函数 ===
function createBoard() {
  return Array.from({ length: ROWS }, () => Array(COLS).fill(0));
}

function randomPiece() {
  const type = Math.floor(Math.random() * 7) + 1;
  const shape = SHAPES[type].map(row => [...row]);
  return { type, shape, x: Math.floor((COLS - shape[0].length) / 2), y: 0 };
}

function rotateMatrix(matrix) {
  const n = matrix.length;
  const rotated = Array.from({ length: n }, () => Array(n).fill(0));
  for (let r = 0; r < n; r++)
    for (let c = 0; c < n; c++)
      rotated[c][n - 1 - r] = matrix[r][c];
  return rotated;
}

function collision(board, piece, offsetX, offsetY) {
  for (let r = 0; r < piece.shape.length; r++) {
    for (let c = 0; c < piece.shape[r].length; c++) {
      if (!piece.shape[r][c]) continue;
      const newX = piece.x + c + (offsetX || 0);
      const newY = piece.y + r + (offsetY || 0);
      if (newX < 0 || newX >= COLS || newY >= ROWS) return true;
      if (newY < 0) continue;
      if (board[newY][newX]) return true;
    }
  }
  return false;
}

// === 核心游戏类 ===
function init() {
  board = createBoard();
  score = 0;
  gameOver = false;
  dropInterval = 500; // ms
  dropTimer = 0;
  lastTime = 0;
  highScore = parseInt(localStorage.getItem('tetrisHighScore')) || 0;
  highScoreEl.textContent = highScore;
  overlay.classList.remove('show');
  currentPiece = randomPiece();
  nextPiece = randomPiece();
  updateScore();
}

let lastTime = 0;

function updateScore() {
  scoreEl.textContent = score;
}

function lockPiece() {
  const { shape, type, x, y } = currentPiece;
  for (let r = 0; r < shape.length; r++) {
    for (let c = 0; c < shape[r].length; c++) {
      if (!shape[r][c]) continue;
      const boardY = y + r;
      const boardX = x + c;
      if (boardY < 0) { gameOver = true; break; }
      board[boardY][boardX] = type;
    }
  }
  clearLines();
  spawnNewPiece();
}

function clearLines() {
  let cleared = 0;
  for (let r = ROWS - 1; r >= 0; r--) {
    if (board[r].every(cell => cell !== 0)) {
      board.splice(r, 1);
      board.unshift(Array(COLS).fill(0));
      cleared++;
      r++; // re-check same row
    }
  }
  if (cleared > 0) {
    const points = [0, 100, 300, 500, 800];
    score += points[Math.min(cleared, 4)];
    updateScore();
  }
}

function spawnNewPiece() {
  currentPiece = nextPiece;
  currentPiece.x = Math.floor((COLS - currentPiece.shape[0].length) / 2);
  currentPiece.y = 0;
  nextPiece = randomPiece();
  if (collision(board, currentPiece, 0, 0)) {
    gameOver = true;
    const prevHigh = parseInt(localStorage.getItem('tetrisHighScore')) || 0;
    if (score > prevHigh) {
      localStorage.setItem('tetrisHighScore', score);
      highScore = score;
      highScoreEl.textContent = highScore;
    }
    finalScoreEl.textContent = score;
    overlay.classList.add('show');
  }
}

function moveLeft() {
  if (gameOver) return;
  if (!collision(board, currentPiece, -1, 0)) currentPiece.x--;
}

function moveRight() {
  if (gameOver) return;
  if (!collision(board, currentPiece, 1, 0)) currentPiece.x++;
}

function moveDown() {
  if (gameOver) return;
  if (!collision(board, currentPiece, 0, 1)) {
    currentPiece.y++;
    return true;
  }
  lockPiece();
  return false;
}

function rotatePiece() {
  if (gameOver) return;
  const rotated = rotateMatrix(currentPiece.shape);
  const originalShape = currentPiece.shape;
  currentPiece.shape = rotated;
  // 踢墙检查：尝试左右微移
  if (collision(board, currentPiece, 0, 0)) {
    currentPiece.shape = originalShape;
  }
}

function hardDrop() {
  if (gameOver) return;
  while (!collision(board, currentPiece, 0, 1)) {
    currentPiece.y++;
  }
  lockPiece();
}

// === 渲染 ===
function drawBlock(context, x, y, color, size) {
  context.fillStyle = color;
  context.fillRect(x * size, y * size, size - 1, size - 1);
  // 高光效果
  context.fillStyle = 'rgba(255,255,255,0.15)';
  context.fillRect(x * size, y * size, size - 1, 2);
  context.fillRect(x * size, y * size, 2, size - 1);
  // 阴影效果
  context.fillStyle = 'rgba(0,0,0,0.2)';
  context.fillRect(x * size, y * size + size - 3, size - 1, 2);
  context.fillRect(x * size + size - 3, y * size, 2, size - 1);
}

function draw() {
  // 清空主画布
  ctx.fillStyle = '#0f3460';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // 绘制已固定的方块
  for (let r = 0; r < ROWS; r++) {
    for (let c = 0; c < COLS; c++) {
      if (board[r][c]) {
        drawBlock(ctx, c, r, COLORS[board[r][c]], BLOCK_SIZE);
      }
    }
  }

  // 绘制当前方块
  if (currentPiece && !gameOver) {
    const { shape, type, x, y } = currentPiece;
    for (let r = 0; r < shape.length; r++) {
      for (let c = 0; c < shape[r].length; c++) {
        if (shape[r][c]) {
          drawBlock(ctx, x + c, y + r, COLORS[type], BLOCK_SIZE);
        }
      }
    }
  }

  // 绘制网格线
  ctx.strokeStyle = 'rgba(255,255,255,0.05)';
  ctx.lineWidth = 0.5;
  for (let r = 0; r <= ROWS; r++) {
    ctx.beginPath();
    ctx.moveTo(0, r * BLOCK_SIZE);
    ctx.lineTo(canvas.width, r * BLOCK_SIZE);
    ctx.stroke();
  }
  for (let c = 0; c <= COLS; c++) {
    ctx.beginPath();
    ctx.moveTo(c * BLOCK_SIZE, 0);
    ctx.lineTo(c * BLOCK_SIZE, canvas.height);
    ctx.stroke();
  }

  // 绘制下一个方块
  drawNext();
}

function drawNext() {
  nextCtx.fillStyle = '#0f3460';
  nextCtx.fillRect(0, 0, nextCanvas.width, nextCanvas.height);
  if (nextPiece) {
    const size = 25;
    const shape = nextPiece.shape;
    const type = nextPiece.type;
    const offsetX = (nextCanvas.width - shape[0].length * size) / 2;
    const offsetY = (nextCanvas.height - shape.length * size) / 2;
    for (let r = 0; r < shape.length; r++) {
      for (let c = 0; c < shape[r].length; c++) {
        if (shape[r][c]) {
          const x = offsetX / size + c;
          const y = offsetY / size + r;
          // 自定义绘制以适应偏移
          nextCtx.fillStyle = COLORS[type];
          nextCtx.fillRect(x * size, y * size, size - 1, size - 1);
          nextCtx.fillStyle = 'rgba(255,255,255,0.15)';
          nextCtx.fillRect(x * size, y * size, size - 1, 2);
          nextCtx.fillRect(x * size, y * size, 2, size - 1);
        }
      }
    }
  }
}

// === 游戏循环 ===
function gameLoop(timestamp) {
  if (!lastTime) lastTime = timestamp;
  const delta = timestamp - lastTime;
  lastTime = timestamp;

  if (!gameOver) {
    dropTimer += delta;
    if (dropTimer >= dropInterval) {
      dropTimer = 0;
      if (!collision(board, currentPiece, 0, 1)) {
        currentPiece.y++;
      } else {
        lockPiece();
      }
    }
  }

  draw();
  requestAnimationFrame(gameLoop);
}

// === 键盘控制 ===
document.addEventListener('keydown', (e) => {
  if (gameOver) {
    if (e.key === ' ' || e.code === 'Space') {
      e.preventDefault();
      init();
    }
    return;
  }
  switch (e.key) {
    case 'ArrowLeft':  e.preventDefault(); moveLeft(); break;
    case 'ArrowRight': e.preventDefault(); moveRight(); break;
    case 'ArrowDown':  e.preventDefault(); moveDown(); break;
    case 'ArrowUp':    e.preventDefault(); rotatePiece(); break;
    case ' ': case 'Space': e.preventDefault(); hardDrop(); break;
  }
});

// === 重新开始 ===
document.getElementById('restartBtn').addEventListener('click', init);

// === 启动游戏 ===
init();
requestAnimationFrame(gameLoop);
</script>
</body>
</html>
```

### Task 2: 初始化 Git 仓库并提交

**Files:**
- Modify: `C:\Users\小丁\Desktop\俄罗斯方块\.gitignore`

- [ ] **Step 1: 创建 .gitignore 文件**

```
node_modules/
.DS_Store
Thumbs.db
*.log
```

- [ ] **Step 2: 初始化 Git 仓库**

```bash
cd /c/Users/小丁/Desktop/俄罗斯方块
git init
git add -A
git commit -m "feat: 经典俄罗斯方块游戏

单文件 HTML 实现，包含完整游戏逻辑：
- 7 种标准方块（I/O/T/S/Z/J/L）
- 键盘控制（方向键 + 空格）
- 消行计分系统
- 下一个方块预览
- localStorage 最高分持久化
- Game Over / 重新开始

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
```

### Task 3: 创建 GitHub 仓库并推送

- [ ] **Step 1: 使用 gh CLI 创建远程仓库**

```bash
cd /c/Users/小丁/Desktop/俄罗斯方块
gh repo create elsi --public --source=. --remote=origin --push
```

或者手动：
```bash
cd /c/Users/小丁/Desktop/俄罗斯方块
git remote add origin https://github.com/<用户名>/elsi.git
git push -u origin main
```

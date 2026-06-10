# 经典 HTML 俄罗斯方块 — 设计文档

## 概述
单文件 HTML 俄罗斯方块游戏，无外部依赖，经典玩法，简洁视觉风格。

## 技术方案
- 单文件：`index.html`（HTML + CSS + JavaScript 内嵌）
- 渲染方式：Canvas API
- 数据持久化：localStorage（最高分）
- 游戏循环：`requestAnimationFrame`

## 功能规格

### 核心玩法
- 7 种标准方块：I、O、T、S、Z、J、L
- 10×20 网格游戏区域
- 方块自动下落，速度恒定
- 方块固定后生成下一个方块

### 操作控制
| 按键 | 动作 |
|------|------|
| ← → | 左右移动 |
| ↑ | 旋转（顺时针） |
| ↓ | 加速下落 |
| 空格 | 直接落底 |

### 计分系统
| 同时消除行数 | 得分 |
|-------------|------|
| 1 | 100 |
| 2 | 300 |
| 3 | 500 |
| 4 (Tetris) | 800 |

### 界面布局
- 左侧：10×20 游戏主区域
- 右侧面板：下一个方块预览、当前分数、最高分
- 底部：操作提示文字
- 游戏结束：覆盖层显示 Game Over + 重新开始按钮

## 代码结构
```
index.html
├── <style>        — 暗色主题样式，方块颜色定义
├── <body>         — 游戏容器 + 侧边面板 HTML 结构
└── <script>       — 应用逻辑：
    ├── SHAPES — 7 种方块的形状矩阵定义
    ├── COLORS — 每种方块对应颜色
    ├── Game 类
    │   ├── 属性：board, current, next, score, highScore, gameOver
    │   ├── 方法：
    │   │   ├── init() — 初始化游戏
    │   │   ├── tick() — 下落一步
    │   │   ├── moveLeft/Right/Down() — 移动
    │   │   ├── rotate() — 旋转
    │   │   ├── hardDrop() — 直接落底
    │   │   ├── checkCollision() — 碰撞检测
    │   │   ├── lockPiece() — 固定方块
    │   │   ├── clearLines() — 消行 + 计分
    │   │   └── draw() — Canvas 渲染
    │   └── 事件：keydown 监听
    └── 启动：new Game()
```

## 非功能性需求
- 在 Chrome / Firefox / Edge 最新版中正常工作
- 离线可用，无网络依赖

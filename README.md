# ⛏️ 黄金矿工 Gold Miner

经典黄金矿工网页版游戏，挖金矿得分！

## 🎮 游戏玩法

- **目标**：在限定时间内达到目标分数过关
- **控制**：按 **空格键** 或 **点击屏幕** 发射钩子
- **物品**：
  - 🟡 小金块：50分
  - 🟠 中金块：100分  
  - 🔴 大金块：250分
  - 💎 钻石：500分
  - 🪨 石头：分低且重

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可游玩！

```bash
# 本地运行
cd gold-miner
python3 -m http.server 3000
# 浏览器打开 http://localhost:3000
```

## 🌐 在线游玩

部署到 GitHub Pages 后访问：
https://ocean-Go.github.io/gold-miner/

## 🛠️ 技术栈

- HTML5 Canvas
- CSS3 动画
- JavaScript 原生

## 📦 部署

```bash
gh repo create gold-miner --public --source=. --push
```

## 🤖 AI 生成

由 Jarvis (MiniMax-M2.5) 生成代码

# 🎮 坦克大战 - Tank Battle

经典坦克大战游戏，使用纯 HTML5 Canvas + JavaScript 实现。

## 🎯 游戏特色

- 🎨 精美的 Canvas 渲染，包含粒子特效和爆炸动画
- 🤖 智能 AI 敌人，会追踪玩家并躲避障碍物
- 🧱 多种地形：砖墙（可破坏）、钢墙（不可破坏）、水面、草丛
- 💡 道具系统：护盾🛡、速射⚡、生命恢复❤️
- 📈 5个关卡，难度递增
- 🔊 音效反馈（射击、爆炸、拾取道具）
- ⏸ 暂停功能

## 🕹 操作说明

| 按键 | 功能 |
|------|------|
| `W A S D` / `↑ ↓ ← →` | 移动坦克 |
| `空格` / `J` | 开火 |
| `P` | 暂停/继续 |
| `R` | 重新开始 |

## 🚀 快速开始

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者使用任意 HTTP 服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 🎮 游戏截图

![Gameplay](screenshot.png)

## 🏗 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- Web Audio API (音效)
- 无外部依赖

## 📝 游戏规则

1. 消灭关卡中的所有敌人即可过关
2. 共有 5 关，难度逐步增加
3. 玩家有 3 条命，被击中会短暂无敌
4. 砖墙可被子弹摧毁，钢墙不可摧毁
5. 收集道具获得增益效果
6. 失去所有生命游戏结束

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

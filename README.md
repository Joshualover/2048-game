# 🎮 2048 游戏

一个精美的 2048 益智游戏，使用纯 HTML、CSS 和 JavaScript 实现。

![2048 Game](https://img.shields.io/badge/2048-Game-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ 特性

- 🎨 **精美界面** - 渐变背景、圆角设计、流畅动画
- 📱 **响应式设计** - 完美支持桌面和移动设备
- 🎯 **完整功能** - 计分系统、最高分记录、游戏结束检测
- ⌨️ **多种控制** - 键盘方向键、触摸滑动
- 💾 **本地存储** - 最高分自动保存到浏览器
- 🚀 **单文件** - 所有代码在一个 HTML 文件中，易于部署

## 🎮 游戏玩法

1. 使用 **方向键**（⬆️⬇️⬅️➡️）或 **滑动屏幕** 来移动方块
2. 相同数字的方块碰撞会合并（2+2=4，4+4=8）
3. 每次移动后会随机生成一个新的 2 或 4
4. 当无法移动时游戏结束
5. **目标**：合成 2048 方块！

## 🚀 快速开始

### 方法 1：直接打开

直接在浏览器中打开 `2048-game.html` 文件即可开始游戏。

### 方法 2：本地服务器

```bash
# 使用 Python 3
python3 -m http.server 8000

# 或使用 Python 2
python -m SimpleHTTPServer 8000

# 然后访问
# http://localhost:8000/2048-game.html
```

### 方法 3：在线体验

访问部署的在线版本（如果已部署）。

## 🎨 游戏截图

TODO: 添加游戏截图

## 🛠️ 技术栈

- **HTML5** - 游戏结构
- **CSS3** - 样式和动画
- **JavaScript (ES6+)** - 游戏逻辑
- **LocalStorage** - 最高分保存

## 📱 兼容性

- ✅ Chrome / Edge (推荐)
- ✅ Firefox
- ✅ Safari
- ✅ 移动浏览器（iOS Safari, Chrome Mobile）

## 🎯 游戏规则

- 4x4 网格
- 初始时有两个随机方块（2 或 4）
- 每次移动所有方块向选定方向滑动
- 相同数字的方块合并成两倍数值
- 每次移动后生成一个新方块
- 无法移动时游戏结束

## 📝 开发计划

- [ ] 添加撤销功能
- [ ] 添加难度选择（3x3, 5x5 网格）
- [ ] 添加音效
- [ ] 添加排行榜
- [ ] 深色模式

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 自由使用和修改

## 👨‍💻 作者

由斌哥和约书亚 AI 助手共同开发 🤖

---

**享受游戏！** 🎮✨

# HTML 入门到贪吃蛇

一套写给“不擅长记忆”的中文 HTML 教程：从网页是什么开始，一路做到一个能玩的贪吃蛇。

- 每一行代码都配**完整的英文单词和翻译**（`li` = list item、`hr` = horizontal rule、`charSet` = character set……）
- 每章末尾有**单词表**，首页有**速查卡**，随时回查，不用背
- 每个关键概念都配了**小故事**：HTML 的由来、CSS 为什么叫 “Cascading”、颜色为什么是 0–255、贪吃蛇 1976 年叫 Blockade……

具体内容结构、两个专门讲透的坑、18 个“代码的由来”小故事、适合谁学习，见 **[介绍.md](介绍.md)**。

## 在线观看

<https://nektropy.github.io/html-learning/>

## 学习顺序

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：学习路线、速查卡、常见错误对照表 |
| `第1-4章_HTML基础.html` | 网页是什么、HTML 骨架、文字/列表/图片/链接 |
| `第5-9章_CSS基础.html` | 选择器、盒子模型、颜色字体、flex 与 grid |
| `第10-11章_贪吃蛇教程.html` | **重点**：11 个小步骤，从“画一个方块”到“能玩的蛇” |
| `贪吃蛇_最终版.html` | 成品：方向键控制、空格暂停、R 重开、最高分 |
| `贪吃蛇_原型版.html` | 我最早写的一版，故意留着“快速连按会自杀”的坑 |
| `贪吃蛇_步骤/step1.html` … `step11.html` | 每一步都能单独打开的中间版本 |
| `样板_*.html` | 教程里出现的完整代码样板 |

## 两个小坑，教程里专门讲了

1. **快速连按方向键会“自杀”**：蛇向右走时，同一秒内先按 ↑ 再按 ←，方向被立刻覆盖，下一步就撞进自己的身体。解决办法是加 `nextDirection` 缓冲，走一步之前才换方向（第 11 步）。
2. **按方向键整个网页在滚**：需要 `event.preventDefault()` 把浏览器的默认行为拦掉。

## 本地运行

直接双击 `index.html` 就能看，不需要安装任何依赖。想用本地服务器的话：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## 文件说明

纯静态 HTML，没有构建步骤，没有第三方依赖。所有代码都写在单个 HTML 文件里，方便逐段抄写和修改。
## License

## Copyright (c) 2026 [Nektropy]

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

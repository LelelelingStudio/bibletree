# Scripture links → lelele Read（跨项目改动的说明）

**改了什么（2026-12-12）**

`main.js` 里的 `bibleUrl(ref)`：详情面板 "Where to read / 在哪里读到" 的每条经文引用，原来只把读者送到「该书该章第一节」，现在改成 BibleGateway 式的一次一处：

```
bible.html?book=..&chapter=..&verse=..&passage=<引用原文>&only=1&v=cn&lang=zh
```

`passage` 保留引用原文（把 `–` 归一成 `-`），`only=1` 让阅读器只显示这段经节。`book/chapter/verse` 仍然保留，作为老版本阅读器的兜底；阅读器发现 `passage` 会优先用它。

**为什么**

用户要求：bibletree 保持「一个按钮一个页面」，但每个经文按钮点进去要像 BibleGateway 那样只显示这一段，而不是把读者丢到整章开头还要自己往下找。范围、逗号列举、跨章范围（`Hebrews 4:14–5:10`）、整卷范围（`Matthew 1–28`）都靠阅读器解析引用原文来还原，所以链接本身不需要再算节号。

**以后怎么发展**

- 阅读器侧的能力在 `lelele-read`：`?passage=` 解析、`&only=` 开关、行内「从这里继续读」都在 `bible.js`。圣经页的传参语法以后若变，改这一个函数即可。
- 若以后 bibletree 想做成「点一处经文 → 阅读器里保留整章但高亮该段」，只需去掉 `&only=1`，链接结构不用动。

**我负责哪一块**

`lelele-read`（了了了读）这个仓库和圣经阅读器由我（负责了了了读的那条线）维护；对 bibletree 这次的改动只限于 `bibleUrl()` 一个函数和 CHANGELOG，不动数据、不碰图谱布局。数据事实仍以本项目 AGENTS.md 的 NIV / bible.com 口径为准。

**为什么这样理解**

用户原话：「每个经文都是要 biblegateway 那样的只显示一部分的（只不过 bibletree 是要按照原本的按钮一个按钮是一个页面，不要把所有的经文传参变成一页）」。即：页面拆分逻辑属于 bibletree（保持一按钮一页），只显示部分的渲染属于阅读器，两者通过 URL 衔接。
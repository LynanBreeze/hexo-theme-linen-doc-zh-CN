---
title: 图片排版
excerpt: 简单的排版更易阅读。
date: 2026-03-28 23:55
cover: /img/ivan-shimko-PhciG8fpRKw-unsplash.jpg
coverInfo: 
  author: Ivan Shimko
  url: https://unsplash.com/photos/three-beach-illustrations-PhciG8fpRKw
series: 用户指南
tags: [快速开始, 配置]
appendRawMarkdown: true
tocType: flat
translations: ['en']
---

Markdown 默认的图片是一行一张。

![](/img/duy-le-duc-GUY2f9csQbc-unsplash.jpg)

Linen 主题新增了图片容器，支持以下几种布局的图片排版。请点击页面上的 **切换到原始 Markdown 内容** 按钮参考页面源码来使用图片排版。

## 横排

:::image-grid landscape
![](/img/klara-kulikova-PgrSvkU1_4Y-unsplash.jpg)
![](/img/mariola-grobelska-rxFb6meV3ck-unsplash.jpg)
:::

## 竖排

:::image-grid portrait
![](/img/kamran-norollahi-KwP58z9zJeE-unsplash.jpg)
![](/img/julian-scholl-Wf6MhLHePSI-unsplash.jpg)
![](/img/david-boca-Xqmj-oQ_Nek-unsplash.jpg)
:::

## 横竖混排

支持以下 6 种混排比例布局：

- **3:2 与 2:3 混排**：`r73`（左横右竖）、`r37`（左竖右横）
- **4:3 与 3:4 混排**：`r64`（左横右竖）、`r46`（左竖右横）
- **16:9 与 9:16 混排**：`rLeftWide`（左宽右竖）、`rRightWide`（左竖右宽）

:::image-grid r73
![](/img/jasper-gribble-EOMFC1NyHgM-unsplash.jpg)
![](/img/squids-z-ShAHqWGOrRU-unsplash.jpg)
:::

## 横向滚动相册（scroll / slider）

当有多张图片希望在同一区域内横向滑动浏览时，可以使用 `scroll` 或 `slider`（两者等价，均支持 `scroll-snap` 吸附对齐）：

:::image-grid scroll
![](/img/klara-kulikova-PgrSvkU1_4Y-unsplash.jpg)
![](/img/mariola-grobelska-rxFb6meV3ck-unsplash.jpg)
![](/img/pine-watt-2Hzmz15wGik-unsplash.jpg)
:::

## 选项卡切换器（switcher）

当需要对多张图片做对比展示（例如不同光线、不同构图或不同方案的效果对比）时，可以使用 `switcher` 布局：

- 可以通过 `标签名 | ![](图片地址)` 显式指定底部切换按钮文案；
- 也可以直接通过图片的 `alt` 文本作为按钮文案（若两者同时存在，优先使用 `alt`）；
- 未提供时默认按序号 `1`、`2`、`3` 显示；
- 点击进入 PhotoSwipe 灯箱并左右切换图片时，页面的当前选中选项卡也会自动同步。

:::image-grid switcher
![方案一](/img/klara-kulikova-PgrSvkU1_4Y-unsplash.jpg)
![方案二](/img/mariola-grobelska-rxFb6meV3ck-unsplash.jpg)
![方案三](/img/pine-watt-2Hzmz15wGik-unsplash.jpg)
:::

> 提示：普通 `:::image-grid` 不带额外类名时也支持 2～4 列自适应排版，且容器内除了图片外同样支持嵌套 `<iframe>`（例如实况照片）。

## 文字环绕（image-float）

当希望图片靠左或靠右浮动、让正文段落自然环绕在图片周围时，可以使用 `:::image-float` 容器：

| 参数 | 说明 | 默认值 | 示例 |
| --- | --- | --- | --- |
| `left` / `right` | 图片浮动位置 | `left` | `:::image-float right` |
| `width=...`（简写 `w=`） | 浮动媒体区域宽度（支持 `px`、`%`、`rem`、`em`、`vw`、`ch`） | `42%` | `width=42%` |
| `max-width=...`（简写 `max=`） | 浮动媒体区域最大宽度 | `320px` | `max-width=320px` |
| `mobile-width=...`（简写 `m-width=` / `mw=`） | 移动端（≤ `640px`）专用宽度；设为 `100%` 时自动取消浮动并全宽居中显示 | 继承 `width` | `mobile-width=38%`、`mw=100%` |

> 也支持直接按顺序省略参数名简写，例如 `:::image-float right 42% 320px`。

### 使用方式

将图片放在容器开头，空一行后接需要环绕的正文段落（支持多段文字以及开头连续多张图片垂直堆叠）：

```markdown
:::image-float right width=42% max-width=320px
![右侧浮动示例](/img/squids-z-ShAHqWGOrRU-unsplash.jpg)

这里是环绕图片的文字段落……

第二段也会继续环绕，超过图片高度后自动恢复整行宽度。
:::
```

- **自动收束浮动**：包裹正文时，容器会建立独立的格式化上下文（`display: flow-root`），浮动不会泄漏到后续标题、表格或其他组件；同时也完整兼容 `editorialBreakout` 正文限宽排版。
- **移动端自适应环绕**：移动端默认保留浮动排版，同时通过 `calc(100% - 11em)` 自动为文字保留足够的阅读宽度并收紧图文间距；仅在极窄屏幕（≤ `360px`）下才自动取消浮动并转为上下排布。
- **独立模式**：如果容器内只放图片不写正文，则会作为独立浮动块让后续段落环绕。
- **原生特性兼容**：容器内的图片同样支持懒加载占位、图注、`<iframe>`（如实况照片）以及点击进入 PhotoSwipe 灯箱。

### 实际效果

:::image-float right width=42% max-width=320px
![右侧浮动示例](/img/squids-z-ShAHqWGOrRU-unsplash.jpg)

这是一个使用 `:::image-float right width=42% max-width=320px` 渲染的图文环绕示例。对于竖构图照片或局部配图，限制宽度并靠侧边浮动可以避免画面占据过高的纵向空间，让配图与文字说明紧密结合在一起。

随着文字继续向下延伸，在图片与图注底边以上的区域，段落会自动避开右侧媒体区并保持舒适的水平留白；当文字累计高度超过图片底部后，后续内容就会自然恢复整行宽度，呈现流畅的杂志式排版效果。

如果在较窄的移动设备上浏览本页，这张图片会自动取消浮动并以全宽显示在文字上方，无需为移动端单独编写额外语法。
:::

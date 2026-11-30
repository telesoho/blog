---
title: RuiC-PoseAtlas：姿势、衣装、人像三份参考
tags: [绘画, 人工智能, 开源]
layout: post
description:
comments: true
published: true
date: 2026-11-30 09:30:00 +0800
mermaid: false
mathjax: false
datacamp: false
---

画插画、画漫画，或者用 AI 出一张人，卡住的地方常常是参考不好找：这个动作侧面怎么转，衣服拆开是哪几件，同一张脸下一张还能不能对上。RuiC-PoseAtlas 把这三件事收成一个在浏览器里翻的参考站，分成姿势图鉴、衣装图鉴、人像图鉴。项目开源，界面有中文、英文、日文，在线就能查，也可以整仓放到自己电脑上。

用得上的人比较具体。插画和漫画作者拿它对动态和透视；做 AI 出图的人把姿势、衣服、脸拆开锁；做角色设定的人需要一套没有人体的衣服，往自己的角色上贴。姿势是去掉五官的灰色人台线稿，看的是体块、关节和镜头。衣服画面里没有人。人像是 AI 画的虚构角色。

## 三个图鉴

姿势图鉴收了 288 组姿态、1,439 张线稿，分成 4 个系列、26 个子类。机位有五种：正面、斜侧、侧面、俯视、仰视。每组 4 到 5 张，同一组的几个角度收在一张卡片里。大图页里，左右方向键换角度，上下方向键换到相邻的一组。原图是 900×1200 的 PNG，列表里先加载 300×400 的 JPEG 缩略图。

下面这张是「全身单人・标准系」里的一小段，界面上的短标签叫「标准全身」。前三张是 P019「站立・双臂上举伸展」的正面、斜侧、侧面，后面四张都是正面。

<p><img src="/assets/images/2026-11-30-ruic-poseatlas.markdown/pose-contact-sheet.png" alt="全身单人・标准系的七张灰色人台线稿：P019 的正面、斜侧、侧面，以及 P015、P001、P031、P061 的正面"><em>图：RuiC-PoseAtlas「全身单人・标准系」摘录。从左到右为 P019「站立・双臂上举伸展」的正面、斜侧、侧面，以及 P015「站立・对立式平衡・手扶腰」、P001「后仰坐・单膝立起」、P031「跪立・双手扶腿」、P061「蹲姿・手扶膝」的正面。来源：<a href="https://github.com/HRuiCcc/RuiC-PoseAtlas">RuiC-PoseAtlas</a>。</em></p>

衣装图鉴有 1,407 套没有人体的整身穿搭，按春、夏、秋、冬、内衣、派对、泳装、性感八类归档。每套都拆成了单品标签，颜色、材质、版型、鞋和配饰可以搜，中文、英文、日文关键词是通的。画面里没有人体，套到已有角色上可以省掉抠图。

人像图鉴有 1,499 张 AI 生成的虚构人像：脸部 893 张，造型 606 张。脸部是正面、干净背景，适合反复当作同一张角色脸；造型带服装和发型气质，适合补设定。可以按短发、中发、中长发、长发来筛。

站点面向成年创作者，其中有一部分内容偏暗示，未成年人不适合使用。

## 画画和生图时怎么用

顺序就一句：姿势定骨架，衣装定皮相，人像定脸。

手绘时先在姿势图鉴里定机位和重心。五个角度放在一起比：正面看肩和胯的宽度，侧面看头、胸、骨盆是不是在一条线上，俯视和仰视看镜头是压低还是抬高。骨架定了，再去衣装图鉴找一套气质接近的搭配，按标签把裙子、外套、鞋和配饰拆开画。角色要连续出现，就从人像图鉴的脸部分区定一张，后面几张都对着它。

丢进生图工具时也是这三张分开喂。姿势图管构图和四肢，衣装图管服装，人像图管脸。某一处不对，就只换对应的那一张；想把脸锁住，多轮都用同一张脸部图当角色参考。姿势页可以用地址直接打开某一组的某个角度，例如 [P019 的正面](https://hruiccc.github.io/RuiC-PoseAtlas/?lang=zh#pose=full_single_P019&angle=front)。

三个入口：

- [姿势图鉴](https://hruiccc.github.io/RuiC-PoseAtlas/)
- [衣装图鉴](https://hruiccc.github.io/RuiC-PoseAtlas/costume.html)
- [人像图鉴](https://hruiccc.github.io/RuiC-PoseAtlas/face.html)

页面顶部可以互跳，语言选择会记住。地址加上 `?lang=zh`、`en` 或 `ja`，可以指定打开时的语言。

## 离线怎么打开

页面是纯静态的，数据放在 JSON 里，浏览器要用 HTTP 去读。克隆之后在仓库根目录起一个静态服务：

```bash
git clone https://github.com/HRuiCcc/RuiC-PoseAtlas.git
cd RuiC-PoseAtlas
python3 -m http.server 8123 --bind 127.0.0.1
```

然后打开 `http://127.0.0.1:8123/`、`/costume.html` 和 `/face.html`。姿势原图大约 654 MB，会随仓库一起下来，第一次克隆要留一点时间。人像的全尺寸 PNG 大约 4.5 GB，没有放进仓库；需要离线原图时在项目里运行 `npm run fetch-faces`，在线看大图则从原站加载。

仓库克隆不方便的话，README 里有夸克网盘的三个压缩包：姿势库约 659 MB，服装库约 1.38 GB，脸库约 4.86 GB。地址是 <https://pan.quark.cn/s/d775c1471804?pwd=Ahcd>，提取码 `Ahcd`。

## 它是怎么做出来的

前端是 HTML、CSS，加上浏览器里的 ES Modules，运行时依赖为零，也不需要构建。三份数据分别是 `data/poses.json`、`data/costumes.json`、`data/faces.json`，筛选、搜索、卡片和大图都从这些文件来。界面文案和条目名称各有中文、英文、日文。部署就是静态托管：现在的在线站是 GitHub Pages，Cloudflare Pages、Netlify 或者自己的 Nginx 同样可以。

## 授权上的边界

代码、样式、脚本和文档是 MIT。图片和原始数据不在这份许可里，版权归原作者。

姿势和衣装可以用于创作，包括商用、修改和当参考，图片文件本身不能再分发、转载或转售。人像原站以 CC0 1.0 发布，可以商用，也可以改；原站同时希望不要转载图片文件。这个仓库只带了人像的浏览用缩略图，全尺寸原图按引用加载。全部图片都是 AI 生成的虚构素材。准备商用时，先读原站说明，再自己确认是否符合你要用的平台和当地规定。

素材来自三个原作。姿势是 [POSE-DB-01](https://ai-pose-gallery.pages.dev/)，衣装是 [COSTUME-DB-01](https://ai-costume-gallery.pages.dev/)，作者是 [ギア](https://x.com/giaaibusi)。人像是 [AIモデル顔データベース](https://ai-portrait-gallery.pages.dev/)，作者是 [あぎ](https://x.com/agi_aibusi)。RuiC-PoseAtlas 做的是数据整理、英文名称补全和前端重写，与原作者没有隶属关系。

项目仓库：<https://github.com/HRuiCcc/RuiC-PoseAtlas>。

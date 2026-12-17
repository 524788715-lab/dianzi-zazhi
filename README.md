# 电子杂志《泥土里生长出来的音乐》

一期广播节目（27 分钟）改编成的可翻页网页电子杂志：10 页、满幅配图、背景音乐、单页阅读模式。

- 阅读页（国内 CDN，推荐对外分享）：https://aka.doubaocdn.com/s/9HZJ8zrd6q
- GitHub Pages 入口：https://524788715-lab.github.io/dianzi-zazhi/

## 内容来源

原稿：FM106.9 普洱人民广播电台《旅行随身听》——《泥土里生长出来的音乐》。
配图为情境插图，非纪录片现场。

## 技术说明

- 翻页书引擎由本地技能「电子杂志」（dianzi-zazhi）生成，单文件 HTML + 图片 + 音频。
- 本仓库的 `index.html` 是入口壳页，内嵌阅读页；图片与音频托管在国内 CDN 上，以保证国内访问速度。
- 如需完全自托管，把 `pages/`、`thumbs/`、`audio/` 一并上传到本仓库，并把阅读页里的绝对地址改回相对路径即可。

## 改版

1. 修改文案与版面（本地 `_design/` 目录下的 `build_pages.py`、`mag.css`）。
2. 用无头 Chrome 逐页渲染为 1500×2120 图片。
3. 运行 `scripts/build_flipbook.py` 重新构建并导出 PDF。

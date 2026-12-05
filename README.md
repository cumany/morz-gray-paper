# 灰纸 · Gray Paper

Morz 第三方亮色主题：三张纸面照片 + 透印 + 宋体；换纸同时切换侧栏、标题栏、代码块、表格、引用与强调色的冷暖。

![preview](preview.webp)

## 背景与配色

| 背景 | 纸面 | 侧栏 / 标题栏 | 强调色 |
| --- | --- | --- | --- |
| 纸一 · 冷白 | paper-1 | 冷灰 | 蓝 #466286 |
| 纸二 · 暖褐 | paper-2 | 暖灰 | 红 #9A372A |
| 纸三 · 中性（默认） | paper-3 | 暖灰 | 红 #9A372A |

- 纸面只叠中性白（透印强度），不往照片上叠强调色。
- 标题栏、顶部工具栏、侧栏、正文共用同一张纸；移动端标题栏/顶部安全区也铺纸；大纲面板/浮动大纲卡也是纸面。
- 分屏两栏共用同一张纸；活动栏只用焦点线标出，不铺纯色底。
- 标题 h1–h6 字号逐级递减：h3 1.05em / h4 1em / h5 0.94em / h6 0.9em。
- 侧边栏：融合纸面（默认）/ 微区分 / 独立纸面。
- 正文字体：内置灰纸宋体（市场版内联 GB2312 子集，缺字回落系统宋体）/ 系统宋体。

## 安装

Morz → 设置 → 外观 → 主题市场，搜索「灰纸」安装；或把本目录放进 `<appDataDir>/themes`。

## 字体与授权

`gray-paper-serif.woff2` 是 **LXGW Neo ZhiSong Plus** 的重命名 WOFF2 衍生版：

- 原名：LXGW Neo ZhiSong Plus（https://github.com/lxgw/LxgwNeoZhiSong）
- 版权：Copyright (c) 2023-2026 LXGW；Information-technology Promotion Agency, Japan (IPA), 2003-2019
- 授权：IPA Font License 1.0，见 `LICENSE-IPA.txt`
- 衍生说明：按 IPA 3.1.4 改名，字体族 `Gray Paper Serif`；不修改字形
- 市场版 `theme.css` 内联的是按 GB2312 常用字裁剪的 WOFF2 子集（约 1.2 MB），保证 Web/PWA 也能离线显示；完整字体源文件 `gray-paper-serif.woff2` 也放在仓库里
- 替换原版：安装原版 LXGW Neo ZhiSong（Plus）后，主题字体栈会优先使用它；也可在主题设置里切系统宋体

## 纸面素材

纸面来自作者拍摄/处理的纸张照片，仅随本主题使用；不要单独再分发。

## 许可

主题 CSS、HTML 与文档：MIT（见 `LICENSE`）。字体：IPA Font License 1.0。纸面照片：© 2026 Cumany，随主题使用。

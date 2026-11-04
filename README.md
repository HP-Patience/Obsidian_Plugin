<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="Obsidian_Plugin：自用 Obsidian 插件源码">
</p>

<p align="center">
  <strong>自用的两个 Obsidian 插件源码：时间记录 Lubi 与 Mermaid 图表缩放查看器。</strong><br>
  各自独立构建，产物复制到 vault 的 `.obsidian/plugins` 目录即可启用。
</p>

<p align="center">
  <a href="https://github.com/HP-Patience/Obsidian_Plugin"><img src="https://img.shields.io/github/stars/HP-Patience/Obsidian_Plugin?style=flat-square&color=f2c14e" alt="GitHub stars"></a>
  <a href="https://github.com/HP-Patience/Obsidian_Plugin"><img src="https://img.shields.io/github/last-commit/HP-Patience/Obsidian_Plugin?style=flat-square&color=3ec6b0" alt="最近提交"></a>
  <a href="#插件"><img src="https://img.shields.io/badge/plugins-2-ff7a59?style=flat-square" alt="插件数：2"></a>
  <a href="https://github.com/HP-Patience/Obsidian_Plugin"><img src="https://img.shields.io/badge/for-Obsidian-8b93a1?style=flat-square" alt="适配平台"></a>
</p>

## 这是什么

个人使用的 Obsidian 插件源码集合。不发布到社区市场——社区市场要求一个仓对应一个插件，而这里放两个。

## 目录

| 目录 | 插件 | 作用 |
|---|---|---|
| `lubi/` | Lubi | 柳比歇夫时间记录：时间轴、周月年回顾、热力图 |
| `mermaid-zoom-viewer/` | Mermaid Zoom Viewer | Mermaid 图表点击放大与拖拽平移 |

## 构建

```bash
cd lubi && npm install && npm run build
cp main.js manifest.json styles.css <vault>/.obsidian/plugins/lubi/
```

`mermaid-zoom-viewer` 同理。构建产物（`main.js`）不入仓。

## 说明

仅供个人使用，没有做多语言与设置界面。API 版本跟随当前 Obsidian 稳定版。

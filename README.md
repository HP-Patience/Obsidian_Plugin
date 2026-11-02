# Obsidian_Plugin

个人使用的 Obsidian 插件源码集合。两个插件各自独立构建，产物复制到 vault 的 `.obsidian/plugins/<id>/` 即可使用。

> 仅供个人使用，不提交 Obsidian 社区插件市场（社区市场要求一个仓库只放一个插件，且 `manifest.json` 必须在仓库根目录）。

## 插件

| 目录 | 插件 ID | 版本 | 说明 |
|---|---|---|---|
| `lubi/` | `lubi` | 1.7.1 | Lubi · 柳比歇夫时间记录：每日记录、预计与实际对比、任务排期、周月年回顾 |
| `mermaid-zoom-viewer/` | `mermaid-zoom-viewer` | 1.0.0 | Mermaid Zoom Viewer：Mermaid 图表的缩放、平移与全屏查看 |

## 目录结构

```
Obsidian_Plugin/
├── lubi/
│   ├── manifest.json          # id / version / minAppVersion
│   ├── esbuild.config.mjs     # 构建配置
│   ├── package.json
│   ├── styles.css
│   ├── versions.json
│   └── src/core/              # color / curl / gantt / journal / metrics / migrate …
└── mermaid-zoom-viewer/
    ├── manifest.json
    ├── esbuild.config.mjs
    ├── styles.css
    └── versions.json
```

## 构建

两个插件都用 esbuild，构建方式一致：

```bash
# Lubi
cd lubi
npm install
npm run build        # 产出 main.js

# Mermaid Zoom Viewer
cd mermaid-zoom-viewer
npm install
npm run build        # 产出 main.js
```

## 安装到 vault

把构建产物复制到 vault 对应目录，然后在 Obsidian 设置 → 第三方插件里启用：

```bash
# 以 <vault> 为你的 Obsidian 库根目录
mkdir -p "<vault>/.obsidian/plugins/lubi"
cp lubi/main.js lubi/manifest.json lubi/styles.css "<vault>/.obsidian/plugins/lubi/"

mkdir -p "<vault>/.obsidian/plugins/mermaid-zoom-viewer"
cp mermaid-zoom-viewer/main.js mermaid-zoom-viewer/manifest.json \
   mermaid-zoom-viewer/styles.css "<vault>/.obsidian/plugins/mermaid-zoom-viewer/"
```

## 版本约定

改动插件后同步更新两处，保持一致：

1. 对应目录下的 `manifest.json` 里的 `version`
2. 根目录 `README.md` 上表的版本号

`lubi` 的 `versions.json` 用于记录「哪个插件版本需要哪个 Obsidian 版本」，升级 `minAppVersion` 时一并追加。

## 历史来源

两个目录通过 `git subtree` 导入，原始提交历史完整保留：

| 目录 | 原仓库 | 保留提交 |
|---|---|---|
| `lubi/` | HP-Patience/obsidian_task_kanban（`插件源码/lubi`） | 29 条 |
| `mermaid-zoom-viewer/` | HP-Patience/Mermaid-Zoom-Viewer | 15 条 |

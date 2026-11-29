# DDNet-Wiki-ZH

DDNet 中文 Wiki 内容

## 简介

本项目包含 [DDraceNetwork (DDNet)](https://ddnet.org/) 游戏的中文 Wiki 文档，涵盖游戏机制、技巧、地图制作等内容。

## 仓库结构

```
.
├── WIKI_MD/            # Markdown 格式的中文 Wiki 页面（81 篇，按 01-09 编号分类）
├── images/             # md 文件的图片
├── videos/             # md 文件的视频
└── README.md           # 本文件
```

## 内容如何进入站点

本目录是 `DDNet_Bind` 仓库中 `private/wiki` 的嵌套仓库，站点不会直接读取 Markdown，需要经过同步脚本编译：

```bash
# 在 DDNet_Bind 仓库根目录执行
python scripts/sync.py --wiki
```

脚本会把 Markdown 编译成 `public/data/wiki-pages.json`，并把图片、视频同步到 CDN。

## 远程仓库

本仓库托管在 GitHub，远程名统一为 `origin`：

| 平台   | 地址                                            |
| ------ | ----------------------------------------------- |
| GitHub | https://github.com/wuqie-xuanzhao/DDNet-Wiki-ZH |

```bash
# 推送到 GitHub
git push origin main
```

> 已不再使用 Gitee 镜像，`git push gitee` 不再有效。

## 许可证

内容来源于 DDNet 官方 Wiki，遵循相应开源协议。

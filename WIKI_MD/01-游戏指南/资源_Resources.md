---
title: "资源 Resources"
description: DDNet 和 Teeworlds 相关资源链接汇总，包括网站、代码工具、社区、教程和文档等各类资源
date: 2024-01-15
tags: ["资源", "工具", "社区", "教程", "文档"]
categories: ["游戏指南"]
---
> 来源: https://wiki.ddnet.org/wiki/Resources

这里会列出和 DDNet 或者 Teeworlds 相关资源链接，此页面主要摘录那些玩家自制或者发现的有趣内容。下面按照内容一致性或者相似性将它们分类。

---

## 网站

| 网站                                                 | 描述                                                          | 日期       |
| ---------------------------------------------------- | ------------------------------------------------------------- | ---------- |
| [k2d222](https://tw.thissma.fr/)                        | 地图协作编辑器（法）（[Github](https://github.com/k2d222/twwe)） | 2022-08-23 |
| [Patiga](https://mapview.patiga.eu)                     | 地图在线预览（[Gitlab](https://gitlab.com/Patiga/twgpu/)）       | 2022-05-22 |
| [Jupstar](https://aliveclan.de/ddnettest/DDNet.html)    | DDNet 网页版 (暂未联网)                                       | 2022-03-27 |
| [Jupstar](https://aliveclan.de/ddnettest/load_map.html) | 回放和地图提交网站                                            | 2022-03-27 |
| [Dante](https://github.com/teeframe/mods-repository)    | Teeworlds 的附加内容仓库                                      | 2022-03-04 |
| [NeXus](https://www.skins.tw/)                          | 皮肤及材质（Teeskins）                                        | 2019-10-02 |
| [MrCosmo](https://status.tw/)                           | Teeworlds 服务实况                                            | 2018-10-21 |
| [timakro](https://trashmap.ddnet.org/)                  | DDNet 地图临时测试平台（Trashmap）                            | 2015-07-09 |
| [DDNet](https://ddnet.org/skins/)                       | 官方皮肤数据库                                                | 2015-01-25 |
| [heinrich5991](https://heinrich5991.de/teeworlds/maps/) | 地图合集                                                      | 2013-08-28 |

---

## 代码工具与库

| 项目                                                                                 | 描述                                              | 语言       |
| ------------------------------------------------------------------------------------ | ------------------------------------------------- | ---------- |
| [DDNet 额外工具](Extra tools)                                                        | 官方额外工具                                      | C++        |
| [libtw2](https://github.com/heinrich5991/libtw2)                                        | 含有大量的库                                      | Rust       |
| [twmap](https://gitlab.com/Patiga/twmap)                                                | DDNet 地图代码 - Rust 库                          | Rust       |
| [twmap - Python 库](https://pypi.org/project/twmap/)                                    | Python 版本的 twmap                               | Python     |
| [twmap - Blender 接口](https://gitlab.com/Patiga/twmap-blender)                         | Blender 接口                                      | Python     |
| [teehistorian](https://gitlab.com/Zwelf/teehistorian)                                   | 历史分析器                                        | Rust       |
| [twgame](https://gitlab.com/Zwelf/twgame)                                               | Teehistorian 回放器                               | Rust       |
| [teemasterparser](https://github.com/edg-l/teemasterparser)                             | 专业分析器                                        | -          |
| [teestatus](https://github.com/edg-l/teestatus)                                         | 服务信息请求                                      | Rust       |
| [teeint](https://github.com/edg-l/teeint)                                               | Teeworlds 整型变量封装和解包工具                  | Rust       |
| [teeworlds](https://www.npmjs.com/package/teeworlds)                                    | 基于 npm.js 的 Javascript 版本的 Teeworlds 客户端 | Javascript |
| [Tee#](https://github.com/Matodor/TeeSharp/)                                            | C# 版本的 Teeworlds 客户端                        | C#         |
| [ddnet-skeleton](https://github.com/teeframe/ddnet-skeleton)                            | 提供运行在最新版本 DDNet 上的附加内容的框架       | -          |
| [DDNet friends Panel](https://extensions.gnome.org/extension/4965/ddnet-friends-panel/) | 利用 Gnome 展示好友在线情况                       | -          |

---

## 公开日志

| 文章                                                                                                                                                         | 作者            | 日期       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ---------- |
| [The teeworlds 0.7 网络协议](https://chillerdragon.github.io/teeworlds-protocol/)                                                                               | ChillerDragon   | 2022-11-01 |
| [添加 Vulkan 渲染器的 DDNet 合作游戏平台](https://www.phoronix.com/news/DDNet-Vulkan-Renderer)                                                                  | Michael Larabel | 2022-09-18 |
| [Dos 攻击记录更新](https://hookrace.net/blog/dos-attacks-update/)                                                                                               | deen            | 2022-05-16 |
| [支持 Vulkan 的在线 DDraceNetwork 平台](https://www.gamingonlinux.com/2022/04/online-platformer-ddracenetwork-gets-vulkan-support/)                             | Liam Dawe       | 2022-04-04 |
| [DDNet 2021年回顾](https://ddnet.org/news/ddnet-year-2021-in-review/)                                                                                           | deen            | 2021-12-16 |
| [Fuzzing game map parsers, part 1 - Teeworlds](https://mmmds.pl/fuzzing-map-parser-part-1-teeworlds/)                                                           | mmmds           | 2021-11-01 |
| [DoS 攻击记录](https://hookrace.net/blog/dos-attacks-against-online-game/)                                                                                      | deen            | 2021-09-27 |
| [如何创建 DDraceNetwork 本地或联网服务器](https://steamsplay.com/ddracenetwork-how-to-create-your-own-server-local-online/)                                     | SteamsPlay      | 2021-05-10 |
| [在 DDraceNetwork 中实现聊天命令](https://edgarluque.com/blog/chat-command-ddracenetwork)                                                                       | Ryozuki         | 2020-12-04 |
| [DDraceNetwork 代码习惯](https://edgarluque.com/blog/code-conventions-in-ddnet)                                                                                 | Ryozuki         | 2020-11-28 |
| [An intro to the DDraceNetwork 游戏源码](https://edgarluque.com/blog/intro-to-ddnet)                                                                            | Ryozuki         | 2020-11-03 |
| [DDraceNetwork 历史版本 1.0](https://www.rockybytes.com/ddracenetwork)                                                                                          | Baron Yeung     | 2020-08-27 |
| [五年了，免费开源游戏 DDraceNetwork 终于上架 Steam](https://www.gamingonlinux.com/2020/08/five-years-later-free-and-open-source-ddracenetwork-is-now-on-steam/) | Liam Dawe       | 2020-08-18 |
| [关于解冻一刻的剖析](https://heinrich5991.github.io/blog/blog/one-tick-unfreeze)                                                                                | heinrich5991    | 2019-09-28 |
| [DDNet 史](https://ddnet.org/forum.ddnet.org/viewtopic.php?f=3&t=1824)                                                                                          | deen            | 2015-07-16 |

---

## 玩家社区

### 英语社区

| 社区                    | 链接                                       | 日期       |
| ----------------------- | ------------------------------------------ | ---------- |
| Teeworlds Bridge Portal | [Discord](https://discord.gg/xCseeWhRSs)      | 2022-09-26 |
| skins.tw Discord        | [Discord](https://discord.gg/mTVQuEDzzc)      | 2020-10-31 |
| DDNet Reddit            | [Reddit](https://www.reddit.com/r/ddnet/)     | 2018-07-12 |
| Teeworlds Discord       | [Discord](https://discord.gg/teeworlds)       | 2018-01-28 |
| DDNet Discord           | [Discord](https://ddnet.org/discord)          | 2016-12-17 |
| DDNet Forum             | [Forum](http://forum.ddnet.org/)              | 2014-05-05 |
| Teeworlds Reddit        | [Reddit](https://old.reddit.com/r/teeworlds/) | 2011-08-02 |

### 中文社区

| 社区             | 链接                             | 日期       |
| ---------------- | -------------------------------- | ---------- |
| Teeworlds 中文站 | https://teeworlds.cn             | 2015-08-25 |
| QQ 频道          | [QQ](https://pd.qq.com/s/ap78k42wf) | -          |

### Discord 社区

**官方社区：**

- [DDNet](https://ddnet.org/discord)
- [Teeworlds](https://discord.com/teeworlds)

**其他社区：**

- [Teeworlds 数据](https://discord.gg/mTVQuEDzzc)
- [Kog](https://kog.tw/)
- [献祭模式（FNG）](https://discord.gg/3F7WaTW)
- [iCTF](https://discord.gg/R4dRmYq)
- [Bombay](https://discord.gg/fYaBTzY)
- [Race](https://discord.gg/UPrCmD2)
- [Official Infclass](https://discord.gg/vmsvj7H)
- [Vanilla pro scene](https://discord.gg/hjEKcZP)
- [zCatch](https://discord.gg/2fF5xmA)
- [Teeworlds friends](https://discord.com/invite/v8UtB7D)

---

## 文档

| 文档                                                                          | 描述                        | 日期       |
| ----------------------------------------------------------------------------- | --------------------------- | ---------- |
| [DDNet Doxygen Render](https://codedoc.ddnet.org/)                               | 每日更新                    | -          |
| [DDraceNetwork 问题汇总](https://docs.qq.com/doc/DWGFrV0xPRmVWVkla)              | 中文文档                    | -          |
| [wiki.teeworlds.cn](https://wiki.teeworlds.cn/ddnet)                             | 中文维基                    | -          |
| [Teeworlds 0.7 网络协议](https://chillerdragon.github.io/teeworlds-protocol/)    | ChillerDragon               | 2022-10-25 |
| [DDNet 绑定备忘录](https://gist.github.com/b3z/1f2175a221cfa3f62060b2374e3aa200) | b3z                         | 2020-11-26 |
| [ArchWiki - DDRaceNetwork](https://wiki.archlinux.org/index.php/DDRaceNetwork)   | RafaelFF                    | 2018-02-02 |
| [Teeworlds 技巧文档](https://github.com/heinrich5991/libtw2/tree/master/doc)     | heinrich5991                | 2015-09-02 |
| [游戏层方块解释](https://ddnet.org/explain/)                                     | Lady Saavik, Soreu, timakro | 2015-05-28 |
| [Teeworlds 文档](https://github.com/teeworlds/documentation)                     | -                           | 2013-08-12 |

---

## 与 DDRaceNetwork 相关的网站

| 网站         | 链接                                                     |
| ------------ | -------------------------------------------------------- |
| Steam 界面   | https://store.steampowered.com/app/412220/DDraceNetwork/ |
| SteamDB      | https://steamdb.info/app/412220/graphs/                  |
| speedrun.com | https://www.speedrun.com/ddracenetwork_ddnet             |
| PCGamingWiki | https://www.pcgamingwiki.com/wiki/DDraceNetwork          |
| IGDB         | https://www.igdb.com/games/ddracenetwork                 |
| Repology     | https://repology.org/project/ddnet/versions              |
| Wikidata     | https://www.wikidata.org/wiki/Q60566097                  |

---

## 教程

| 教程                                                                                        | 作者          | 日期       |
| ------------------------------------------------------------------------------------------- | ------------- | ---------- |
| [如何使用 DDRaceNetwork 地图编辑器](https://www.youtube.com/watch?v=t0ljtNtiijU)               | Nick Joy      | 2021-02-11 |
| [在简单图中你必须知道的技巧](https://www.youtube.com/watch?v=gp4wXgS3uO4)                      | Nick Joy      | 2021-03-01 |
| [DDRace 菜鸟训练营——第二章：速飞](https://www.youtube.com/watch?v=nqSCCxGYw1E)               | Aoe           | 2020-10-01 |
| [DDraceNetwork 教学——给新手玩家的基础引导](https://www.youtube.com/watch?v=Vu-nvldx8Sk)      | louis         | 2020-08-18 |
| [Teeworlds 程序运行](https://www.youtube.com/playlist?list=PLhJkqAQmOh5LyYOfnMy4PJB6CSZltQyTc) | ChillerDragon | 2020-03-19 |
| [DDRace 菜鸟训练营——第一章：动脑](https://www.youtube.com/watch?v=lZX7mNbeCM0)               | Aoe           | 2017-02-07 |
| [逐步制作 DDNet 地图](https://forum.ddnet.org/viewtopic.php?f=35&t=2419)                       | Index         | 2015-10-05 |
| [如何制作 DDRACE 地图](https://www.youtube.com/watch?v=UXZnF17TgEQ)                            | Aoe           | 2015-04-26 |
| [制作地图自动贴图教程](https://forum.ddnet.org/viewtopic.php?t=2428)                           | timakro       | 2014-10-28 |

---

## 另见

- [大事年表](Timeline)
- [DDRace](DDRace)

---

## 参考资料

---

## 小提示

- **地图工具**：使用 k2d222 的协作编辑器或 Patiga 的地图预览工具
- **皮肤资源**：官方皮肤数据库、skins.tw 社区皮肤站
- **测试平台**：Trashmap 用于临时测试地图
- **开发资源**：libtw2、twmap、teehistorian 等代码库
- **社区交流**：DDNet Discord、Teeworlds Discord、中文 QQ 频道
- **学习教程**：YouTube 上的 Nick Joy、Aoe、ChillerDragon 等作者的教程
- **技术文档**：codedoc.ddnet.org 每日更新的 API 文档

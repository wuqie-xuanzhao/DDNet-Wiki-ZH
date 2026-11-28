---
title: "客户端 API 接入"
description: "DDNet Workshop 面向游戏客户端与插件的只读数据接口：字段含义、拼装规则、缓存与版本策略"
date: "2026-11-28"
tags: ["API", "客户端", "QmClient", "资源目录", "Bind"]
categories: ["09-开发与接口"]
---

这组接口给游戏客户端、插件和第三方工具读取站点数据。全部是公开只读接口，不需要登录。

## 基础约定

- 前缀：`https://ddrace.cn/api/community`
- 响应信封：`{ "code": 0, "message": "ok", "data": ... }`，`code != 0` 时 `message` 可直接展示。
- 鉴权：无。写操作（投稿、审核）走 Cookie 会话，不属于本页范围。
- 缓存：目录接口返回 `Cache-Control: no-cache, must-revalidate` 与 `ETag`。请带上 `If-None-Match`，收到 `304` 时继续用本地副本。
- 限流：目录类接口共用 `120 次/分钟/IP`，超限返回 `429`。
- 跨域：目录接口返回 `Access-Control-Allow-Origin: *`，浏览器与插件均可直接读取。
- 版本：`/v1/meta` 的 `contract_version` 只在字段语义发生不兼容变化时递增。客户端应拒绝加载无法识别的版本。
- 文件域名：贴图走又拍云 CDN，Bind 的 cfg/txt/zip 与卡片截图由源站直出，见「文件托管与下载」。

## 端点总表

| 端点 | 用途 | 体积参考 |
| --- | --- | --- |
| `GET /v1/meta` | 版本、条目数、子接口地址 | 极小 |
| `GET /v1/textures` | 精简贴图源（推荐客户端使用） | 约 110 KB，gzip 约 23 KB |
| `GET /v1/assets` | 全量资源目录（含完整 URL） | 约 530 KB |
| `GET /v1/assets/{id}` | 单条资源 | 小 |
| `GET /v1/bind-cards` | Bind 工坊卡片 | 中 |
| `GET /v1/cfg-files` | cfg/txt/zip 下载分组 | 中 |
| `GET /v1/binds` | 社区 Bind 投稿（最多 200 条） | 小 |
| `GET /v1/contributors?limit=` | 名人堂聚合 | 小 |

## 接入顺序

客户端只要按这个顺序接，四步就能拿到全部数据：

1. **握手**：`GET /v1/meta`，读 `contract_version`；不是 `1` 就停止加载并提示升级客户端。
2. **贴图目录**：`GET /v1/textures`，按 `base` / `suffix` / `h` / `w` 拼地址（规则见下文），
   把 `ETag` 和响应体一起存到本地。
3. **Bind 卡片**：`GET /v1/bind-cards`，渲染 `title` / `tags` / `description` / `commandVariants`；
   卡片截图与 `fileUrl` 都按返回的绝对地址直接用。
4. **下载**：cfg/txt/zip 直接用 `/v1/cfg-files` 里的 `url`；不要自己拼服务器路径。

每次启动重复 2–3 步并带上 `If-None-Match`，`304` 就继续用本地缓存。

## /v1/meta

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "contract_version": 1,
    "version": "…",
    "count": 1371,
    "official": 1341,
    "community": 30,
    "generated_at": "2026-11-28T10:00:00Z",
    "assets_url": "/api/community/v1/assets",
    "textures_url": "/api/community/v1/textures",
    "textures_bytes": 112000,
    "static_url": "/data/assets-all.json"
  }
}
```

客户端启动时先读 `contract_version`，再用 `version` 判断是否需要重新拉目录。

## /v1/textures（推荐）

这是为客户端压缩过的贴图源：把重复的 URL 前缀、内部 id、下载数都去掉了。

```json
{
  "code": 0,
  "message": "ok",
  "data": {
    "base": "https://up.muui.cn/DDNet/assets/hash/",
    "suffix": "!/format/webp",
    "generated_at": "2026-11-28T10:00:00Z",
    "count": 1371,
    "assets": [
      { "id": "asset-…", "h": "db903f86b16e", "n": "#Whitney", "a": "confetti", "c": "HUD", "t": ["深色"] }
    ]
  }
}
```

### 字段字典

| 键 | 含义 |
| --- | --- |
| `id` | 稳定条目 id；用于增量合并与本地缓存键 |
| `h` | 内容哈希（SHA-256 前 12 位），用于校验下载文件 |
| `n` / `a` / `c` | 名称 / 作者 / 分类 |
| `t` | 标签，可能不存在 |
| `x` | 扩展名，仅非 png 时出现（目前只有 `map`） |
| `w` | 预览图哈希，仅预览无法由 `h` 推导时出现（`.map` 条目） |
| `u` | 完整下载地址，仅 `base` 不统一时出现 |
| `i` | 完整预览地址，仅无法按规则拼装时出现 |

### 拼装规则

```
文件名   = base + h + "." + (x 或 "png")
预览     = 文件名 + suffix
.map 条目 = base + w + ".png" + suffix
兜底     = 出现 u / i 时直接用该地址，不要再拼
```

**不要硬编码 `!/format/webp`。** 它只是 `suffix` 的当前取值；客户端应原样使用 `suffix`，这样以后换存储或换 CDN 不需要改客户端。

**不要对 `i` / `u` 再做任何拼接。** 完整地址已经包含全部参数。

### 实体层背景图

实体层背景图是「一张预览图 + 一个 `.map`」两个文件：

- 下载：`x = "map"` 的条目，`download` 地址由 `h` 推导。
- 预览：用 `w` 指向的预览图哈希拼装；没有 `w` 时用 `i`。
- 一个条目只会出现一次，两个地址共用一个 `id`。

## /v1/assets

完整目录，字段比贴图源多：

```json
{
  "id": "asset-…",
  "name": "#Whitney",
  "category": "HUD",
  "content_hash": "db903f86b16e",
  "image_url": "https://…/db903f86b16e.png!/format/webp",
  "download_url": "https://…/db903f86b16e.png",
  "author": "confetti",
  "downloads": 0,
  "preview_hash": "…"
}
```

`image_url` / `download_url` 都是完整地址，**原样使用**即可；不要再追加任何后缀。

## /v1/bind-cards

```json
{
  "binds": [
    {
      "id": "bind-…",
      "category": "控制",
      "title": "快速切换",
      "titleEn": "Quick switch",
      "tags": ["切换", "控制"],
      "description": "说明文本",
      "command": "bind x \"…\"",
      "commandVariants": ["bind x \"…\"", "bind y \"…\""],
      "variantLabels": ["方案 1", "方案 2"],
      "images": [{ "src": "https://…", "caption": "设置截图" }],
      "fileUrl": "https://…/x.cfg",
      "isBindable": true
    }
  ],
  "count": 54,
  "generated_at": "…"
}
```

- 卡片正文 `description` 使用站点的轻量语法，见 [[Bind 卡片书写规则]]。
- `tags` 最多 8 个。
- 默认过滤 `visibility=hidden` 的条目。
- 列表已经包含审核通过的社区投稿（id 形如 `bind-submission-12`），与工坊卡片同一套分类和排序，
  客户端不需要再单独拉 `/v1/binds`。
- 目录文件暂时读不到时返回 `503`，客户端保留上一次成功的列表即可。

## /v1/binds（社区投稿）

返回已通过审核的在线 Bind 与历史 cfg，最多 200 条：

```json
{
  "id": 12,
  "title": "…",
  "category": "控制",
  "description": "…",
  "author": "DYL",
  "tags": ["切换"],
  "bind_type": "text",
  "bind_variants": ["bind x \"…\""],
  "bind_variant_labels": ["方案 1"],
  "bind_image_url": "/api/community/bind-assets/12/…webp",
  "bind_images": [
    { "src": "/api/community/bind-assets/12/…webp", "caption": "…" }
  ],
  "bind_cfg_url": "/api/community/bind-assets/12/…cfg",
  "file_url": "…",
  "size_bytes": 123,
  "created_at": "…"
}
```

`bind_type=text` 表示在线卡片，`file` 表示随投稿上传的 cfg。`file_url` 在有附件时才非空。
`bind_images` 是完整列表（最多 8 张），`bind_image_url` 是第一张的快捷字段。

## 文件托管与下载

站点有两类文件源，**不要假设同一个前缀**：

| 内容 | 前缀 | 说明 |
| --- | --- | --- |
| 贴图、粒子、HUD（`assets`） | `https://up.muui.cn/DDNet/assets/hash/` | 又拍云 CDN，支持 `!/format/webp` 之类的图片处理后缀 |
| Bind 的 cfg/txt/zip、Bind 卡片截图 | `https://ddrace.cn/files/bind/` | 源站直出，**没有**图片处理后缀 |
| Wiki 图片与视频 | `https://ddrace.cn/files/wiki/` | 源站直出，视频支持 Range 拖动进度 |

Bind 文件的目录结构与仓库里的 `private/Bind/` 一一对应：

```
https://ddrace.cn/files/bind/Bind_指令工坊.cfg          # 工坊主文件
https://ddrace.cn/files/bind/<分类>/<文件>               # 分类下的 cfg/txt/zip
https://ddrace.cn/files/bind/Bind_全量包/<文件>          # 完整包
```

- 路径逐段做 URL 编码（中文、空格、`#` 都要编码），拼接时不要自行改写大小写。
- 主文件的规范名固定是 `Bind_指令工坊.cfg`，即使源文件名大小写不同。
- `/v1/cfg-files` 返回的 `url` 已经是完整地址，原样使用；不要在前面再拼 CDN 域名。
- 响应带 `ETag`、`Last-Modified`、`Accept-Ranges`，`Cache-Control: public, max-age=3600`；
  下载大 zip 支持断点续传。文件内容不变时可以用 `If-None-Match` 换 `304`。
- 返回 `404` 表示文件已改名或下架，不要长期缓存这个结果。
- `/files/bind/` 只镜像 `private/Bind` 的公开文件，`/files/wiki/` 只镜像 Wiki 的图片与视频，
  其余路径一律 404。

## 缓存与更新

1. 首次启动：`GET /v1/meta` → 判断 `contract_version` → `GET /v1/textures`。
2. 之后每次启动：把上次响应的 `ETag` 原样放进 `If-None-Match` 请求头。
   - `304 Not Modified`：响应没有 body，继续用本地缓存，不要再解析 `data`。
   - `200`：用新响应体整体替换本地缓存，并保存新的 `ETag`。
3. 目录每天最多主动刷新一次即可；审核通过的内容允许有几分钟延迟。
4. 缩略图按 `id` 缓存到本地，文件名建议 `<id>.webp`；`.map` 用 `w` 拼出的预览图单独存。
5. Bind 下载文件是 `Cache-Control: max-age=3600`，不要自行加长缓存；文件改名后旧地址会 `404`。

## 错误处理

| 状态 | 含义 | 建议 |
| --- | --- | --- |
| `503` | 目录正在生成或文件缺失 | 用本地缓存，稍后重试 |
| `429` | 触发限流 | 读 `Retry-After`，不要立即重试 |
| `304` | 内容未变 | 继续用缓存 |
| 其它 4xx/5xx | 请求或服务异常 | 记录 `message`，不要解析 `data` |

## 版本策略

- `contract_version` 只在字段语义发生不兼容变化时递增，客户端只认当前值。
- 新字段一律可选，客户端遇到未知字段应忽略而不是报错。
- 字段下线与语义变更都随 `contract_version` 一起发布，客户端按版本号整体切换。


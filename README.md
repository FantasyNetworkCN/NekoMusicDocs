# Neko歌姬计划 API 文档

### 使用本 API 需遵守本项目 LICENSE 协议，必须开源并保留 Neko歌姬计划 署名及源码链接！

#### 更新时间 2026年12月28日
## 概述

Neko歌姬计划提供完整的 RESTful API，支持音乐搜索、播放、用户认证、收藏、横屏分享视频生成等功能。所有 API 都基于 HTTP/HTTPS 协议，使用 JSON 格式进行数据交换。

**基础 URL:** `https://music.nekocore.cn`

> **请求限制：** `/api/*` 带来源频率限制，超频返回 `429`。

## 目录

- [认证说明](#认证说明)
- [响应文案语言](#响应文案语言)
- [服务端开源合规](#服务端开源合规)
- [用户相关 API](#用户相关-api)
- [NekoAuth 统一登录（服务端）](#24-nekoauth-统一登录服务端)
- [提交歌词报错](#25-提交歌词报错)
- [歌单相关 API](#歌单相关-api)
- [歌手相关 API](#歌手相关-api)
- [VIP 与价目 API](#vip-与价目-api)
- [音乐相关 API](#音乐相关-api)
- [流式人声 / 伴奏分离](#31-流式人声--伴奏分离)
- [听歌识曲 API](#听歌识曲-api)
- [歌曲评论 API](#歌曲评论-api)
- [分享视频渲染 API](#分享视频渲染-api)
- [外部音乐导入 API](#外部音乐导入-api)
  - [初始化 Apple Music 网页授权](#9-初始化-apple-music-网页授权)
  - [读取 Apple Music 资料库歌单](#10-读取-apple-music-资料库歌单)
  - [导入 Apple Music 歌单](#11-导入-apple-music-歌单)
  - [SSE 事件](#12-sse-事件)
- [一起听 API](#一起听-api)
- [法律文档 API](#法律文档-api)
- [错误码说明](#错误码说明)

---

## 认证说明

### 用户认证

所有需要用户登录的 API 都需要在请求头中包含用户 Token：

```
Authorization: <token>
```

Token 由 NekoAuth 在登录或注册成功后签发并返回给客户端，NekoMusic 只保存本地业务资料，不再保存用户 Token。

**Token 有效期:** 第一方登录默认 365 天；修改密码、管理员重置密码、账号停用、主动登出或 NekoAuth 吊销后立即失效。

## 响应文案语言

响应体的 `message` 字段（成功与失败响应均适用）会跟随请求头 `Accept-Language` 返回对应语言：

```
Accept-Language: zh-CN,zh;q=0.9
```

当前支持：`zh-CN`（简体中文，默认）、`zh-TW`（繁體中文）、`en`（English）、`ja`（日本語）、
`ko`（한국어）。

- 请求头里只有地区/脚本变体时按变体匹配：`zh-Hant*`、`zh-TW`、`zh-HK`、`zh-MO` → `zh-TW`；
  `zh-Hans*`、`zh-SG` 等 → `zh-CN`；`en-*`、`ja-*`、`ko-*` → 对应语言。
- 未提供、无法识别或不在支持列表内（如 `fr-FR`）时一律按 `zh-CN` 返回；`q=0` 的语言不参与选择。
- 仅 `message` 跟随语言变化：`success`、`data`、字段名、状态码与整体结构在所有语言下完全一致，
  客户端无需按语言分支解析。
- 例外：公开共享缓存接口 `GET /api/music/latest`、`GET /api/music/ranking` 的 `message` 固定为
  简体中文（这两条响应声明为 `public` 缓存，不按语言拆分缓存副本）。客户端不应依赖这两句文案。
- 错误分支请依据 HTTP 状态码与 `success` 判断，不要匹配 `message` 文案。

---

## 服务端开源合规

Android 与 PC 客户端允许在设置页切换“音乐连接源”。目标服务必须继续提供与本文档相同的 API，
并在基础 URL 下公开 AGPL 来源清单；客户端切换前会读取该清单并确认源码地址可访问。

### 1. 获取 AGPL 来源清单

**端点:** `GET /api/music/source`

兼容旧地址：`GET /.well-known/nekomusic-source.json`。客户端优先使用 `/api/music/source`。

**请求头:**

- 无需登录。
- `Accept: application/json`

**响应示例（成功）**

```json
{
  "success": true,
  "data": {
    "schema": "nekomusic-agpl-source/v1",
    "project": "NekoMusic",
    "license": "AGPL-3.0-only",
    "sourceUrl": "https://github.com/example/nekomusic",
    "licenseUrl": "https://www.gnu.org/licenses/agpl-3.0.html",
    "apiProtocol": 1
  }
}
```

**字段说明:**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `schema` | string | 固定为 `nekomusic-agpl-source/v1` |
| `project` | string | 固定为 `NekoMusic` |
| `license` | string | 固定为 `AGPL-3.0-only` |
| `sourceUrl` | string | 当前服务对应的公开 GitHub 仓库根地址；默认留空，由服务端管理员配置。客户端还会校验默认分支源码树 |
| `licenseUrl` | string | AGPL v3 许可证文本地址 |
| `apiProtocol` | integer | 当前客户端协议版本，固定为 `1` |

**响应示例（失败/未提供）**

```json
{
  "success": false,
  "message": "Not Found"
}
```

**状态码:**

- `200`：清单存在且可解析。
- `404`：目标服务未提供清单，客户端不得切换。
- `5xx`：目标服务暂时不可用，客户端不得切换。

**缓存:** 响应使用 `Cache-Control: public, max-age=60, must-revalidate`。

> 自建部署如果修改了服务端代码，必须把 `sourceUrl` 指向实际运行版本的公开 GitHub 仓库，
> 不能只指向未包含自身修改的上游仓库。非官方连接源会让客户端持续复核，任一检查失败都会
> 自动退回官方连接源并清除该非官方源的登录态。
>
> 仓库不能只有许可证或空壳占位文件：客户端要求默认分支包含许可证、后端核心 Java 源码、
> 前端入口与构建清单，并满足最低源码文件数量和总体积要求。

---

## 用户相关 API

> **账号与 Token 权威源：** 注册、登录、邮箱验证码、找回密码与改密全部由 NekoAuth 处理。NekoMusic 本地不保存用户密码、用户 Token、用户昵称或独立头像，只保存 NekoAuth `sub` 对应的 `auth_user_id`、邮箱快照和 VIP；昵称与头像在展示、搜索和通知场景中通过 NekoAuth 实时解析。
>
> 客户端通过 NekoAuth 登录页或扫码登录取得 Token。
>
> Web 使用 NekoAuth 写入的第一方父域共享会话直接恢复 NekoMusic 登录态，不使用 OIDC 授权码静默登录；Android 与 PC 等原生客户端仍使用服务端 OIDC 授权流程。NekoAuth 是昵称唯一权威源；注册与修改昵称都会写入 NekoAuth，NekoMusic 不保存昵称副本，展示时实时读取。

> **邮箱为可选资料：** 仅绑定手机号、未绑定邮箱的 NekoAuth 账号也能登录。登录、扫码领取、用户资料及用户搜索响应中的 `email` 未绑定时为 `""`；客户端应允许空字符串，不得据此判定登录失败。之后绑定或解绑邮箱，本地用户 `id`、收藏、歌单与会员资料保持不变。

### 6. 获取用户头像

**端点:** `GET /api/user/avatar/{userId}`

**路径参数:**
- `userId`: 用户 ID

**响应:** 图片文件（PNG/JPEG/GIF/WebP/BMP；默认头像为 Auth favicon ICO）。NekoMusic 保留原路径和响应语义，但图片由 NekoMusic 后端从 NekoAuth 的公开头像地址获取并原样返回。

**默认头像:** `GET /api/user/avatar/default` 同样保留，内容为 NekoAuth 站点的默认头像。

**状态码:** `200` 图片；`304` ETag 未变化；`502` NekoAuth 头像服务暂时不可用；`503` NekoAuth 地址未配置。

### 7. 获取收藏列表

**端点:** `GET /api/user/favorites`

**请求头:**
```
Authorization: <token>
```

**响应示例:**
```json
{
  "success": true,
  "favorites": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "maxQuality": "sq",
      "filename": "song.mp3",
      "coverPath": "/api/music/cover/1?v=..."
    }
  ]
}
```

**字段说明:**
- `maxQuality`: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）
- `coverPath`: 带封面版本的封面地址；客户端应直接使用该字段，不要自行丢弃 `v` 查询参数。
- 收藏列表不会因为曲目当前是否可播放而被删除；禁播曲目的收藏记录仍会正常返回。

### 8. 添加收藏

**端点:** `POST /api/user/favorites`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**

音乐 ID 二选一或可同时使用（会合并后按顺序 **去重** 再依次收藏）：

- `musicId`：单个音乐 ID（与旧版客户端兼容）
- `musicIds`：整数数组，一次收藏多首

至少需在合并去重后得到 **至少一个** 音乐 ID，否则返回 `400`。

```json
{
  "musicId": 1
}
```

批量收藏示例：

```json
{
  "musicIds": [1, 2, 3]
}
```

也可同时传 `musicId` 与 `musicIds`（重复 ID 只会收藏一次）。

收藏不受曲目播放状态影响：禁播曲目仍可加入收藏。重复提交已收藏的曲目按成功处理，不会新增重复记录。

**响应示例（成功，单首）:**
```json
{
  "success": true,
  "addedCount": 1,
  "message": "收藏成功"
}
```

**响应示例（成功，多首）:**
```json
{
  "success": true,
  "addedCount": 3,
  "message": "已收藏 3 首音乐"
}
```

**响应示例（部分失败，HTTP 400）:**  
当部分 ID 不存在或写入失败时，已成功收藏的仍会保留；响应包含未成功的 ID 列表。

```json
{
  "success": false,
  "addedCount": 1,
  "failedMusicIds": [99, 100],
  "message": "部分音乐未能收藏（曲目不存在或收藏失败），失败数量: 2"
}
```

`addedCount` 表示本次请求成功处理的曲目数量；已收藏后再次提交也计入成功，但不会产生重复收藏记录。

**状态码:**
- `200`：全部曲目处理成功（包含此前已收藏的曲目）
- `400`：请求缺少有效音乐 ID，或存在不存在的曲目 / 写入失败
- `401`：未登录或登录令牌无效
- `500`：未预期的服务端错误

### 9. 删除收藏

**端点:** `DELETE /api/user/favorites/{musicId}`

**请求头:**
```
Authorization: <token>
```

**路径参数:**
- `musicId`: 音乐 ID

**响应示例:**
```json
{
  "success": true,
  "message": "取消收藏成功"
}
```

### 10. 获取收藏歌单列表

**端点:** `GET /api/user/favorite-playlists`

**请求头:**
```
Authorization: <token>
```

**响应示例:**
```json
{
  "success": true,
  "playlists": [
    {
      "id": 1,
      "name": "我的歌单",
      "description": "这是我的歌单描述",
      "musicCount": 5,
      "createdAt": 1706500800000,
      "updatedAt": 1706501100000,
      "favoriteTime": 1706501400000,
      "creator": {
        "id": 1,
        "nickname": "昵称"
      }
    }
  ]
}
```

**说明:**
- `createdAt`, `updatedAt`, `favoriteTime` 为 Unix 时间戳（毫秒）
- 只返回当前用户收藏的歌单列表
- 按收藏时间倒序排列

### 11. 收藏歌单

**端点:** `POST /api/user/favorite-playlists`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**
```json
{
  "playlistId": 1  // 歌单 ID
}
```

**响应示例:**
```json
{
  "success": true,
  "message": "收藏歌单成功"
}
```

**响应示例（已收藏）:**
```json
{
  "success": false,
  "message": "收藏歌单失败或已收藏"
}
```

### 12. 取消收藏歌单

**端点:** `DELETE /api/user/favorite-playlists/{playlistId}`

**请求头:**
```
Authorization: <token>
```

**路径参数:**
- `playlistId`: 歌单 ID

**响应示例:**
```json
{
  "success": true,
  "message": "取消收藏歌单成功"
}
```

### 13. 获取收藏歌单内音乐

**端点:** `GET /api/user/favorite-playlists/{playlistId}`

**请求头:**
```
Authorization: <token>
```

**路径参数:**
- `playlistId`: 歌单 ID

**响应示例:**
```json
{
  "success": true,
  "music": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "maxQuality": "sq",
      "filename": "song.mp3",
      "position": 1
    }
  ]
}
```

**响应示例（未收藏）:**
```json
{
  "success": false,
  "message": "用户未收藏该歌单"
}
```

**说明:**
- 只有收藏过该歌单的用户才能查看歌单内的音乐
- `maxQuality`: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）
- 音乐按 position 字段升序排列

### 14. 获取每日推荐

**端点:** `GET /api/user/recommendations/daily`

**请求头:**
```
Authorization: <token>
```

**说明:**
- 该接口返回当前用户“今日推荐”列表。
- 推荐结果每日更新一次（UTC+8 每日 00:00）。
- 推荐列表**不会包含**用户已收藏曲目。
- 用户自建歌单、已收藏歌单中的曲目**可能入选**，但会降权排序，出现频率更低。

**响应示例:**
```json
{
  "success": true,
  "date": "2026-05-28",
  "count": 30,
  "data": [
    {
      "rank": 1,
      "musicId": 13751,
      "title": "天使ロード中…^_−☆",
      "artist": "三Z-STUDIO&HOYO-MiX",
      "album": "绝区零-天使加载中…^_−☆",
      "language": "日语",
      "tags": "二次元，日语，游戏",
      "maxQuality": "sq",
      "coverPath": "/api/music/cover/13751?v=...",
      "score": 4.93,
      "source": "rule",
      "reason": "基于收藏风格匹配"
    }
  ]
}
```

**字段说明:**
- `date`: 推荐结果所属日期（东八区）
- `count`: 返回条数
- `maxQuality`: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）
- `coverPath`: 带封面版本的封面地址；客户端应直接使用该字段。
- `source`: 推荐来源（当前固定为 `rule`，即规则召回与排序）
- `reason`: 推荐理由（用于前端展示）

### 16. 用户上传音乐

**端点:** `POST /api/user/upload`

**请求头:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**请求参数:**
- `title`: 歌曲标题（必填）
- `artist`: 歌手名称（必填）
- `language`: 语言（必填）
  - 可选值：中文、粤语、上海语、英文、日语、韩语、法语、德语、俄语、纯音乐
- `album`: 专辑名称（可选）
- `tags`: 标签（可选）
- `duration`: 音乐时长，单位秒（必填）
- `uploadUserId`: 上传用户ID（必填）
- `musicFile`: 音乐文件（必填，multipart/form-data）
  - 支持格式：MP3、FLAC、WAV、M4A/M4B/MP4（纯音频）、AAC、OGG/Vorbis、Opus、APE、WMA、AIFF、AC-3、E-AC-3、TrueHD、MLP、MKA/MKV（纯音频）、WebM（纯音频）、DTS、WavPack、CAF
  - 带实际视频轨的文件会被拒绝；服务端会按实际容器规范化保存扩展名
- `coverFile`: 封面图片文件（可选，multipart/form-data）
  - 支持格式：jpg, jpeg, png, gif, webp, bmp
- `lyricsFile`: 歌词文件（可选，multipart/form-data）
  - 支持格式：`.lrc`、`.neko`
  - `.lrc`：UTF-8 行级歌词，至少包含一行 `[mm:ss.xx]` 时间轴
  - `.neko`：UTF-8 编码的 `neko-v1` JSON，最大 1 MiB；`version` 必须为 `1`，`lines[]` 至少包含一行有效正文
  - `.neko` 的 `lines[]`、`words[]` 字段与「获取音乐信息」中的 `lyricsRich` 一致，时间单位均为毫秒
  - `.lrc` 中相邻两行时间戳相同且文本不同时，按「原文 + 翻译」处理：首行保留，第二行保存为 `{"翻译内容"}`；空白译文保存为 `{" "}`
  - 如果不提供歌词文件，系统会自动使用默认的空歌词文件

`.neko` 示例：

```json
{
  "version": 1,
  "lines": [
    {
      "startMs": 10000,
      "endMs": 14500,
      "text": "第一句歌词",
      "translation": "First line",
      "romanization": null,
      "background": false,
      "words": [
        { "startMs": 10000, "endMs": 10800, "text": "第一" },
        { "startMs": 10800, "endMs": 11600, "text": "句" },
        { "startMs": 11600, "endMs": 14500, "text": "歌词" }
      ]
    }
  ]
}
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "上传成功，等待审核",
  "data": {
    "id": 1,
    "status": "pending",
    "createdAt": "2026-02-12T16:30:00"
  }
}
```

**响应示例（重复音乐）:**
```json
{
  "success": false,
  "message": "已有重复音乐，请检查后重新上传"
}
```

**响应示例（未授权）:**
```json
{
  "success": false,
  "message": "未授权访问"
}
```

**说明:**
- 上传的音乐会进入待审核状态（`status: "pending"`）
- 管理员审核通过后，音乐会正式添加到音乐库；审核结束（通过或未通过）会给上传者写一条站内消息（`type` 为 `upload_approved` / `upload_rejected`，见「站内消息」），同时发送邮件通知
- 系统会自动检查是否有重复的音乐（相同的标题、歌手、专辑）
- 如果没有上传歌词文件，系统会自动创建一个空的歌词文件（no_lrc.lrc）
- 上传的文件会保存在 `user_upload/` 目录下，文件名格式为 `music_<timestamp>.<ext>`；正式入库后会迁移为曲库实际格式

**注意事项:**
- 标题、歌手、语言为必填项
- 音乐文件必须提供，且必须是受支持的纯音频格式
- 音乐时长可以手动输入；传 `0` 或留空时由服务端使用 FFmpeg 读取
- 封面和歌词文件是可选的
- 不支持写入内嵌标签的容器会使用站内独立封面文件，歌词仍保存在歌词库中
- 上传成功后，用户需要等待管理员审核才能在音乐库中看到上传的音乐

**前端集成示例:**
```javascript
async function uploadMusic(formData) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/upload', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${token}`
    },
    body: formData
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('音乐上传成功，等待审核');
    console.log('上传记录ID:', data.data.id);
    console.log('状态:', data.data.status);
  } else {
    console.error('音乐上传失败:', data.message);
  }
  return data;
}

// 使用示例
const formData = new FormData();
formData.append('title', '歌曲标题');
formData.append('artist', '歌手名称');
formData.append('language', '中文');
formData.append('album', '专辑名称');
formData.append('tags', '流行,华语');
formData.append('duration', 235); // 音乐时长（秒）
formData.append('uploadUserId', 0);
formData.append('musicFile', musicFileObject);
formData.append('coverFile', coverFileObject); // 可选
formData.append('lyricsFile', lyricsFileObject); // 可选

uploadMusic(formData);
```

### 19. 获取用户上传审核通过的音乐

**端点:** `GET /api/user/uploaded-music`

**请求头:**
```
Authorization: <token>
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "获取用户上传审核通过的音乐列表成功",
  "userId": 123,
  "musicList": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "language": "中文",
      "tags": "流行,华语",
      "fileFormat": "mp3",
      "maxQuality": "sq",
      "createdAt": "2026-02-16T10:00:00"
    }
  ],
  "total": 1
}
```

**响应示例（未登录）:**
```json
{
  "success": false,
  "message": "用户未登录或token无效"
}
```

**说明:**
- 此 API 需要登录才能访问
- 只返回当前用户上传的、审核通过的音乐列表
- 音乐按创建时间倒序排列（最新的在前面）
- 只包含审核状态为 `approved` 的音乐
- 每首音乐包含：
  - id, title, artist, album, duration
  - language, tags, fileFormat
  - maxQuality: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`
  - createdAt: 创建时间

**使用场景:**
- 个人中心展示用户上传的作品
- 用户查看自己的音乐库
- 统计用户上传的音乐数量

**前端集成示例:**
```javascript
async function getUserUploadedMusic() {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/uploaded-music', {
    method: 'GET',
    headers: {
      'Authorization': token
    }
  });
  
  const data = await response.json();
  if (data.success) {
    console.log(`获取到 ${data.total} 首审核通过的音乐:`, data.musicList);
    // data.musicList 是一个数组，包含用户上传的审核通过的音乐
    // 每首音乐包含完整的歌曲信息
  } else {
    console.error('获取用户上传音乐失败:', data.message);
  }
  return data;
}
```

---

### 20. 获取当前用户信息

**端点:** `GET /api/user/info`

**请求头:**
```
Authorization: Bearer <token>
```

客户端只需要在本地持久化 Token，昵称等资料启动时用本接口拉取，避免本地缓存过期。

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "获取用户信息成功",
  "data": {
    "user": {
      "id": 3,
      "nickname": "喵",
      "email": "neko@example.com",
      "createdAt": "2026-01-29 12:00:00",
      "isVip": false,
      "vipExpiresAt": null
    }
  }
}
```

`user` 字段与登录接口 `data.user` 完全一致，客户端可以直接复用解析逻辑。
`user.email` 为字符串，未绑定邮箱时返回 `""`；该情况仍返回成功响应。

**响应示例（未登录 / Token 失效）:**
```json
{
  "success": false,
  "message": "请先登录"
}
```

**状态码:** `401` 未登录或 Token 失效；`404` 用户不存在。

---

### 21. 扫码登录（客户端本机登录）

PC 端展示二维码，手机端（NekoMusic App）扫码确认后，PC 端自动登录。二维码 180 秒内有效，登录令牌只能被领取一次。

扫码登录建立的是**当前客户端自己的登录会话**，不会创建或注销 NekoAuth 浏览器会话，也不会影响 Web、其它手机或其它 PC 的登录状态。Android / PC 普通退出登录只调用 `POST /api/user/logout` 吊销当前客户端 Token；只有用户明确选择“退出所有设备”时才使用 NekoAuth 全局退出。

**流程:**

1. PC 端 `POST /api/user/qrlogin/create` 拿到 `sessionId` 与二维码图片并展示；
2. PC 端对 `GET /api/user/qrlogin/status` 建立 **SSE 长连接**，等待服务端推状态；
3. 手机端扫码后带**自己的用户 Token** 调 `POST /api/user/qrlogin/scan`，PC 端收到 `scanned`；
4. 用户在手机上确认（或拒绝）后调 `POST /api/user/qrlogin/confirm`；
5. PC 端收到 `confirmed` 状态帧后，用创建时拿到的 `deliveryKey` 调
   `POST /api/user/qrlogin/claim` 领取一次性 `token` 与用户信息，完成登录。

**二维码内容格式:**

```
nekomusic://qrlogin?sid=<sessionId>
```

客户端解析出 `sid` 即可，无需识别其余部分。

**客户端状态机:**

```text
pending → scanned → confirmed → 领取 token
                  ↘ canceled
pending / scanned → expired
```

`confirmed` 只表示手机端已同意，PC 端必须继续调用 21.3 才能完成登录。`canceled`、`expired` 或领取失败时，PC 端应停止状态流并提示用户重新生成二维码。

#### 21.1 创建扫码会话（无需登录）

**端点:** `POST /api/user/qrlogin/create`

**请求头:**

```
Content-Type: application/json
```

无请求体。

**响应示例:**
```json
{
  "success": true,
  "message": "ok",
  "data": {
    "sessionId": "32位URL安全随机串",
    "qrImage": "data:image/png;base64,...",
    "deliveryKey": "43位URL安全随机串",
    "expiresIn": 180
  }
}
```

**字段说明:**

| 字段 | 说明 |
|------|------|
| `sessionId` | 会话 ID，用于订阅状态 |
| `qrImage` | 服务端渲染好的二维码 PNG data URL，正中心已合成软件图标。客户端直接展示该图片即可，无需自行渲染 |
| `deliveryKey` | 一次性投递密钥，**只在创建响应里返回一次**：客户端保存在内存中，收到 `confirmed` 后回传本值调用 21.3 领取 `token`。不要写进二维码或 URL，也不要落盘、落日志、回显 |
| `expiresIn` | 二维码有效期（秒），固定 180 |

**说明:** 二维码由服务端渲染，`qrImage` 恒定返回；渲染失败时本接口返回 `500`。

> **破坏性变更（21.1）:** 响应不再返回 `qrContent`。客户端请直接展示 `qrImage`，不要再自行渲染二维码；
> 二维码内容 `nekomusic://qrlogin?sid=<sessionId>` 已编码在图片内，扫码端解码图片即可获得。

#### 21.2 订阅扫码状态（SSE，无需登录）

**端点:** `GET /api/user/qrlogin/status?sessionId=<sessionId>`

**响应类型:** `text/event-stream`

连接建立后立即推送一次当前状态，之后状态有变化就即时推送 `status` 事件；服务端每 15 秒发一次 `: ping` 心跳保活。终态（`confirmed` / `canceled` / `expired`）推送完成后连接自动关闭，无需客户端主动断开。

**事件示例:**
```
: connected

event: status
data: {"status":"pending"}

event: status
data: {"status":"scanned"}

event: status
data: {"status":"confirmed"}
```

**`data.status` 取值:** `pending`（等待扫码）、`scanned`（已扫码待确认）、`confirmed`（已确认）、`canceled`（已取消）、`expired`（会话不存在/已过期）。

> **`confirmed` 状态帧不再携带 `token`：** PC 端收到后须调用 `POST /api/user/qrlogin/claim`（见 21.3）
> 领取登录令牌，领取成功才算完成登录。

**说明:** 状态帧只播状态，`token` 一律通过 21.3 单独领取且只能领到一次。
`sessionId` 无效时在建流之前返回 JSON `400`。

#### 21.3 领取登录令牌（无需登录）

**端点:** `POST /api/user/qrlogin/claim`

**请求头:**

```
Content-Type: application/json
```

**请求体:**
```json
{
  "sessionId": "string",
  "deliveryKey": "string"
}
```

**说明:** 仅创建该会话的 PC 端可调用，`deliveryKey` 必须与创建响应（21.1）返回的一致。客户端在收到
`confirmed` 状态帧（21.2）后调用本接口领取登录令牌；令牌只会被成功领取一次，领取成功后会话立即失效。

**响应示例（领取成功）:**
```json
{
  "success": true,
  "message": "ok",
  "data": {
    "status": "confirmed",
    "token": "登录令牌",
    "user": {
      "id": 1,
      "nickname": "昵称",
      "email": "email@example.com",
      "createdAt": "2024-01-01T00:00:00",
      "isVip": false,
      "vipExpiresAt": null
    }
  }
}
```

领取成功时 `data.user.email` 允许为 `""`，表示未绑定邮箱，不影响 Token 的使用。

**响应示例（未领到令牌）:**
```json
{
  "success": true,
  "message": "ok",
  "data": { "status": "expired" }
}
```

**`data.status` 取值:** `confirmed`（领取成功，带 `token` 与 `user`）、`expired`（会话不存在、已过期、
已被领取，或 `deliveryKey` 不匹配）、`pending` / `scanned`（手机尚未确认，客户端可继续等待状态流）。

**状态码:** `200` 请求已处理（是否领到令牌看 `data.status`）；`400` 请求体缺 `sessionId` / `deliveryKey`
或格式错误；`500` 服务端暂时不可用。

> **破坏性变更（21.3）:** 登录 `token` 不再由 21.2 的状态帧下发，改由本接口领取。客户端需保存 21.1
> 返回的 `deliveryKey`，并在收到 `confirmed` 后新增一次本调用。

#### 21.4 标记已扫码（需登录）

**端点:** `POST /api/user/qrlogin/scan`

**认证:** 需要登录，`Authorization: <token>`

**请求体:**
```json
{
  "sessionId": "string"
}
```

**响应示例:**
```json
{
  "success": true,
  "message": "ok",
  "data": { "status": "scanned" }
}
```

**错误:** 会话不存在或已过期返回 `410`；二维码已被其他账号扫描返回 `409`。

#### 21.5 确认或拒绝登录（需登录）

**端点:** `POST /api/user/qrlogin/confirm`

**认证:** 需要登录，`Authorization: <token>`

**请求体:**
```json
{
  "sessionId": "string",
  "approve": true
}
```

**说明:** `approve` 省略时默认为 `true`；传 `false` 表示拒绝，PC 端会收到 `canceled`。

**响应示例:**
```json
{
  "success": true,
  "message": "ok",
  "data": { "status": "confirmed" }
}
```

---


### 22. 站内消息

评论回复等消息会写入收件箱。消息在服务端落库后即视为送达，**离线期间产生的消息不会丢失**：
客户端下次启动 / 回到前台时带上 `since` 补拉即可全部拿到，不依赖长连接。

> **客户端约定：未读数没有单独接口，也不要轮询。** 它只来自收件箱列表响应与实时通道的
> `ready` 帧。客户端需要做的是建立下面这条实时通道，并在启动 / 回到前台时按约定校准。

**端点:** `GET /api/user/notifications`

**请求头:**

```
Authorization: Bearer <token>
```

**查询参数:**

- `since`（可选）：只返回 id 大于该值的新消息，用于补拉离线期间的消息；客户端保存上次响应里的
  `latestId` 并在下次带入即可
- `before`（可选）：只返回 id 小于该值的更早消息，用于翻历史；与 `since` 互斥（同时传时以 `since` 为准）
- `limit`（可选）：单次返回条数，默认 20，最大 50

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "获取成功",
  "data": {
    "items": [
      {
        "id": 128,
        "type": "comment_reply",
        "title": "喵喵 回复了你在《Neko》下的评论",
        "body": "这首我也很喜欢",
        "link": "/detail/13751",
        "read": false,
        "createdAt": "2026-10-09 12:30:05",
        "actor": { "id": 42, "nickname": "喵喵" }
      }
    ],
    "unread": 3,
    "hasMore": false,
    "latestId": 128
  }
}
```

**响应示例（未登录）:**

```json
{ "success": false, "message": "请先登录" }
```

**字段说明:**

- `items`: 按 id 倒序（新的在前）
- `type`: 消息类型，`comment_reply`（有人回复了你的评论）、`playlist_import`（外部歌单导入结束）、`upload_approved`（上传的音乐审核通过）、`upload_rejected`（上传的音乐未通过审核）
- `title`: 文案已写明涉及的歌曲，形如「喵喵 回复了你在《歌名》下的评论」
- `link`: 站内跳转路径（如歌曲详情页），无跳转时为空字符串
- `read`: 是否已读；已读状态保存在服务端，多端一致
- `actor`: 触发消息的用户（可能缺省）
- `unread`: 当前未读总数（一次请求即可刷新红点）
- `hasMore`: 是否还有更早的消息；为 `true` 时用当前最旧一条的 `id` 作为下一次 `before`
- `latestId`: 本次返回中的最大 id；无数据时回显入参 `since`

**状态码:**

- `200`: 成功
- `401`: 未登录 / 令牌无效

---

**端点:** `GET /api/user/notifications/stream`

**请求头:** 无需（`EventSource` 无法自定义请求头，令牌改走查询参数）

**查询参数:**

- `token`（必填）：用户令牌，等价于 `Authorization` 头

**事件流（成功）:**

```
retry: 3000

event: ready
data: {"unread":3,"latestId":128}

id: 129
event: message
data: {"id":129,"type":"comment_reply","title":"喵喵 回复了你在《Neko》下的评论","body":"这首我也很喜欢","link":"/detail/13751","read":false,"createdAt":"2026-10-09 12:31:02","actor":{"id":42,"nickname":"喵喵"}}

: ping
```

- `ready`：连接建立（含自动重连）时下发一次，`data` 为 `{ "unread": <未读总数>, "latestId": <当前最大 id> }`
- `message`：新消息，`data` 为单个消息对象，字段与列表里 `items` 的单条一致；帧上的 `id` 即该消息 id
- 以 `:` 开头的行是保活心跳注释，客户端忽略即可

**客户端约定:**

- 消息落库即送达，**实时通道只是在线时的提前告知**；断开、重连、漏帧都不会丢消息，靠列表接口兜底
- 每个标签页共用一条连接即可（顶栏红点与消息中心共用），不要为每个组件各开一条
- 服务端到点会主动断开长连接，客户端依赖 `EventSource` 自动重连即可，不要自己写轮询兜底
- 每次收到 `ready`：用 `latestId` 与本地保存的最大 id 比较，前者更大就用 `since=<本地最大 id>` 调列表接口补拉漏掉的消息（服务端不重放历史帧）
- 未读数：以 `ready.unread` 为基准，收到未读的 `message` 时本地 +1，标记已读后用响应里的 `unread` 校准
- 同时建立的连接数有上限；达到上限返回 `429`（带 `Retry-After`），按提示稍后重试而不是立刻重连

**响应示例（失败）:**

```json
{ "success": false, "message": "请先登录" }
```

**状态码:**

- `200`: 成功（进入事件流）
- `401`: 未登录 / 令牌无效
- `429`: 连接数已达上限，需稍后重试

---

**端点:** `POST /api/user/notifications/read`

**请求头:**

```
Authorization: Bearer <token>
Content-Type: application/json
```

**请求体:**

```json
{ "ids": [128, 129] }
```

`ids` 为空数组或省略时表示**全部已读**。

**响应示例（成功）:**

```json
{ "success": true, "message": "已标记为已读", "data": { "updated": 2, "unread": 1 } }
```

**状态码:**

- `200`: 成功
- `400`: 请求格式错误
- `401`: 未登录 / 令牌无效

---

### 23. 用户登出

**端点:** `POST /api/user/logout`

**请求头:**
```
Authorization: Bearer <token>
```

Web 浏览器调用时还应允许携带同站 Cookie。无请求体。调用后该 access token 立即失效。
Web 共享会话还会撤销 NekoAuth 浏览器会话并清理父域共享 Cookie，使 Auth 与 NekoMusic 的第一方子域一起退出。
Android / PC 等原生客户端调用本接口只退出当前客户端，不会注销 Web 或其它设备。
客户端应同时清除本地保存的 Token 与用户资料；Web 请求封装必须允许携带 Cookie。

接口是幂等的：Token 已失效、或同一 Token 重复调用，都返回成功。客户端可以先调用本接口再清本地状态；
即使请求失败也应继续完成本地登出，不要因为登出请求失败而把用户留在已登录界面。
Web 本地 Token 已过期时仍可凭当前 NekoAuth 共享会话完成退出。

**响应示例（成功）:**
```json
{ "success": true, "message": "已退出登录" }
```

**响应示例（没有任何登录凭据）:**
```json
{ "success": false, "message": "请先登录" }
```

**状态码:** `200` 成功（含幂等重复调用）；`401` 未携带 Token 且没有可撤销的 Web 登录会话。

---

### 24. NekoAuth 统一登录（服务端）

Web、Android 与 PC 都通过 NekoAuth 完成统一登录与注册。
Web 只使用父域共享会话，不使用 OIDC 授权码；原生客户端使用由 NekoMusic 服务端发起的
OpenID Connect 授权码流程（机密客户端，PKCE S256）。

邮箱绑定和验证状态不作为 NekoMusic 登录条件；仅绑定手机号的账号可使用相同登录流程，
成功响应中的 `user.email` 为 `""`。账号资料修改仍统一在 NekoAuth 完成。

**昵称边界：** NekoAuth 是昵称唯一权威源。NekoMusic 的 MySQL 不保存昵称列，登录、SSO、资料页、
评论、通知、歌单、用户搜索与后台展示都读取 NekoAuth 返回的当前昵称。NekoMusic 的昵称修改接口只写
NekoAuth，不维护任何服务端昵称副本。

#### 24.1 Web 登录入口（无需登录）

**端点:** `POST /api/user/sso/login-entry`

**请求体:**

```json
{ "client": "web", "returnTo": "/favorites" }
```

**响应:**

```json
{ "success": true, "data": { "url": "https://auth.nekocore.cn/login?return_to=..." } }
```

**请求头:** 无需登录。

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `client` | 否 | 必须为 `web`；用于标识 Web 第一方登录入口 |
| `returnTo` | 否 | 登录成功后的站内相对路径，必须以单个 `/` 开头；默认 `/`。 |

前端拿到 `url` 后直接导航到 NekoAuth 登录页。登录成功后，NekoAuth 会在
`nekocore.cn` 父域写入共享会话，随后返回 `returnTo` 指定的 NekoMusic 页面。

**状态码:**

- `200`: 成功返回 NekoAuth 登录地址
- `400`: `returnTo` 不是合法站内相对路径
- `429`: 登录入口请求过于频繁
- `503`: NekoAuth 登录未启用或配置不完整

#### 24.2 同步 Web 登录态（无需登录）

**端点:** `POST /api/user/sso/shared-session`

**请求头:** 无需登录；浏览器必须允许携带 NekoAuth 写入的第一方 Cookie。

无请求体。客户端在应用启动、切换回前台或本地没有 NekoMusic Token 时调用。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "登录成功",
  "data": {
    "token": "<NekoMusic session token>",
    "returnTo": "/",
    "user": {
      "id": 1,
      "nickname": "昵称",
      "email": "email@example.com",
      "createdAt": "2024-01-01T00:00:00",
      "isVip": false,
      "vipExpiresAt": null
    }
  }
}
```

客户端应使用 `credentials: include`，并把响应中的 Token 写入本地会话存储。
该 Token 会随 NekoAuth 父域共享会话失效；当接口返回 `401` 时应清除本地登录态。
未绑定邮箱时 `data.user.email` 返回 `""`，共享会话同步仍成功。

**响应示例（失败）:**

```json
{ "success": false, "message": "未找到共享登录会话" }
```

**状态码:**

- `200`: 同步成功
- `401`: 浏览器没有有效的 NekoAuth 共享登录会话

#### 24.3 原生客户端 OIDC 发起登录

**端点:** `POST /api/user/sso/start`

**请求体:**

```json
{ "client": "android", "returnTo": "/" }
```

**请求头:** 无需登录。

`client` 仅支持 `android` 或 `pc`。服务端通过 OIDC 发现文档生成授权地址；
授权请求使用一次性 state、nonce 与 PKCE S256。Web 客户端不得调用此端点。

**状态码:** `200` 成功；`400` 参数不合法，或 Web 客户端尝试使用 OIDC 授权；`429` 请求过于频繁；
`503` NekoAuth 登录未启用或配置不完整。

#### 24.4 原生客户端授权回调

**端点:** `GET /sso/nekocore/callback`

**请求头:** 无需登录。该地址由 NekoAuth 应用登记并仅供原生客户端授权流程使用。

NekoAuth 应用登记和客户端回调使用 `/sso/nekocore/callback`。

**请求参数:** OIDC 回调由 NekoAuth 提供 `code` 与 `state`，授权失败时提供 `error`。

**响应示例（成功）:** `302`，跳转到站内完成页。

**响应示例（失败）:**
```json
{"success":false,"error":"authorization_failed","message":"NekoAuth 授权未完成"}
```

**状态码:** `302` 授权成功回到原生完成页；`400` 回调参数或会话无效；`403` 用户取消授权；`502` 授权服务异常；`503` 登录不可用。

成功时跳转到站内 HTTPS 完成页；Android / PC 完成页随后打开
`nekomusic://sso/complete?handoff=<一次性交接>`。深链中不得携带 access token。

#### 24.5 原生客户端领取 Token

**端点:** `POST /api/user/sso/claim`

**请求头:**

```
Content-Type: application/json
```

**请求体:**

```json
{ "handoff": "string" }
```

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "登录成功",
  "data": {
    "token": "<NekoAuth access token>",
    "returnTo": "/favorites",
    "user": {
      "id": 1,
      "nickname": "昵称",
      "email": "email@example.com",
      "createdAt": "2024-01-01T00:00:00",
      "isVip": false,
      "vipExpiresAt": null
    }
  }
}
```

**说明:**

- handoff 120 秒内有效，且只能成功领取一次；刷新完成页或重复提交会返回 `410`。
- 领取到的 token 后续放在 `Authorization: Bearer <token>` 请求头中。
- 响应使用 `Cache-Control: private, no-store`，token 不会写回 URL。
- 未绑定邮箱时 `data.user.email` 返回 `""`，仍可正常领取并使用 token。

**状态码:**

- `200`: 领取成功
- `400`: 请求体格式不正确
- `410`: handoff 不存在、已过期、已领取，或对应账号资料已不可用
- `429`: 登录尝试过于频繁；按 `Retry-After` 退避
- `502`: NekoAuth 暂时不可用
- `503`: NekoAuth 登录未启用或配置不完整

#### 24.6 NekoAuth 账号页面

**端点:** `GET /api/user/sso/portal-url?target=account|register|forgot-password`

**认证:** 无需登录。

**响应:**

```json
{
  "success": true,
  "message": "ok",
  "data": {
    "url": "https://auth.nekocore.cn/account"
  }
}
```

Web 在当前浏览器中打开该地址，Android 在应用内 WebView 中打开，PC 通过系统浏览器打开。
昵称、邮箱、密码、邮箱验证和登录设备均由 NekoAuth 账号中心维护；NekoMusic 资料页不再提供这些字段的编辑表单。

**状态码:** `200` 成功；`400` 不支持的目标；`429` 请求过于频繁；`503` NekoAuth 地址未配置。

#### 24.7 找回密码入口

**端点:** `POST /api/user/sso/password-reset-url`

**请求头:** 无需登录。浏览器直接导航即可。

**响应:** `200`，`data.url` 为 NekoAuth 的 `/forgot-password` 完整地址。前端随后直接导航。找回密码的人机验证码、邮箱验证码、发送冷却、
每日上限、新密码校验与旧 token 失效全部由 NekoAuth 处理。

**状态码:** `200` 成功；`503` NekoAuth 根地址未配置或暂时不可用。

### 25. 提交歌词报错

**端点:** `POST /api/lyrics/reports`

**请求头:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**请求体:**
- `musicId`: 音乐 ID（必填）
- `content`: `neko-v1` 歌词 JSON 的字符串形式（必填）
- `note`: 补充说明（可选，最多 500 个字符）

`content` 中的 `lines[]` 字段与 `GET /api/music/info/{id}` 返回的
`lyricsRich.lines[]` 一致；客户端应序列化为字符串后提交：

```json
{
  "musicId": 19422,
  "content": "{\"version\":1,\"lines\":[{\"startMs\":0,\"endMs\":4000,\"text\":\"歌词内容\",\"translation\":\"翻译内容\",\"romanization\":null,\"background\":false,\"words\":[{\"startMs\":0,\"endMs\":1000,\"text\":\"歌词\"}]}]}",
  "note": "修正了第二行歌词并补全逐字时间轴"
}
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "歌词报错已提交，等待管理员审核",
  "data": {
    "id": 12,
    "status": "pending"
  }
}
```

**响应示例（已有待审核报错）:**
```json
{
  "success": false,
  "message": "你对这首歌已有待审核的歌词报错"
}
```

**说明:**
- 提交后不会立即修改正式歌词，必须经管理员审核通过。
- 同一用户对同一歌曲同时只能存在一条待审核报错。
- 可以修改原文、翻译，也可以补充或调整逐字/逐词时间片段。

**状态码:** `200` 提交成功；`400` 参数或歌词格式无效；`401` 未登录；`404` 歌曲不存在；`409` 已有待审核报错；`500` 服务端错误。

---

## 歌单相关 API

- [搜索歌单](#1-搜索歌单)
- [获取歌单详情](#2-获取歌单详情)
- [获取歌单音乐列表](#3-获取歌单音乐列表)
- [创建歌单](#4-创建歌单)
- [获取歌单列表](#5-获取歌单列表)
- [更新歌单](#6-更新歌单)
- [删除歌单](#7-删除歌单)
- [添加音乐到歌单](#8-添加音乐到歌单)
- [从歌单中移除音乐](#9-从歌单中移除音乐)
- [歌单权限说明](#歌单权限说明)

### 1. 搜索歌单

**端点:** `POST /api/playlists/search`

**无需登录**

**请求头:**
```
Content-Type: application/json
```

**请求体:**
```json
{
  "query": "string"  // 搜索关键词
}
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "搜索成功",
  "total": 2,
  "results": [
    {
      "id": 1,
      "userId": 1,
      "name": "我的歌单",
      "description": "这是我的歌单描述",
      "musicCount": 5,
      "createdAt": "2026-01-29 12:00:00",
      "updatedAt": "2026-01-29 12:05:00",
      "firstMusicId": 1,
    },
    {
      "id": 2,
      "userId": 2,
      "name": "流行音乐",
      "description": "收藏的流行歌曲",
      "musicCount": 10,
      "createdAt": "2026-01-28 10:00:00",
      "updatedAt": "2026-01-28 10:00:00",
      "firstMusicCover": "/api/user/avatar/default"
    }
  ]
}
```

**响应示例（失败）:**
```json
{
  "success": false,
  "message": "缺少搜索关键词"
}
```

**说明:**
- 此 API **无需登录**即可访问
- 搜索关键词会匹配歌单名称和描述
- 返回结果按创建时间倒序排列
- 每个结果包含：
  - 歌单基本信息（id, name, description, musicCount, createdAt, updatedAt）
  - 第一首音乐的 ID（firstMusicId）
  - 第一首音乐的封面 URL（firstMusicCover）
  - 如果歌单没有音乐，firstMusicCover 为默认头像 `/api/user/avatar/default`

**注意事项:**
- 搜索关键词不能为空
- 搜索是模糊匹配，使用 `LIKE %keyword%`
- 使用 POST 方式，参数在请求体中传递

### 2. 获取歌单详情

**端点:** `GET /api/playlist/{id}`

**路径参数:**
- `id`: 歌单 ID

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "获取歌单详情成功",
  "playlist": {
    "id": 1,
    "userId": 1,
    "name": "我的歌单",
    "description": "这是我的歌单描述",
    "musicCount": 5,
    "createdAt": "2026-01-29 12:00:00",
    "updatedAt": "2026-01-29 12:05:00"
  }
}
```

**响应示例（歌单不存在）:**
```json
{
  "success": false,
  "message": "歌单不存在"
}
```

**说明:**
- 此 API **无需登录**即可访问
- 任何用户（包括未登录用户）都可以查看歌单的基本信息
- 返回的歌单信息包含 `userId` 字段，可以识别歌单的创建者

### 3. 创建歌单

**端点:** `POST /api/user/playlist/create`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**
```json
{
  "name": "string",          // 歌单名称 (必填)
  "description": "string"   // 歌单描述 (可选)
}
```

**参数限制:**
- `name`: 长度不能超过 255 个字符
- `description`: 长度不能超过 500 个字符

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "歌单创建成功",
  "playlist": {
    "id": 1,
    "name": "我的歌单",
    "description": "这是我的歌单描述",
    "musicCount": 0,
    "createdAt": "2026-01-29 12:00:00",
    "updatedAt": "2026-01-29 12:00:00"
  }
}
```

**响应示例（失败）:**
```json
{
  "success": false,
  "message": "歌单名称不能为空"
}
```

### 4. 获取歌单列表

**端点:** `GET /api/user/playlists`

**请求头:**
```
Authorization: <token>
```

**响应示例:**
```json
{
  "success": true,
  "message": "获取歌单列表成功",
  "isVip": false,
  "vipExpiresAt": null,
  "playlists": [
    {
      "id": 1,
      "userId": 1,
      "name": "我的歌单",
      "description": "这是我的歌单描述",
      "musicCount": 5,
      "createdAt": "2026-01-29 12:00:00",
      "updatedAt": "2026-01-29 12:05:00"
    }
  ]
}
```

**说明:** 此 API 只返回当前登录用户创建的歌单列表，歌单按创建时间倒序排列。每个用户只能看到自己创建的歌单，不会看到其他用户的歌单。响应 JSON **根级**还包含当前用户的会员信息：`isVip`（布尔）、`vipExpiresAt`（会员到期时间，ISO-8601；非会员或无到期记录时为 `null`），便于客户端与登录接口字段对齐。

**注意事项:**
- 此 API 需要登录才能访问
- 只返回当前用户的歌单，不会混合其他用户的歌单
- 如果要查看其他用户的歌单，请使用 `GET /api/playlist/{id}` API
- 歌单按创建时间倒序排列（最新的在前面）

### 5. 更新歌单

**端点:** `POST /api/user/playlist/update`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**
```json
{
  "id": 1,                   // 歌单 ID (必填)
  "name": "string",          // 歌单名称 (必填)
  "description": "string"   // 歌单描述 (可选，不修改则不传此字段或传null)
}
```

**参数说明:**
- `id`: 歌单 ID（必填），必须是当前用户创建的歌单
- `name`: 歌单名称（必填），长度不能超过 255 个字符
- `description`: 歌单描述（可选），长度不能超过 500 个字符
  - 如果只想修改描述，仍需传递 `name` 字段（使用当前名称）
  - 如果不修改描述，可以不传此字段或传 `null`

**使用场景:**
1. **同时修改名称和描述**：传递所有字段
2. **只修改描述**：传递 `id`、`name`（当前值）和新的 `description`
3. **只修改名称**：传递 `id` 和新的 `name`，不传 `description`

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "歌单更新成功",
  "playlist": {
    "id": 1,
    "name": "更新的歌单名称",
    "description": "更新的描述",
    "musicCount": 5,
    "createdAt": "2026-01-29 12:00:00",
    "updatedAt": "2026-01-29 12:10:00"
  }
}
```

**响应示例（权限错误）:**
```json
{
  "success": false,
  "message": "无权限修改此歌单"
}
```

**说明:** 只有歌单的创建者（user_id 匹配）才能更新歌单信息。

### 6. 删除歌单

**端点:** `POST /api/user/playlist/delete`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**
```json
{
  "id": 1  // 歌单 ID (必填)
}
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "歌单删除成功"
}
```

**响应示例（权限错误）:**
```json
{
  "success": false,
  "message": "无权限删除此歌单"
}
```

**说明:**
- 只有歌单的创建者（user_id 匹配）才能删除歌单
- 删除歌单会级联删除 `playlist_music` 表中的所有关联记录
- 此操作不可恢复

### 7. 获取歌单音乐列表

**端点:** `GET /api/user/playlist/music/{playlistId}`

**请求头:**
```
Authorization: <token>
```

**路径参数:**
- `playlistId`: 歌单 ID

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "获取歌单音乐列表成功",
  "playlistId": 1,
  "total": 5,
  "musicList": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "fileFormat": "mp3",
      "language": "中文",
      "maxQuality": "sq",
      "playable": true,
      "position": 1,
      "addedAt": "2026-01-29 12:00:00"
    }
  ]
}
```

**响应示例（歌单不存在）:**
```json
{
  "success": false,
  "message": "歌单不存在"
}
```

**说明:**
- 音乐列表按照 `position` 字段升序排列
- 返回的音乐信息包含完整的歌曲详情和添加时间
- `maxQuality`: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）
- `playable`: 当前请求身份下是否允许播放。未登录、token 无效或普通用户按普通用户处理；禁播曲目不会被自动移出歌单，返回 `false` 时客户端必须置灰，并禁止播放、下载或转存
- 此 API **无需登录**即可访问（后端已移除 token 验证）
- 任何用户（包括未登录用户）都可以查看歌单内容

### 8. 添加音乐到歌单

**端点:** `POST /api/user/playlist/music/add`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**

`playlistId` 必填。音乐 ID 二选一或可同时使用（会合并后按顺序 **去重** 再依次添加）：

- `musicId`：单个音乐 ID（与旧版客户端兼容）
- `musicIds`：整数数组，一次添加多首

至少需在合并去重后得到 **至少一个** 音乐 ID，否则返回 `400`。

```json
{
  "playlistId": 1,
  "musicId": 1
}
```

批量添加示例：

```json
{
  "playlistId": 1,
  "musicIds": [1, 2, 3]
}
```

也可同时传 `musicId` 与 `musicIds`（重复 ID 只会添加一次）。

**响应示例（成功，单首）:**
```json
{
  "success": true,
  "addedCount": 1,
  "message": "音乐添加到歌单成功"
}
```

**响应示例（成功，多首）:**
```json
{
  "success": true,
  "addedCount": 3,
  "message": "已向歌单添加 3 首音乐"
}
```

**响应示例（部分失败，HTTP 400）:**  
当请求中部分 ID 已在歌单中或添加失败时，已成功添加的仍会生效；响应包含未成功的 ID 列表。

```json
{
  "success": false,
  "addedCount": 1,
  "failedMusicIds": [99, 100],
  "message": "部分音乐未能添加到歌单（已存在或添加失败），失败数量: 2"
}
```

**响应示例（全部失败）:**
```json
{
  "success": false,
  "message": "音乐添加到歌单失败或音乐已存在于歌单中"
}
```

**响应示例（权限错误）:**
```json
{
  "success": false,
  "message": "无权限修改此歌单"
}
```

**说明:**
- 只有歌单的创建者才能添加音乐到歌单
- 若传入的某个 ID 已在歌单中或添加失败，接口返回 `400`，`failedMusicIds` 列出失败的 ID；此前已成功添加的曲目不会回滚
- `musicIds` 必须是 JSON 数组，否则会返回 `400` 及相应提示
- 每首音乐会自动添加到歌单**最上面**（position = 1）；批量时按去重后的顺序逐首添加，与逐次调用单首添加效果一致（数组中**靠后的 ID** 最终在列表更靠前）
- 添加成功后会自动更新歌单的 `musicCount` 字段

### 9. 从歌单中移除音乐

**端点:** `POST /api/user/playlist/music/remove`

**请求头:**
```
Authorization: <token>
Content-Type: application/json
```

**请求体:**

`playlistId` 必填。音乐 ID 二选一或可同时使用（会合并后按顺序 **去重** 再依次移除）：

- `musicId`：单个音乐 ID（与旧版客户端兼容）
- `musicIds`：整数数组，一次移除多首

至少需在合并去重后得到 **至少一个** 音乐 ID，否则返回 `400`。

```json
{
  "playlistId": 1,
  "musicId": 1
}
```

批量移除示例：

```json
{
  "playlistId": 1,
  "musicIds": [1, 2, 3]
}
```

也可同时传 `musicId` 与 `musicIds`（重复 ID 只会移除一次）。

**响应示例（成功，单首）:**
```json
{
  "success": true,
  "removedCount": 1,
  "message": "音乐从歌单中移除成功"
}
```

**响应示例（成功，多首）:**
```json
{
  "success": true,
  "removedCount": 3,
  "message": "已从歌单中移除 3 首音乐"
}
```

**响应示例（部分失败，HTTP 400）:**  
当请求中部分 ID 不在歌单中或移除失败时，已成功移除的仍会生效；响应包含未成功的 ID 列表。

```json
{
  "success": false,
  "removedCount": 1,
  "failedMusicIds": [99, 100],
  "message": "部分音乐未能从歌单中移除（不在歌单中或移除失败），失败数量: 2"
}
```

**响应示例（权限错误）:**
```json
{
  "success": false,
  "message": "无权限修改此歌单"
}
```

**说明:**
- 只有歌单的创建者才能从歌单中移除音乐
- 若传入的某个 ID 不在歌单中或移除失败，接口返回 `400`，`failedMusicIds` 列出失败的 ID；此前已成功移除的曲目不会回滚
- `musicIds` 必须是 JSON 数组，否则会返回 `400` 及相应提示
- 移除音乐后会自动重新排序剩余音乐的 position（删除位置之后的 position - 1）；多首时按去重后的顺序逐首移除，与逐次调用单首移除效果一致
- 移除成功后会自动更新歌单的 `musicCount` 字段

### 10. 获取推荐歌单

**端点:** `GET /api/playlists/recommended`

**请求头（可选）:**
```
Authorization: <token>
```

未携带令牌时返回面向游客的热门精选；携带有效令牌时返回基于当前用户兴趣的个性化推荐。传入无效令牌会返回 `401`。

**查询参数:**
- `refresh`（可选）：`true` 或 `1` 时触发换一批，最多返回 5 个歌单

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "推荐歌单获取成功",
  "generatedAt": "2026-11-08T10:30:00Z",
  "personalized": true,
  "count": 5,
  "data": [
    {
      "rank": 1,
      "id": 42,
      "userId": 9,
      "name": "深夜华语电台",
      "description": "适合夜晚循环的华语歌单",
      "musicCount": 36,
      "source": "personalized",
      "reason": "根据你的音乐口味推荐",
      "exploration": false,
      "creator": {
        "id": 9,
        "nickname": "Neko"
      },
      "coverUrls": [
        "/api/music/cover/13751",
        "/api/music/cover/13749",
        "/api/music/cover/13740",
        "/api/music/cover/13733"
      ],
      "firstMusicCover": "/api/music/cover/13751"
    }
  ]
}
```

**响应示例（无效令牌）:**
```json
{
  "success": false,
  "message": "登录凭证无效"
}
```

**字段说明:**
- `personalized`: 本次是否为登录用户个性化推荐
- `count`: 返回歌单数量；站内可用歌单不足时为 `0` 到 `5`
- `source`: `personalized`（个性化）或 `popular`（游客热门）
- `reason`: 可直接展示给用户的推荐理由
- `exploration`: 是否为本次刷新引入的探索位
- `coverUrls`: 最多 4 张曲目封面路径
- `firstMusicCover`: 首张封面路径，可直接用于单图卡片

**状态码:**
- `200`：获取成功
- `401`：携带了无效令牌
- `503`：推荐服务暂不可用

**说明:**
- 接口每次请求实时生成推荐，响应使用 `Cache-Control: private, no-store`，不会返回服务端缓存结果。
- 刷新会保留高置信推荐并更换部分探索位；客户端应使用 `cache: "no-store"` 重新请求。

---
## 歌单权限说明

### 权限规则

| 操作 | 权限要求 |
|------|---------|
| 搜索歌单 | 无需登录（任何用户都可以搜索） |
| 获取歌单详情 | 无需登录（任何用户都可以查看） |
| 查看歌单列表 | 任何登录用户（只返回自己的歌单） |
| 查看歌单内容 | 无需登录（任何用户都可以查看歌单中的音乐） |
| 获取推荐歌单 | 无需登录；登录后返回个性化推荐 |
| 创建歌单 | 任何登录用户 |
| 更新歌单 | 只有歌单的创建者 |
| 删除歌单 | 只有歌单的创建者 |
| 添加音乐到歌单 | 只有歌单的创建者 |
| 从歌单中移除音乐 | 只有歌单的创建者 |

### 权限验证

- **查看权限**：所有用户（包括未登录用户）都可以搜索歌单、查看歌单详情和歌单内容，无需额外权限验证
- **歌单列表**：登录用户只能看到自己创建的歌单，不会看到其他用户的歌单
- **修改权限**：所有修改和删除操作都会验证用户是否是歌单的创建者（通过 token 识别用户身份）
- 如果用户尝试修改或删除不属于自己的歌单，服务器会返回 `403 Forbidden` 状态码和相应的错误信息

---

## VIP 与价目 API

公开接口用于**展示**当前在售会员套餐与时长价格；会员开通请在站内「会员中心」完成。下方补充了客户端实际使用的购买下单接口，后台管理接口不在本文档公开范围。

### 1. 查询 VIP 价目表（无需登录）

**端点:** `GET /api/vip/pricing`

**响应示例:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "months": 0,
      "days": 7,
      "priceYuan": 2.99,
      "sortOrder": 0,
      "updatedAt": "2026-05-15T12:00:00+08:00"
    }
  ]
}
```

**字段说明:**

| 字段 | 说明 |
|------|------|
| `months` / `days` | 套餐时长（月 + 天），至少一项大于 0 |
| `priceYuan` | 价格（人民币元） |
| `sortOrder` | 展示顺序（数值越小越靠前，以服务端为准） |
| `updatedAt` | 该行最近更新时间（东八区 ISO-8601 带偏移） |

### 2. 发起 VIP 购买（需登录）

**端点:** `POST /api/vip/pay/create`

**认证:** 需要登录，`Authorization: <token>`

**请求头:**
```http
Content-Type: application/json
```

**请求体示例:**
```json
{
  "pricingId": 1,
  "payType": "alipay"
}
```

**字段说明:**

| 字段 | 说明 |
|------|------|
| `pricingId` | 价目表中的套餐 ID，必填 |
| `payType` | 支付方式，可选，支持 `alipay` / `wxpay`，默认 `alipay` |

**响应示例:**
```json
{
  "success": true,
  "data": {
    "outTradeNo": "VIP202605301234567890",
    "payurl": "https://...",
    "qrcode": "https://..."
  }
}
```

**会员状态字段（用户侧）:** 登录接口 `data.user` 与 `GET /api/user/playlists` 响应根级均含 `isVip`、`vipExpiresAt`，含义一致，便于客户端展示与刷新。

---

## 音乐相关 API

### 1. 搜索音乐

**端点:** `POST /api/music/search`

**无需登录；可选择性携带用户令牌**

**请求头:**
```
Content-Type: application/json
Authorization: <token>        # 可选
```

使用 `query` 模式搜索、携带有效用户令牌且搜索有站内结果时，服务端会将该次搜索关键词用于当前用户的站内个性化歌单推荐；不携带令牌时不会记录搜索画像。搜索画像的用途与保存期限见站内隐私政策。

同一端点支持两种模式，**`query` 与 `items` 二选一**，不可同时提供。

#### 模式 A 的可选 Web 视图

在同一端点的 JSON 请求体中提供 `query` 和 `view`。仅用于单词条查询，不能与 `items` 混用。不提供 `view` 时，原有单曲、批量查询及独立艺人接口的请求和响应格式不变。无需登录，可按上文携带用户令牌。Web 视图中仅 `tracks` 的有效登录命中会记录搜索词。

| view | 参数与结果 |
|---|---|
| `suggest` | 下拉单曲建议，不附歌词片段 |
| `tracks` | 按相关性返回最多 50 条单曲。若 `next` 为 0，可尝试继续按字面和拼写查找，不保证还有记录 |
| `more` | 原搜索词、`cursor` 和 `skip`（首屏最多 50 个正整数歌曲编号）。按编号升序续查歌名、艺人、专辑及拼写，不继续模糊或歌词排序 |
| `artists` | 艺人分组，返回名称、空的 artist 和该组作品数 |
| `albums` | 专辑名与艺人联合分组，返回专辑名、艺人和曲目数 |
| `artistTracks` | `query` 为所选艺人完整名称，按编号升序返回作品 |
| `albumTracks` | `query` 为专辑完整名称，并原样传回该组 `artist`，按编号升序返回曲目 |

每页最多 50 条，`cursor` 初次省略，后续原样传回上一页 `next`，为 null 时停止。分组游标是非负偏移量，最大 100000；曲目游标为非负编号。查询词上限 128 个 Unicode 码点，详情名称上限 1024 个码点。曲库变动时应重新查询。结果条数仅指本页，不是全库总数。

**请求示例**
```json
{"query":"周","view":"artists"}
```
**响应示例（成功）**
```json
{"success":true,"results":[{"name":"周甲","artist":"","musicCount":3}],"next":null}
```
单曲字段同下文。可选的 `matchKind` 为 exact、title、initials、spelling、id、lyrics、fuzzy、artist、album、alias 或 metadata。客户端应忽略未知值。仅当可提供可核实的歌词命中上下文时，`tracks` 会附加纯文本 `excerpt`，不可将其作为 HTML 渲染。无匹配时 `results` 为空数组。

**响应示例（失败）**
```json
{"success":false,"message":"请求参数错误"}
```
**状态码:** 200 查询完成（含空结果），400 参数异常，500 查询暂不可用。

#### 模式 A：模糊搜索（歌名 / 歌手，或歌曲 ID）

**请求体:**
```json
{
  "query": "晴天 周杰伦"
}
```

**说明:**
- 在曲库内对标题、歌词、歌手、专辑及拼音列模糊匹配，按相关度排序，最多返回约 50 条
- `query` 可以只写歌名，也可以把歌名与歌手一起写进来，中间用分隔符隔开（空格、`-`、`/`、`，`、`、` 等），下面几种写法等价：

| 写法 | 说明 |
|------|------|
| `周杰伦，晴天` | 歌手在前、歌名在后 |
| `晴天 周杰伦` | 歌名在前、歌手在后 |
| `周杰伦-晴天`、`晴天/周杰伦` | 用连接符分隔 |

- 也可以不加分隔符直接连写，如 `晴天周杰伦`、`周杰伦晴天`：接口会尝试把整串拆成「歌名 + 歌手」两部分，两部分都命中时才据此返回结果
- 排序规则：先按**歌名**匹配，再按**歌手**匹配。歌名命中的结果排在仅歌手命中的结果之前，「歌名 + 歌手」同时命中的排在最前；专辑命中排在最后
- 歌名与歌手均为模糊匹配，忽略繁简体差异，也支持拼音输入（如 `qingtian`、`qt`）
- 多词查询要求每个有效词条都至少命中一个元数据字段；不会因为只命中其中一个常见词、单字或单字母就返回无关歌曲
- 只有达到最低相关度的候选才会进入正式结果；文本片段只覆盖长标题中的很小一部分时不会被当作有效命中
- 查询中混入的拉丁字母、数字等有效字符会参与匹配，不会在模糊召回或歌词容错中被丢弃；例如在歌词片段末尾追加 `1` 后，只会匹配同时包含该 `1` 的内容
- 支持完整 Unicode 汉字（包括扩展 A 及之后的补充平面汉字）；字符不会被截断成代理项或降级成查询串里无关的拉丁字母
- 歌词命中同样忽略繁简体差异：完整短语优先，没有任何完整短语时放宽到近似匹配（按记忆搜索时多打/漏打一两个字仍可能命中）
- 歌词结果须与输入内容相匹配；不会仅凭部分查询词的释义或联想返回无关歌词。例如搜索 `LAYER STACK FUNK`，歌词仅含「层」不构成命中
- `lrc: true` 仅表示本次结果由歌词正文命中；元数据命中、拼音命中和其他模糊召回不会把 `lrc` 置为 `true`
- 站内无合格结果时会尝试补充查找外部曲库，但只有达到同等相关度门槛的候选才会返回；没有合格候选时 `results` 为 `null`
- **按歌曲 ID 搜索**：`query` 是一串纯数字（如 `148`，即详情页地址 `/detail/148` 里的编号）时，先按歌曲 ID 精确匹配；命中则只返回这一首，不再做歌名 / 歌手 / 歌词模糊匹配，未命中则按上面的模糊搜索规则继续处理
- 只有整串都是半角数字、且首位不为 `0` 时才按 ID 处理：`148 晴天`、`2024-01-01`、`007`、全角数字等输入仍走模糊搜索
- 被设置为禁播的曲目仍会出现在搜索结果中，但返回 `playable: false`；未登录、没有有效 token 或角色为普通用户时均按普通用户处理。客户端必须置灰并禁止发起播放、下载或转存
- 无匹配时 `results` 为 `null`，不会用不相关歌曲填充结果

**按歌曲 ID 搜索:**

```json
{
  "query": "148"
}
```

命中时返回的 `results` 结构、字段与下面完全相同（只含 ID 为 148 的那一首）。

**响应示例（有结果）:**
```json
{
  "success": true,
  "message": "搜索成功",
  "results": [
    {
      "id": 1,
      "title": "晴天",
      "artist": "周杰伦",
      "album": "叶惠美",
      "duration": 269,
      "uploadUserId": 0,
      "createdAt": "2024-01-01 12:00:00.0",
      "maxQuality": "sq",
      "coverPath": "/api/music/cover/1?v=...",
      "playable": true,
      "lrc": true
    }
  ]
}
```

**响应示例（无结果）:**
```json
{
  "success": false,
  "message": "未找到匹配的音乐",
  "results": null
}
```

#### 模式 B：批量精确搜索（歌名 + 歌手）

**请求体:**
```json
{
  "items": [
    { "title": "晴天", "artist": "周杰伦" },
    { "title": "STAY WIT ME", "artist": "TRYBEL BAND" },
    { "title": "某首仅歌名" }
  ]
}
```

| 字段 | 说明 |
|------|------|
| `items` | 必填，数组长度不限；顺序与返回的 `results` 一一对应 |
| `items[].title` | 必填，歌名（trim 后非空） |
| `items[].artist` | 可选；有则按歌名+歌手精确匹配（繁简归一） |

**匹配规则（均在曲库内完成，按条独立匹配）:**
1. **精确匹配**：有 `artist` 时歌名+歌手同时相等（繁简归一）；无 `artist` 时歌名精确且该标题下歌手唯一
2. **择优匹配**：精确未命中时，在曲库内按歌名/歌手相似度打分，取达阈值的最佳一条（支持多歌手分段、忽略括号内备注等）
3. 仍无合格结果时，该条为 `null`

**响应示例（部分命中）:**
```json
{
  "success": true,
  "message": "搜索成功（2/3 已找到）",
  "results": [
    {
      "id": 1,
      "title": "晴天",
      "artist": "周杰伦",
      "album": "叶惠美",
      "duration": 269,
      "uploadUserId": 0,
      "createdAt": "2024-01-01 12:00:00.0",
      "maxQuality": "sq",
      "coverPath": "/api/music/cover/1?v=...",
      "playable": true
    },
    null,
    {
      "id": 42,
      "title": "STAY WIT ME",
      "artist": "TRYBEL BAND",
      "album": "未知专辑",
      "duration": 200,
      "uploadUserId": 0,
      "createdAt": "2026-05-24 10:00:00.0",
      "maxQuality": "hires",
      "coverPath": "/api/music/cover/42?v=...",
      "playable": false
    }
  ]
}
```

**响应示例（全部未命中）:**
```json
{
  "success": false,
  "message": "未找到匹配的音乐",
  "results": [null, null]
}
```

#### 音乐对象字段（两种模式相同）

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | number | 音乐 ID |
| `title` | string | 标题 |
| `artist` | string | 歌手 |
| `album` | string | 专辑 |
| `duration` | number | 时长（秒） |
| `uploadUserId` | number | 上传用户 ID，无则为 0 |
| `createdAt` | string | 入库时间 |
| `coverPath` | string | 带封面版本的封面地址；客户端应直接使用该字段 |
| `maxQuality` | string \| null | 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）。与 `GET /api/music/info/{id}` 的 `maxQuality` 同义 |
| `playable` | boolean | 当前请求身份下是否允许播放。未登录、token 无效或普通用户均为 `false`（禁播时）；客户端必须置灰并禁止播放、下载或转存。管理员及以上角色可返回 `true` |

**资源 URL:**
- 音频：`GET /api/music/file/{id}`
- 封面：优先使用响应中的 `coverPath`；`GET /api/music/cover/{id}` 仅作为旧客户端兜底

**错误请求（400）:**
```json
{
  "success": false,
  "message": "请求格式错误: query 与 items 不能同时提供"
}
```

### 2. 获取音乐信息

**端点:** `GET /api/music/info/{id}`

**路径参数:**
- `id`: 音乐 ID

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "获取音乐详情成功",
  "data": {
    "id": 1,
    "title": "歌曲标题",
    "artist": "艺术家",
    "album": "专辑",
    "duration": 180,
    "language": "华语",
    "tags": "流行",
    "uploadUserId": 0,
    "createdAt": "2024-01-01 12:00:00.0",
    "updatedAt": "2024-01-02 12:00:00.0",
    "maxQuality": "sq",
    "coverPath": "/api/music/cover/1?v=...",
    "favoriteCount": 12,
    "playable": true,
    "lyricsFormat": "neko-v1",
    "lyrics": "[00:00.00]歌词内容",
    "lyricsRich": {
      "version": 1,
      "lines": [
        {
          "startMs": 0,
          "endMs": 2000,
          "text": "歌词内容",
          "translation": null,
          "romanization": null,
          "background": false,
          "words": [
            { "startMs": 0, "endMs": 1000, "text": "歌词" },
            { "startMs": 1000, "endMs": 2000, "text": "内容" }
          ]
        }
      ]
    }
  }
}
```

**字段说明:**

| 字段 | 类型 | 说明 |
|------|------|------|
| `coverPath` | string | 带封面版本的封面地址；客户端应直接使用该字段 |
| `favoriteCount` | number | 收藏该曲目的用户数，无人收藏时为 `0` |
| `playable` | boolean | 当前请求身份下是否允许播放；禁播曲目返回 `false`，管理员及以上按服务端权限可能返回 `true`。禁播不会删除收藏或歌单数据 |
| `lyricsFormat` | string | 歌词存储格式；普通歌词为 `lrc`，含字级时间轴时为 `neko-v1`。日语歌曲在歌词写入或更新后会统一为 `neko-v1` |
| `lyrics` | string | 兼容用 LRC 歌词；没有歌词时为空字符串。`neko-v1` 会同时转换成该字段 |
| `lyricsRich` | object \| null | `neko-v1` 字级歌词；普通 LRC 或无歌词时为 `null`。日语歌曲在歌词写入或更新后，有效歌词不为 `null` |

- `lyricsRich.lines[]`：按时间排序的歌词行，时间单位均为毫秒。
- `startMs` / `endMs`：行起始和结束时间。
- `text` / `translation` / `romanization`：原文、翻译、罗马音。`language` 为“日语”时，服务端会离线生成纯拉丁罗马音，并按词以空格分隔；客户端可直接展示，无需自行转换。
- `background`：是否为背景和声行。
- `words[]`：逐字/逐词片段，字段同为 `startMs`、`endMs`、`text`。
- 正文去除首尾空白后仅为 `//` 或 `null`（不区分大小写）的占位行不会出现在 `lyrics` 或 `lyricsRich.lines` 中。

**响应示例（失败/不存在）:**
```json
{
  "error": "音乐不存在"
}
```

### 3. 获取音乐文件

**端点:** `GET /api/music/file/{id}`

**请求头:** 普通播放无需登录；启用人声 / 伴奏分离时必须携带
`Authorization: Bearer <token>`。建议所有请求携带标准 `User-Agent`。如果曲目已被设置为禁播，
普通调用者会收到 `403`，不会拿到任何媒体地址；具备更高权限的账号仍可正常取得播放地址。

**路径参数:**
- `id`: 音乐 ID

**查询参数:**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `quality` | string | `hq` | 目标音质，可选 `standard`、`hq`、`sq`、`hires`、`dolby` |
| `separate` | boolean | `false` | 是否启用人声 / 伴奏分离；`1`、`true`、`yes` 为开启，`0`、`false`、`no` 为关闭 |

**示例:**

```text
GET /api/music/file/1?quality=hq
```

```text
GET /api/music/file/1?separate=1
Authorization: Bearer <token>
```

**音质规则:**

- `standard`：标准音质，服务端按 128 kbps MP3 缓存生成。
- `hq`：高品质，服务端按 320 kbps MP3 缓存生成。
- `sq`：无损；原始音源为 Hi-Res 时会降为 44.1kHz/16bit FLAC，不会把有损音源升码。
- `hires`：Hi-Res，只返回原始 Hi-Res 音源；不会为普通音源伪造 Hi-Res。
- `dolby`：杜比音源，返回原始 AC-3、E-AC-3、TrueHD 或 MLP 音频；客户端必须具备相应解码或直通能力。音质级别高于 `hires`。
- 只允许从原始高音质向低音质转换，禁止低音质升码。
- 请求的音质高于歌曲实际最高音质时，返回歌曲原始最高音质。
- 未传 `quality` 时按 `hq` 请求；歌曲不支持 `hq` 时返回 `standard` 或原始音源。
- `separate=1` 仅对有效 VIP 用户开放。分离结果统一为 44.1 kHz 双声道浮点 WAV，`quality` 不改变该模式下的输出格式。
- 曲目被设置为禁播时，普通调用者不会收到原始重定向媒体地址；客户端应依据搜索或歌单返回的
  `playable: false` 直接置灰，不要继续请求播放地址。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "",
  "data": {
    "url": "/media/music/1_xxx.mp3"
  }
}
```

- `data.url` 是站内媒体地址，请再对它发起一次普通 GET：支持 `Range`、`ETag`，并由 CDN 共享缓存。
- `Content-Type` 根据实际文件格式返回，例如 `audio/mpeg`、`audio/flac`。
- 首次请求 `standard` 或 `hq` 时，服务端会使用原生 FFmpeg 压缩并写入磁盘；后续请求直接复用缓存文件。

**人声 / 伴奏分离响应（成功）:**

启用 `separate=1` 后，成功响应为 `text/plain;charset=UTF-8`，正文严格为两行：

- 第一行：人声媒体地址。
- 第二行：伴奏媒体地址。

```text
/media/music/1/vocals-v4.wav
/media/music/1/accompaniment-v4.wav
```

- 两个地址均为站内相对地址；客户端需要按当前 API 域名补全。
- 两条媒体与普通音频一样支持 `Range`、`ETag`、`Last-Modified`，并由 CDN 公共缓存六个月；其中任一路径内容被替换后可通过 ETag 再校验。
- 同一歌曲首次启用分离时需要等待服务端完成处理；生成并缓存后，后续请求直接返回两条媒体地址。
- 未传 `separate` 或显式关闭时，仍返回下方原有的 JSON 契约，不受该功能影响。

**响应示例（失败）:**

```json
{
  "success": false,
  "message": "音乐不存在或音质处理失败"
}
```

分离模式的失败响应仍为 JSON。未登录返回 `401`；非 VIP 返回 `403`；分离服务暂不可用返回 `503`；处理失败返回 `500`。

**状态码:**

| 状态码 | 含义 |
|--------|------|
| `200` | 获取播放地址成功 |
| `400` | 音乐 ID 或 `separate` 参数无效 |
| `401` | 启用分离但未登录 |
| `403` | 曲目已禁播且当前账号无豁免权限；启用分离但当前账号不是有效 VIP |
| `404` | 音乐或音频文件不存在 |
| `500` | 人声 / 伴奏分离处理失败 |
| `503` | 人声 / 伴奏分离服务暂不可用 |

### 3.1 流式人声 / 伴奏分离

**端点:** `GET /api/music/file/{id}/stream?separate=1`

**请求头:** 必须携带 `Authorization: Bearer <token>`。使用浏览器 `EventSource` 时无法设置自定义
请求头，可改用查询参数 `token=<token>`。

**查询参数:**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `separate` | boolean | — | 必填且必须为开启状态 |
| `token` | string | — | 仅在无法设置 `Authorization` 时用于鉴权 |

**响应类型:** `text/event-stream;charset=UTF-8`

服务端会并行处理多个 VIP 分离任务，仅在当前资源不足以启动新任务时短暂排队，并持续推送以下事件：

| 事件 | 说明 |
|------|------|
| `queued` | 任务因资源紧张进入等待队列，包含 `jobId`、`musicId`、`queuePosition` |
| `start` | 分离工作进程已开始处理该曲目 |
| `meta` | 包含 `totalChunks`、`sampleRate`、`device`、`chunkSeconds`；`device` 为实际推理设备 `cpu` 或 `cuda` |
| `chunk` | 一个分片已完成，包含人声与伴奏的可播放媒体地址 |
| `done` | 全部分片完成，返回两条完整媒体地址 |
| `error` | 处理失败，包含可展示的 `message` |

`chunk` 事件示例：

```text
event: chunk
data: {"index":0,"totalChunks":4,"startSec":0.0,"endSec":45.0,
       "vocalsUrl":"/media/music/1/vocals-v4-000.wav",
       "accompanimentUrl":"/media/music/1/accompaniment-v4-000.wav"}
```

`done` 事件示例：

```text
event: done
data: {"vocalsUrl":"/media/music/1/vocals-v4.wav",
       "accompanimentUrl":"/media/music/1/accompaniment-v4.wav"}
```

- 客户端应在收到 `chunk` 后立即缓存或排队播放对应分片，不应等待整首完成。
- 同一任务的 `index` 从 `0` 连续递增；客户端应按 `index` 排序，不依赖网络到达顺序。
- 分片地址内容不可变，可由 CDN 长期缓存；SSE 连接本身不使用缓存。
- 客户端断线后可重新请求同一路径。未完成的任务会复用已有任务并重放已经产生的事件，客户端应按 `jobId` 与分片 `index` 去重；已缓存完整结果时直接返回 `done`。
- `queuePosition` 为进入等待队列时前方已有任务数，会随其他任务开始而变化，客户端不应把它当作精确倒计时。
- 多个 VIP 任务默认并行处理；仅在资源紧张时才会收到 `queued`，客户端应继续监听后续 `start` 与完成事件。

**状态码:**

| 状态码 | 含义 |
|--------|------|
| `200` | SSE 连接建立成功 |
| `400` | 音乐 ID 或 `separate` 参数无效 |
| `401` | 未登录 |
| `403` | 当前账号不是有效 VIP |
| `404` | 音乐或音频文件不存在 |
| `503` | 分离服务暂不可用 |

### 4. 获取音乐封面

**端点:** `GET /api/music/cover/{id}`

**路径参数:**
- `id`: 音乐 ID

**查询参数:**
- `v`: 可选，封面版本。客户端应使用 API 响应中的 `coverPath` 原样请求；版本匹配时响应可由 CDN 长期缓存。

**响应:** 图片文件 (PNG/JPG)

**缓存:**
- `v` 与当前封面版本一致：`Cache-Control: public, max-age=15552000, immutable`，重复请求应命中 CDN 缓存。
- 未带 `v` 或版本已过期：`Cache-Control: public, max-age=0, must-revalidate`，客户端和 CDN 每次使用前再校验，避免返回旧封面。

### 5. 听歌识曲

根据一段短录音，在 NekoMusic 自有曲库中匹配歌曲。该接口完全在本站服务端完成声纹提取与匹配，**不调用网易云、Shazam 或其他第三方识曲 API，也不会将录音转发到外部服务**。

**返回策略：** 服务端优先返回高可信结果；若没有达到内部优先条件的候选，仍会返回当前曲库中最接近的候选，不因 `confidence` 或 `matchedLandmarks` 低于门槛而直接返回未匹配。客户端必须结合这两个字段展示可信度，低值代表“最接近的参考结果”，不应视为确定命中。只有在完全没有任何可对齐候选时才返回 `matched=false`。

**端点:** `POST /api/music/recognize`

**认证:** 无需登录

**请求格式:** `multipart/form-data`

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `audio` | 文件 | 是 | 麦克风或本地录音文件，推荐 3–20 秒；支持 FFmpeg 可解码的音频格式 |

**curl 示例:**

```bash
curl -sS -X POST 'https://music.nekocore.cn/api/music/recognize' \
  -F 'audio=@sample.m4a'
```

**识别成功（HTTP 200）:**

```json
{
  "success": true,
  "matched": true,
  "message": "识别成功",
  "data": {
    "id": 1,
    "title": "晴天",
    "artist": "周杰伦",
    "album": "叶惠美",
    "duration": 269,
    "language": "中文",
    "tags": "",
    "filePath": "/api/music/file/1",
    "coverFilePath": "/api/music/cover/1",
    "coverUrl": "/api/music/cover/1",
    "maxQuality": "sq",
    "confidence": 0.8842,
    "matchedLandmarks": 31,
    "offsetSeconds": 42.31,
    "sampleDurationSeconds": 8.0
  }
}
```

| 字段 | 说明 |
|------|------|
| `maxQuality` | 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null` |
| `confidence` | 匹配置信度，范围 `0–1`；低值时仍可能是最接近候选，客户端不得把它当作确定命中 |
| `matchedLandmarks` | 对齐的声纹特征数量；数值越低，候选可信度越弱 |
| `offsetSeconds` | 录音片段在歌曲中的估计起始位置（秒） |
| `sampleDurationSeconds` | 服务端实际解码的录音时长 |

**未匹配（HTTP 200）:**

仅当服务端在曲库中找不到任何可对齐候选时返回：

```json
{
  "success": true,
  "matched": false,
  "message": "未在当前曲库中识别到歌曲",
  "data": null
}
```

**错误响应:**

| HTTP 状态码 | 说明 |
|-------------|------|
| `400` | 缺少 `audio`、音频损坏、录音过短或无法解码 |
| `413` | 文件超过服务端配置的大小限制（默认 8 MiB） |
| `415` | 请求不是 `multipart/form-data` |
| `429` | 当前 IP 请求过于频繁，或识曲并发已满；可查看 `Retry-After` |
| `503` | 声纹索引正在构建或识曲服务暂时不可用 |

#### WebSocket 流式识曲

WebSocket 方式用于实时上传麦克风 PCM 音频。客户端边录音边发送二进制音频帧，服务端在达到
最短采样时长后持续尝试匹配；匹配成功会立即返回结果并关闭连接。该方式与上面的 HTTP
接口相互独立，HTTP 接口仍可继续使用。

**源站端点:** `wss://music.nekocore.cn/api/music/recognize/ws`
- 无需登录；连接握手使用标准 WebSocket 请求头。

**控制帧:**

连接建立后，服务端先发送：

```json
{
  "type": "ready"
}
```

客户端随后必须发送一个 JSON 文本帧：

```json
{
  "type": "start",
  "format": "pcm_s16le",
  "sampleRate": 16000,
  "channels": 1
}
```

服务端确认：

```json
{
  "type": "started",
  "sampleRate": 16000,
  "channels": 1,
  "maxDurationSeconds": 20
}
```

随后客户端发送任意数量的二进制帧（单帧最大 64 KiB）。每个二进制帧必须是小端序、16 位、
有符号、单声道、16 kHz 原始 PCM 数据；帧之间不包含 WAV 头。客户端完成录音后发送 JSON 文本帧：

```json
{
  "type": "finish"
}
```

**响应示例（流式识别成功）:**

```json
{
  "type": "result",
  "success": true,
  "matched": true,
  "message": "识别成功",
  "data": {
    "id": 1,
    "title": "晴天",
    "artist": "周杰伦",
    "album": "叶惠美",
    "duration": 269,
    "language": "中文",
    "tags": "",
    "filePath": "/api/music/file/1",
    "coverFilePath": "/api/music/cover/1",
    "coverUrl": "/api/music/cover/1",
    "maxQuality": "sq",
    "confidence": 0.8842,
    "matchedLandmarks": 31,
    "offsetSeconds": 42.31,
    "sampleDurationSeconds": 3.0
  }
}
```

服务端从达到最短采样时长后开始按新增音频持续尝试匹配，不必等待录音结束；识别成功后会
立即返回并主动关闭连接。若录音结束时没有匹配结果，返回与 HTTP 接口相同的
`matched: false` 数据结构，并将 `type` 设置为 `result`。

**响应示例（失败）:**

```json
{
  "type": "error",
  "success": false,
  "matched": false,
  "message": "PCM 音频分片无效",
  "data": null
}
```

**状态码 / 关闭码:** WebSocket 握手成功后使用 WebSocket 关闭码表示连接结束：
`1000` 表示正常完成；`1002` 表示控制帧或顺序错误；`1003` 表示不支持的音频格式；
`1008` 表示音频帧无效；`1009` 表示超过时长或大小限制；`1013` 表示服务暂时繁忙或索引
暂不可用。握手失败时使用 HTTP 状态码，含义与 HTTP 识曲接口一致。

### 6. 获取播放次数排行榜

**端点:** `GET /api/music/ranking`

**无需登录**

**查询参数:** 无（返回条数固定，不接受任何查询参数）

> **变更说明:** 原 `limit` 查询参数已移除。旧的 `?limit=...` 调用不会报错，但返回条数固定为
> 200，调用方无需改动。

**响应示例:**
```json
{
  "success": true,
  "message": "获取播放次数排行榜成功",
  "data": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "language": "中文",
      "tags": "流行",
      "maxQuality": "sq",
      "playCount": 100
    }
  ]
}
```

**说明:**
- 此 API **无需登录**即可访问
- 返回按播放次数从高到低排序的音乐列表
- 只返回播放次数大于 0 的音乐
- 固定返回前 200 首；不接受 `limit` 等查询参数，传入也不会改变结果
- 每首音乐包含：
  - id, title, artist, album, duration
  - language: 语言
  - tags: 标签
  - playCount: 播放次数
  - maxQuality: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）

**使用场景:**
- 首页展示热门音乐
- 音乐排行榜页面
- 推荐热门音乐给用户

**前端集成示例:**
```javascript
async function getMusicRanking() {
  const response = await fetch('https://music.nekocore.cn/api/music/ranking', {
    method: 'GET'
  });

  const data = await response.json();
  if (data.success) {
    console.log(`获取到 ${data.data.length} 首热门音乐:`, data.data);
    // data.data 是一个数组，包含按播放次数排序的音乐
  } else {
    console.error('获取排行榜失败:', data.message);
  }
  return data;
}
```

### 7. 获取最新上传音乐

**端点:** `GET /api/music/latest`

**无需登录**

**查询参数:** 无（返回条数固定，不接受任何查询参数）

> **变更说明:** 原 `limit` 查询参数已移除。旧的 `?limit=...` 调用不会报错，但返回条数固定为
> 300，调用方无需改动。

**响应示例:**
```json
{
  "success": true,
  "message": "获取最新音乐成功",
  "data": [
    {
      "id": 1,
      "title": "歌曲标题",
      "artist": "艺术家",
      "album": "专辑",
      "duration": 180,
      "language": "中文",
      "tags": "流行",
      "fileFormat": "mp3",
      "maxQuality": "sq",
      "createdAt": 1704067200000
    }
  ]
}
```

**说明:**
- 此 API **无需登录**即可访问
- 返回按上传时间从新到旧排序的音乐列表
- 固定返回最新 300 首音乐；不接受 `limit` 等查询参数，传入也不会改变结果
- 每首音乐包含：
  - id, title, artist, album, duration
  - language: 语言
  - tags: 标签
  - fileFormat: 音频文件格式（服务端规范化后的实际格式，如 mp3、flac、m4a、aac、ogg、opus、eac3、thd、ape、wma、aiff、mka）
  - maxQuality: 该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`（客户端按 `hq` 兜底即可）
  - createdAt: 创建时间（Unix 时间戳，毫秒）

**使用场景:**
- 首页展示最新上线的音乐
- 新歌速递页面
- 推荐最新上传的音乐给用户

**前端集成示例:**
```javascript
async function getLatestMusic() {
  const response = await fetch('https://music.nekocore.cn/api/music/latest', {
    method: 'GET'
  });

  const data = await response.json();
  if (data.success) {
    console.log(`获取到 ${data.data.length} 首最新音乐:`, data.data);
    // data.data 是一个数组，包含按上传时间排序的音乐
  } else {
    console.error('获取最新音乐失败:', data.message);
  }
  return data;
}
```

---

## 歌曲评论 API

每首歌的评论、回复、删除**共用一个端点** `/api/comments`，通过 HTTP 方法区分动作。评论结构为「楼层 + 楼层内回复」两层；每条评论都会返回发表时间、IP 归属地与作者信息（头像地址为 `/api/user/avatar/{userId}`）。

### 1. 获取评论列表

**端点:** `GET /api/comments?musicId={id}&page=1&pageSize=20`

**认证:** 无需登录（登录后返回的 `canDelete` 会标记自己的评论）

| 参数 | 必填 | 说明 |
|------|------|------|
| `musicId` | 是 | 音乐 ID |
| `page` | 否 | 楼层页码，从 1 开始，默认 1 |
| `pageSize` | 否 | 每页楼层数，1~50，默认 20（回复随楼层一并返回） |

**响应示例:**

```json
{
  "success": true,
  "message": "获取评论成功",
  "data": {
    "musicId": 13751,
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalComments": 3,
    "totalPages": 1,
    "hasMore": false,
    "comments": [
      {
        "id": 12,
        "musicId": 13751,
        "content": "这首太好听了",
        "createdAt": "2026-09-21 22:10:03",
        "ipRegion": "广东",
        "canDelete": false,
        "user": { "id": 3, "nickname": "喵" },
        "replyCount": 2,
        "replies": [
          {
            "id": 13,
            "content": "同感",
            "createdAt": "2026-09-21 22:12:40",
            "ipRegion": "北京",
            "canDelete": false,
            "user": { "id": 9, "nickname": "Neko" },
            "replyToUser": { "id": 3, "nickname": "喵" }
          }
        ]
      }
    ]
  }
}
```

`total` 为楼层数，`totalComments` 为楼层与回复的总数。评论删除是物理删除，删掉后不再返回（也没有「已删除」占位）。

### 2. 发表评论 / 回复

**端点:** `POST /api/comments`

**认证:** 需要用户 Token（`Authorization: <token>`）

**请求体:**

```json
{ "musicId": 13751, "content": "这首太好听了" }
```

回复时额外带上被回复评论的 `id`（楼层或楼层内回复的 id 都可以，都会归入同一楼层并标记 @ 对象）：

```json
{ "musicId": 13751, "content": "同感", "parentId": 12 }
```

**限制:**

| 项 | 说明 |
|----|------|
| 内容长度 | 1~500 字 |
| 违禁词 | 命中违禁词直接拒绝 |
| 发帖间隔 | 同一用户两次发表至少间隔 5 秒，否则返回 429 |

**说明:** 回复成功后会同时给对方写一条站内消息（见「站内消息」），回复自己不再提醒。
站内消息写入失败不影响评论本身成功。

**成功响应:**

```json
{
  "success": true,
  "message": "评论成功",
  "data": {
    "id": 14,
    "musicId": 13751,
    "parentId": null,
    "content": "这首太好听了",
    "ipRegion": "广东",
    "createdAt": "2026-09-21 22:20:11",
    "isReply": false
  }
}
```

### 3. 删除评论

**端点:** `DELETE /api/comments?id={commentId}`

**认证:** 需要用户 Token，只能删除自己的评论；NekoAuth 角色为 `ADMIN` 的用户 Token 可删除任意一条。

删除是**物理删除**：记录直接从数据库移除，删楼层时会**连带删除该楼层下的全部回复**，不会留下占位楼层。

```bash
curl -X DELETE 'https://music.nekocore.cn/api/comments?id=14' \
  -H 'Authorization: <token>'
```

**成功响应:**

```json
{
  "success": true,
  "message": "删除成功",
  "data": { "id": 14, "repliesDeleted": 2 }
}
```

`repliesDeleted` 为随楼层一并删除的回复条数（删除的是回复本身时为 `0`）。

### 说明

- **时间**：`createdAt` 为东八区(UTC8)墙钟时间（`yyyy-MM-dd HH:mm:ss`）。
- **IP 归属地**：`ipRegion` 是发表时用自建数据库解析的快照，IPv4 / IPv6 均支持；国内普通省份只显示省级行政区（如 `江西`、`广东`），不显示普通地级市；北京、上海、天津、重庆因本身就是省级行政区，显示为 `北京` / `上海` / `天津` / `重庆`，港澳台统一带「中国」前缀（`中国香港` / `中国澳门` / `中国台湾`），国外只取国家名、不返回省 / 市；内网 / 回环地址为 `本地`，国内省级信息解析不到时显示 `中国`，所有来源都无法识别时显示 `其他`。不请求任何第三方接口。历史评论保留发表时的快照，不会随数据库升级自动重算；已保存的非空地区值按原值展示，不再转换旧的 `unknown` / `未知`。客户端 IP 的具体解析方式属服务端实现，不对外公开。
- **头像**：接口只返回 `user.id`，客户端按 `/api/user/avatar/{userId}` 取图。

---

## 分享视频渲染 API

将指定音乐渲染为 **1920×1080 横屏 MP4**（封面 + 波形 + 歌名/歌手，可选平台水印）。任务**异步**执行：创建接口立即返回 `jobId`，后台自动合成；**完成后向用户注册邮箱发送 HTML 通知**，内含下载链接。

### 权限与配额

| 用户类型 | 成片时长 | 水印 | 每日次数 |
|----------|----------|------|----------|
| 非 VIP | 最长 15 秒（从 `startSec` 起） | **必须**开启 | 10 次/自然日（东八区） |
| VIP | 从 `startSec` 至歌曲结束 | 可选（默认无水印） | 不限 |

- 非 VIP 若请求 `watermarked: false`，返回 **403**「非会员须开启水印」。
- 当日免费次数用尽返回 **429**。
- 渲染队列满返回 **503**；功能关闭返回 **503**「视频生成功能未启用」。

### 1. 创建渲染任务

**端点:** `POST /api/video/render/create`

**需要登录**

**请求头:**
```
Content-Type: application/json
Authorization: <token>
```

**请求体:**
```json
{
  "musicId": 1,
  "startSec": 0,
  "watermarked": true
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| musicId | number | 是 | 音乐 ID |
| startSec | number | 否 | 裁剪起点（秒），默认 0 |
| watermarked | boolean | 否 | 是否添加平台水印；VIP 默认 `false`，非 VIP 必须为 `true` |

- 水印为平台固定样式，**不能**通过本接口上传或指定自定义图案。

**成功响应:** HTTP **202 Accepted**
```json
{
  "success": true,
  "message": "任务已创建，完成后将邮件通知并附下载链接",
  "data": {
    "jobId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "pending",
    "isVip": false,
    "durationSec": 15,
    "watermarked": true,
    "musicId": 1,
    "remainingToday": 9
  }
}
```

- `remainingToday` 仅非 VIP 返回，表示今日剩余免费次数。
- 客户端提交后无需轮询占满界面；用户可通过邮件获取下载链接。

**错误响应示例（字段类型不符）:** HTTP **400**
```json
{
  "success": false,
  "message": "musicId 必须为数字"
}
```

- `musicId` / `startSec` 必须是 JSON 数字（`number`），不要传字符串；类型不符、取值为负、超过歌曲时长都返回 `400`，
  字段类型问题不会返回 `5xx`。

### 2. 查询任务状态

**端点:** `GET /api/video/render/{jobId}`

**需要登录**（仅能查询本人创建的任务）

**请求头:**
```
Authorization: <token>
```

**响应示例（渲染中）:**
```json
{
  "success": true,
  "data": {
    "jobId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "processing",
    "musicId": 1,
    "durationSec": 15,
    "watermarked": true
  }
}
```

**`status` 取值:** `pending` | `processing` | `done` | `failed`

**响应示例（已完成）:**
```json
{
  "success": true,
  "data": {
    "jobId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "done",
    "musicId": 1,
    "durationSec": 15,
    "watermarked": true,
    "downloadUrl": "/api/video/render/550e8400-e29b-41d4-a716-446655440000/download"
  }
}
```

**响应示例（失败）:**
```json
{
  "success": true,
  "data": {
    "jobId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "failed",
    "musicId": 1,
    "durationSec": 15,
    "watermarked": true,
    "error": "渲染失败原因摘要"
  }
}
```

### 3. 下载成片

**端点:** `GET /api/video/render/{jobId}/download`

**无需登录**

- 任务状态须为 `done`。
- 成功时返回 `video/mp4` 文件流，`Content-Disposition: attachment`。
- 未完成返回 **409**；任务或文件不存在返回 **404**。
- `jobId` 为 UUID，邮件中的链接形如：  
  `https://music.nekocore.cn/api/video/render/{jobId}/download`  
  在浏览器或下载工具中直接打开即可，**不需要** Authorization 或 URL 参数 token。

### 4. 邮件通知

渲染成功后，系统向该用户**注册邮箱**发送 HTML 邮件（主题：`NekoMusic - 分享视频已生成`），内容包括：

- 歌曲名、艺术家、成片时长
- 下载按钮与完整 URL（同上 `/download` 地址）
- 若成片含水印，邮件中会注明

若未收到邮件，可先查看垃圾邮件箱；任务状态为 `done` 后，也可使用「查询任务」接口返回的 `downloadUrl` 或本页所述下载地址直接保存成片。

### 前端集成示例

```javascript
// 创建任务（需登录）
async function createVideoRenderJob(musicId, startSec = 0, watermarked = true) {
  const res = await fetch('https://music.nekocore.cn/api/video/render/create', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: localStorage.getItem('userToken')
    },
    body: JSON.stringify({ musicId, startSec, watermarked })
  });
  const data = await res.json();
  if (!res.ok || !data.success) throw new Error(data.message);
  return data.data;
}

// 下载成片（无需登录）
async function downloadVideoClip(jobId, filename = 'clip.mp4') {
  const res = await fetch(`https://music.nekocore.cn/api/video/render/${jobId}/download`);
  if (!res.ok) {
    const err = await res.json().catch(() => ({}));
    throw new Error(err.message || `下载失败 (${res.status})`);
  }
  const blob = await res.blob();
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}
```

---

## 外部音乐导入 API

按来源提交歌单 ID、分享链接或文件。服务端匹配曲目并加入指定的站内歌单，通过 [SSE 事件](#12-sse-事件)返回进度。

- 支持网易云音乐、QQ 音乐、酷狗音乐、汽水音乐、Apple Music 和落雪音乐（`.lxmc` 文件）。
- 所有导入请求都必须携带 NekoMusic 用户令牌。
- 必须指定导入目标：已有站内歌单 `targetPlaylistId`，或新建歌单 `targetPlaylistName`（二选一）。
- **导入后目标歌单的曲目顺序与来源歌单保持一致**：命中的曲目按来源顺序追加到目标歌单末尾
  （导入到已有歌单时排在原有曲目之后）；匹配或下载失败的曲目会被跳过，其余曲目相对顺序不变。
- **导入结束（成功或失败）后会给发起人写一条站内消息**（`type` 为 `playlist_import`，标题写明
  目标歌单，正文按歌单口径给出数量：成功加入、已在目标歌单中而跳过、重复、失败（均为 0 的项不显示）；
  `link` 指向该歌单）。在线时经 `GET /api/user/notifications/stream` 实时推送，离线时下次打开
  消息中心补拉即可看到。
- **导入按完整歌名判定是否同一首**：歌名规范化后（简繁、大小写、首尾空格差异不算差异）完全一致
  才算同一首歌，站内曲库中同名的曲目会被直接复用（不重复下载），但**照样会加入目标歌单**。
- 括号备注不同的 `Live` / `Remix` / `Ver.` / `Demo` 等版本是**不同曲目**：例如来源里的「经济舱」与
  「经济舱 (Live)」会各自入库并各进来一条，不会因为核心歌名相同被合并成一条。
- 站内歌单是**去重**的：同一首歌在同一个歌单里只保留一条，重复的那条会计入消息里的「重复」。
  只有**来源歌单自身包含重复曲目**（同一首歌出现两次）或曲目匹配/下载失败时，
  目标歌单的曲目数才会少于来源歌单显示的曲目数。

### 认证方式

任选其一携带令牌：

```
Authorization: <token>
Authorization: Bearer <token>
```

未登录或 NekoMusic 令牌无效时返回 `401`。对于支持 GET 的导入接口，浏览器使用 `EventSource` 时可通过 `?token=<token>` 传递令牌。

**Apple Music** 的接口使用 POST，接口 URL 中不能包含查询参数。NekoMusic 登录令牌放在 `Authorization` 请求头中。本地资料库使用 [JSON 清单](#本地资料库匹配导入)，无需 Apple 授权。在线读取和导入使用 UTF-8 表单，编码后请控制在 16 KiB 以内。公开链接直接调用[导入接口](#11-导入-apple-music-歌单)，在线访问私人资料库先[初始化网页授权](#9-初始化-apple-music-网页授权)。

### 1. 网易云歌单导入

`GET|POST /loser/netease/pull`

| 参数 | 必填 | 说明 |
|------|------|------|
| `playlistId` | 是 | 网易云歌单 ID |
| `targetPlaylistId` | 二选一 | 导入到已有站内歌单，必须是本人的歌单，否则 `403` |
| `targetPlaylistName` | 二选一 | 新建站内歌单并导入，名称不超过 255 字且不含违禁词 |
| `token` | EventSource 场景 | 用户令牌（也可用 `Authorization` 请求头） |

### 2. QQ 歌单导入

`GET|POST /loser/qq/pull`

| 参数 | 必填 | 说明 |
|------|------|------|
| `disstid` | 是 | QQ 歌单 ID |
| `targetPlaylistId` | 二选一 | 导入到已有站内歌单，必须是本人的歌单，否则 `403` |
| `targetPlaylistName` | 二选一 | 新建站内歌单并导入，名称不超过 255 字且不含违禁词 |
| `token` | EventSource 场景 | 用户令牌（也可用 `Authorization` 请求头） |

### 3. 酷狗歌单导入

`GET|POST /loser/kugou/pull`

| 参数 | 必填 | 说明 |
|------|------|------|
| `listid` | 是 | 酷狗歌单链接或 ID，最长 255 字符 |
| `targetPlaylistId` | 二选一 | 导入到已有站内歌单，必须是本人的歌单，否则 `403` |
| `targetPlaylistName` | 二选一 | 新建站内歌单并导入，名称不超过 255 字且不含违禁词 |
| `token` | EventSource 场景 | 用户令牌（也可用 `Authorization` 请求头） |

**`listid` 支持的输入形式：**

| 形式 | 示例 |
|------|------|
| 特殊歌单 ID（数字） | `1234567` |
| 网页版歌单链接 | `https://www.kugou.com/yy/special/single/1234567.html` |
| 新版分享短链 | `https://t1.kugou.com/1hXk7bdG7V3` |
| 移动端分享链接（gcid） | `https://m.kugou.com/songlist/gcid_3zmi8f5nz5z0c4/` |
| 网关全局歌单 ID | `collection_3_12345678_1_0` |
| 移动端单曲分享链接 | `https://m.kugou.com/share/?action=single&hash=...` |

**说明：**

- 酷狗仅提供歌名 / 歌手等元数据，**不含可下载直链**。后端优先在站内库匹配；站内未命中的曲目可由已启用的下载扩展处理，否则以 `status: failed` 返回。
- 移动端 gcid 分享链接为不可逆短码，后端会解析分享页并扫描对应用户的公开歌单反查全量曲目；反查受限时会退化为分享页内嵌的曲目。
- 播放 / 下载入库后的曲目，使用返回的 `musicId` 走 `GET /api/music/file/{musicId}`，与其它音源一致。

### 4. 酷狗歌单详情（代理）

`GET /loser/kugou/getSongListDetail`

无需登录，用于解析酷狗歌单的元数据（不含直链）。

| 参数 | 必填 | 说明 |
|------|------|------|
| `listid` | 是 | 酷狗歌单链接或 ID，格式同「酷狗歌单导入」 |

**响应示例:**
```json
{
  "response": {
    "code": 0,
    "listid": "1234567",
    "name": "歌单名称",
    "songnum": 2,
    "songlist": [
      {
        "hash": "ABCDEF0123456789ABCDEF0123456789",
        "name": "歌名",
        "singer": [
          { "name": "歌手" }
        ]
      }
    ]
  }
}
```

**响应：** 歌单数据统一放在 `response` 字段中，结构为 `{code, listid, name, songnum, songlist[]}`；`listid` 缺失或非法返回 `400`，酷狗上游异常返回 `502`。

**请求头:** 无需登录。

**响应示例（失败）:**
```json
{"success":false,"message":"歌单参数无效"}
```

**状态码:** `200` 成功；`400` 参数无效；`502` 上游不可用。


### 5. 汽水音乐歌单导入

`GET|POST /loser/qishui/pull`

| 参数 | 必填 | 说明 |
|------|------|------|
| `playlist_id` | 是 | 汽水歌单 ID 或分享链接，最长 2048 字符（也可用 `url` / `id`） |
| `targetPlaylistId` | 二选一 | 导入到已有站内歌单，必须是本人的歌单，否则 `403` |
| `targetPlaylistName` | 二选一 | 新建站内歌单并导入，名称不超过 255 字且不含违禁词 |
| `token` | EventSource 场景 | 用户令牌（也可用 `Authorization` 请求头） |

**`playlist_id` 支持的输入形式：**

| 形式 | 示例 |
|------|------|
| 纯数字歌单 ID | `7434476168507637799` |
| 网页版歌单链接 | `https://www.qishui.com/playlist/7434476168507637799` |
| 分享页链接 | `https://music.douyin.com/qishui/share/playlist?playlist_id=7434476168507637799` |
| 汽水 / 抖音短链 | `https://qishui.douyin.com/s/iQJQNPDh/` |

**说明：**

- 汽水歌单仅提供歌名 / 歌手 / 专辑等元数据，**不含可下载直链**。后端优先在站内库匹配；站内未命中的曲目可由已启用的下载扩展处理，否则以 `status: failed` 返回。
- 公开歌单无需登录；后端已扫码登录时会自动携带 `sessionid`，可读取本人私密歌单。
- 拉取优先走 PC `playlist/detail` 接口并按 `next_cursor` 翻页，失败或为空时回退解析分享页内嵌数据；分页中途失败会报错，不会交付半份歌单。

### 6. 汽水音乐歌单详情（代理）

`GET|POST /loser/qishui/getSongListDetail`

无需登录，用于解析汽水歌单的元数据（不含直链）。

| 参数 | 必填 | 说明 |
|------|------|------|
| `playlist_id` | 是 | 汽水歌单 ID 或分享链接，格式同「汽水音乐歌单导入」（也可用 `url` / `id`） |

**响应示例:**
```json
{
  "success": true,
  "message": "ok",
  "data": {
    "code": 0,
    "playlist_id": "7434476168507637799",
    "name": "旅行者必听｜原神全部专辑上线✨",
    "owner": "汽水音乐APP",
    "cover": "https://p3-luna.douyinpic.com/img/...~tplv-b829550vbb-resize:960:960.png",
    "songnum": 2,
    "songlist": [
      {
        "id": "7420006432714688528",
        "name": "经过",
        "album": "原神-「经过 Passing memories」四周年主题曲EP专辑",
        "duration": 215493,
        "cover": "https://p3-luna.douyinpic.com/img/...~tplv-b829550vbb-resize:960:960.png",
        "singer": [
          { "name": "张杰" }
        ]
      }
    ]
  }
}
```

**响应：** 歌单数据放在 `data` 字段中，结构为 `{code, playlist_id, name, owner, cover, songnum, songlist[]}`；`duration` 为毫秒。`playlist_id` 缺失或非法返回 `400`，汽水上游异常或歌单不可访问返回 `502`。

**请求头:** 无需登录。

**响应示例（失败）:**
```json
{"success":false,"message":"歌单参数无效"}
```

**状态码:** `200` 成功；`400` 参数无效；`502` 上游不可用。


### 7. 落雪歌单文件解析

`POST /loser/lxmc/inspect`

上传落雪音乐导出的 `.lxmc` 文件，返回文件中包含的歌单摘要。支持单歌单、全部歌单以及包含歌单的完整数据备份等标准 `.lxmc` 结构；该接口只解析并返回元数据，不会创建歌单或开始导入。

**请求头:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**请求参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `file` | 文件 | 是 | 落雪音乐导出的 `.lxmc` 文件（支持单歌单、全部歌单和包含歌单的完整数据备份），最大 4 MiB |

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "落雪歌单解析成功",
  "data": {
    "totalTrackCount": 3,
    "playlists": [
      {
        "id": "default",
        "name": "试听列表",
        "trackCount": 2,
        "sources": {
          "wy": 1,
          "kg": 1
        }
      },
      {
        "id": "favorite",
        "name": "我的收藏",
        "trackCount": 1,
        "sources": {
          "tx": 1
        }
      }
    ]
  }
}
```

**状态码:**
- `200`：解析成功。
- `400`：缺少文件、文件不是有效的 `.lxmc` 文件。
- `401`：未登录或令牌无效。
- `413`：上传文件过大。
- `415`：未使用 `multipart/form-data`。

### 8. 落雪歌单导入

`POST /loser/lxmc/pull`

上传 `.lxmc` 文件并选择其中一个歌单或全部歌单开始后台匹配导入。开始导入前发生错误时返回普通 JSON；成功开始后响应为 `text/event-stream`，事件结构与「SSE 事件」一致。

**请求头:**
```
Authorization: Bearer <token>
Content-Type: multipart/form-data
```

**请求参数:**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `file` | 文件 | 是 | 落雪音乐导出的 `.lxmc` 文件（支持单歌单、全部歌单和包含歌单的完整数据备份），最大 4 MiB |
| `playlistId` | 字符串 | 文件仅含一个歌单时可选 | `inspect` 返回的文件内歌单 `id`；传 `all` 表示文件内全部歌单 |
| `targetPlaylistId` | 整数 | 二选一 | 导入到已有站内歌单，必须是本人的歌单，否则 `403` |
| `targetPlaylistName` | 字符串 | 二选一 | 新建站内歌单并导入，名称不超过 255 字且不含违禁词 |

**响应示例（成功，SSE）:**
```
event: start
data: {"source":"lxmc","total":2,"targetPlaylistId":12,"targetPlaylistCreated":false}

event: track
data: {"index":0,"total":2,"source":"lxmc","sourceId":"123","title":"第一首","artist":"歌手甲","status":"matching","musicId":null,"fileUrl":null,"playlistAdded":false,"message":null}

event: done
data: {"total":2,"imported":1,"existed":1,"failed":0}
```

**响应示例（失败）:**
```json
{
  "success": false,
  "message": "文件包含多个歌单，请先选择要导入的歌单"
}
```

**状态码:**
- `200`：开始导入，随后通过 SSE 返回进度与结果。
- `400`：文件无效、缺少文件、文件包含多个歌单但未提供 `playlistId`，或未指定导入目标。
- `401`：未登录或令牌无效。
- `403`：目标歌单不属于当前用户。
- `404`：指定的文件内歌单不存在。
- `413`：上传文件过大。
- `415`：未使用 `multipart/form-data`。

**说明:**

- 兼容落雪音乐各代标准歌单导出及包含歌单的完整数据备份；仅包含设置的备份文件不包含可导入歌单。
- 文件内可能包含多个歌单；网页端先调用 `inspect` 让用户选择单个歌单或全部歌单，再上传同一文件调用 `pull`。
- 选择 `all` 时，按文件内歌单顺序合并全部曲目并导入同一个目标歌单；SSE 的 `total` 为合并后的总曲目数。
- 曲目按歌名与歌手先匹配站内曲库，未命中时沿用其它外部歌单导入的补全规则；失败曲目不会中断其余曲目。
- 导入结束（成功或失败）后会给发起人写入一条 `playlist_import` 站内消息。

### 9. 初始化 Apple Music 网页授权

**端点:** `POST /loser/apple/web-token`

登录 NekoMusic 后，在用户进入私人资料库时调用。响应中的 `developerToken` 仅用于初始化当前站点的 MusicKit JS，`expiresIn` 为剩余有效期（秒）。该令牌不代表用户已同意访问资料库。

**请求头:**

```http
Authorization: Bearer <token>
Origin: https://music.nekocore.cn
```

`Origin` 由浏览器自动发送，应为当前站点的网页来源。

**请求体:** 无。请求示例使用浏览器同源请求，`token` 为本站登录令牌。

```javascript
const response = await fetch('/loser/apple/web-token', {
  method: 'POST',
  headers: { Authorization: `Bearer ${token}` },
  cache: 'no-store'
})
const body = await response.json()
if (!response.ok) throw new Error(body.message)
const music = await MusicKit.configure({
  developerToken: body.data.developerToken,
  app: { name: 'NekoMusic', build: '1.0' }
})
```

**响应示例（成功，200）:**

```json
{
  "success": true,
  "message": "ok",
  "data": {
    "developerToken": "<developer-token>",
    "expiresIn": 900
  }
}
```

**响应示例（失败，403）:**

```json
{ "success": false, "message": "当前网页地址未获准使用 Apple Music 授权" }
```

**状态码:**

| 状态码 | 含义 |
|--------|------|
| `200` | 返回当前网页可用的开发者令牌。 |
| `400` | 接口 URL 含查询参数或请求体过大。 |
| `401` | 未登录 NekoMusic 或登录已过期。 |
| `403` | 缺少网页来源或当前来源未获准授权。 |
| `503` | 当前站点尚未启用 Apple Music 导入或网页授权。 |

**浏览器授权流程**

1. 按 [Apple 官方接入指南](https://js-cdn.music.apple.com/musickit/v3/docs/iframe.html?path=%2Fstory%2Fget-started--page) 加载 MusicKit JS v3，脚本就绪后执行上面的初始化。开发者令牌到期前重新获取并配置。
2. 向用户说明将读取歌单和曲目信息以匹配站内音乐。在「连接 Apple Music」点击事件中直接调用 `await music.authorize()`，由 Apple 窗口处理登录和授权。用户取消时停止本次读取。
3. 将 SDK 提供的 `music.musicUserToken` 作为下方两个接口的 `musicUserToken` 表单字段。由客户端自动填写，无需用户查找或粘贴凭据。只在确认属于当前本站账号时复用授权。
4. 用户断开连接时调用 `await music.unauthorize()` 并清空私人歌单列表。收到 `403` 且 `code` 为 `APPLE_AUTH_REQUIRED` 时，清除失效的授权并让用户重新连接。普通的目标歌单权限错误无需重新授权。

### 10. 读取 Apple Music 资料库歌单

**端点:** `POST /loser/apple/library`

列出用户授权访问的私人资料库歌单，供用户选择导入来源。此步骤不会创建或修改站内歌单。已有公开分享链接时，可直接[发起导入](#11-导入-apple-music-歌单)。

**请求头:**

```http
Authorization: Bearer <token>
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
```

**请求体:**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `musicUserToken` | 字符串 | 是 | [网页授权](#9-初始化-apple-music-网页授权)成功后由 MusicKit 提供，最长 8192 个字符。 |

**请求示例（表单正文）:**

```text
musicUserToken=MUSICKIT_USER_TOKEN
```

**响应示例（成功，200）:**

```json
{
  "success": true,
  "data": {
    "playlists": [
      { "id": "p.ABC123", "name": "通勤歌单" },
      { "id": "p.DEF456", "name": "收藏歌曲" }
    ]
  }
}
```

`data.playlists` 可能为空。展示 `name`，将用户选中项的 `id` 原样传给导入接口的 `playlistId`。只有列表中包含「收藏歌曲」时，才能将其作为资料库歌单导入。

**响应示例（未登录，401）:**

```json
{ "success": false, "message": "请先登录 NekoMusic" }
```

**响应示例（Apple Music 需要重新授权，403）:**

```json
{ "success": false, "code": "APPLE_AUTH_REQUIRED", "message": "Apple Music 授权已失效，请重新连接" }
```

**状态码:**

| 状态码 | 含义 |
|--------|------|
| `200` | 已返回资料库歌单列表。 |
| `400` | 缺少 Music User Token、令牌格式错误、请求包含查询参数或表单过大。 |
| `401` | 未登录 NekoMusic 或登录状态无效。 |
| `403` | `APPLE_AUTH_REQUIRED`，请重新连接 Apple Music。 |
| `415` | 请求体未使用 `application/x-www-form-urlencoded`。 |
| `429` | 服务繁忙，请稍后重试。 |
| `502` | 无法读取 Apple Music 资料库，请检查 Apple 授权或稍后重试。 |
| `503` | 当前站点尚未启用 Apple Music 导入。 |

### 11. 导入 Apple Music 歌单

**端点:** `POST /loser/apple/pull`

根据请求的 `Content-Type` 选择导入方式。两种方式都要求登录 NekoMusic，成功后返回相同格式的 [SSE 事件](#12-sse-事件)。目标歌单遵循站内歌单的可见性规则。

#### 本地资料库匹配导入

客户端在本机解析资料库文件或粘贴的清单，按来源顺序提交用户选中的曲目。只匹配站内曲库，不需要 Apple 开发者配置、Apple 登录或 Music User Token。请勿上传原始文件或其他个人信息。

**请求示例**

```http
POST /loser/apple/pull HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json; charset=UTF-8

{
  "targetPlaylistName": "通勤",
  "tracks": [
    { "title": "第一首", "artist": "歌手甲" },
    { "title": "第二首", "artist": "歌手乙" }
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `targetPlaylistName` | 字符串 | 创建歌单，名称去除首尾空白后为 1 至 255 个字符。与 `targetPlaylistId` 二选一。 |
| `targetPlaylistId` | 正整数 | 追加到本人已有歌单。 |
| `tracks` | 数组 | 每次提交 1 至 500 首，JSON 正文不超过 1 MiB。每项仅包含 `title` 和 `artist`。 |
| `title`、`artist` | 字符串 | 必填，分别为歌名和歌手，去除首尾空白后各 1 至 255 个字符，不能包含控制字符。 |

大资料库依次提交多批。首批的 `start.targetPlaylistId` 是后续批次使用的目标 ID。等待当前批次的 `done` 再继续，每批单独统计并发出导入通知。中断时可向同一目标重试未完成批次，已有歌曲自动去重。

响应沿用下方的 SSE 格式，`source` 为 `apple`，`sourceId` 为空字符串。站内命中返回 `existed`，实际加入以 `playlistAdded` 为准。未匹配到的歌曲返回 `failed`，不发起外部补全。参数、条数或正文大小不符合要求时返回 `400`。

#### 在线导入

通过公开分享链接或私人资料库歌单 ID 导入。Apple Music 仅提供曲目元数据，导入时优先匹配站内曲库，未命中的曲目可由已启用的扩展补全。导入结果不包含 Apple Music 音频直链。

**请求头:**

```http
Authorization: Bearer <token>
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
```

**请求体:**

| 字段 | 类型 | 必填条件 | 说明 |
|------|------|----------|------|
| `mode` | 字符串 | 必填 | `catalog` 表示公开分享链接，`library` 表示私人资料库。 |
| `playlistUrl` | 字符串 | `catalog` | 完整的 HTTPS 歌单链接，最长 2048 个字符。支持 `https://music.apple.com/{地区}/playlist/{名称}/pl.…`，也可省略名称段。地区为两位字母，例如 `cn`。 |
| `playlistId` | 字符串 | `library` | [资料库歌单列表](#10-读取-apple-music-资料库歌单)中选中的 `id`，例如 `p.ABC123`。 |
| `musicUserToken` | 字符串 | `library` | 读取该资料库时使用的 Music User Token，发起导入时需再次提交。公开链接无需此字段。 |
| `targetPlaylistId` | 正整数 | 二选一 | 追加到当前用户拥有的站内歌单。 |
| `targetPlaylistName` | 字符串 | 二选一 | 新建站内歌单。名称去除首尾空白后须为 1 至 255 个字符，且不含违禁词。 |

**请求示例（公开链接，追加到已有歌单）:**

```text
mode=catalog&playlistUrl=https%3A%2F%2Fmusic.apple.com%2Fcn%2Fplaylist%2Fexample%2Fpl.abc123&targetPlaylistId=12
```

**请求示例（私人资料库，新建歌单）:**

```text
mode=library&playlistId=p.ABC123&musicUserToken=MUSICKIT_USER_TOKEN&targetPlaylistName=My+Playlist
```

示例中的 `MUSICKIT_USER_TOKEN` 表示客户端从 MusicKit 自动取得的授权值，链接和歌单 ID 仅为示例。浏览器可用 `URLSearchParams` 对原始字段值编码，再用 `fetch` 发送 POST 请求。请勿将 Music User Token 写入 URL、日志或本地存储。

**响应示例（成功，200，`text/event-stream`）:**

```text
: connected

event: start
data: {"source":"apple","total":1,"targetPlaylistId":12,"targetPlaylistCreated":false}

event: track
data: {"index":0,"total":1,"source":"apple","sourceId":"123456789","title":"第一首","artist":"歌手甲","status":"matching","musicId":null,"fileUrl":null,"playlistAdded":false,"message":null}

event: track
data: {"index":0,"total":1,"source":"apple","sourceId":"123456789","title":"第一首","artist":"歌手甲","status":"existed","musicId":42,"fileUrl":"/api/music/file/42","playlistAdded":true,"message":null}

event: done
data: {"total":1,"imported":0,"existed":1,"failed":0}
```

先检查 HTTP 状态码与响应类型。导入开始前的错误返回 JSON。收到事件流后，按 [SSE 事件](#12-sse-事件)处理进度，收到 `done` 或 `error` 时结束。示例中歌曲已在站内曲库，因此计入 `existed`，同时 `playlistAdded: true` 表示本次已将它加入目标歌单。

**响应示例（失败，400）:**

```json
{ "success": false, "message": "Apple Music 歌单没有可导入的歌曲" }
```

**状态码:**

| 状态码 | 含义 |
|--------|------|
| `200` | 已建立 SSE 流，最终结果以事件为准。 |
| `400` | 来源模式、链接、资料库参数或目标歌单参数无效，歌单没有可导入的歌曲，URL 含查询参数，或表单过大。 |
| `401` | 未登录 NekoMusic 或登录状态已失效。 |
| `403` | 无权修改指定的目标歌单，或 Apple Music 需要重新授权（`code` 为 `APPLE_AUTH_REQUIRED`）。 |
| `415` | 请使用本地清单的 `application/json` 或在线导入的 `application/x-www-form-urlencoded`。 |
| `429` | 服务繁忙，请稍后重试。 |
| `500` | 创建目标歌单或启动进度流失败。 |
| `502` | Apple Music 歌单读取失败，请检查链接、访问权限或 Apple 授权后重试。 |
| `503` | 当前站点尚未启用 Apple Music 在线导入。 |

### 12. SSE 事件

响应 `Content-Type: text/event-stream`，连接后先发送注释帧 `: connected`，随后推送：

| 事件 | 载荷 |
|------|------|
| `start` | `{source,total,targetPlaylistId,targetPlaylistCreated}` |
| `track` | `{index,total,source,sourceId,title,artist,status,musicId,fileUrl,playlistAdded,message}` |
| `progress` | `{index,total,sourceId,bytes,totalBytes,percent}` |
| `done` | `{total,imported,existed,failed}` |
| `error` | `{message}` |

- `source` 为 `netease`、`qq`、`kugou`、`qishui`、`lxmc` 或 `apple`。`sourceId` 分别为网易云歌曲 ID、QQ 歌曲 `mid`、酷狗歌曲 `hash`、汽水歌曲 ID、落雪文件内的原始来源 ID 或 Apple Music 目录歌曲 ID。
- Apple Music 曲目没有目录歌曲 ID 时，`sourceId` 为空字符串。客户端可用 `index` 关联同一次导入中同一首曲目的进度与结果。
- `targetPlaylistCreated`：目标歌单是否为本次新建。
- `status`：`downloading`（下载中）、`matching`（匹配中）、`imported`（本次新入库）、`existed`（站内曲库已有该曲目）、`failed`（失败，见 `message`）。
- `playlistAdded` 表示曲目是否在本次导入中加入目标歌单。请以该曲目的终态事件为准。匹配中、重复、已在目标歌单中或导入失败时都可能为 `false`。
- `progress` 为下载阶段进度，`percent` 为 `-1` 表示上游未返回 `Content-Length`。
- 曲目入库后用返回的 `musicId`，通过 `GET /api/music/file/{musicId}` 播放或下载。

**SSE 示例**：

```
event: start
data: {"source":"netease","total":75,"targetPlaylistId":12,"targetPlaylistCreated":false}

event: track
data: {"index":0,"total":75,"source":"netease","sourceId":"380090690","title":"M&E","artist":"KVKS","status":"downloading","musicId":null,"fileUrl":null,"playlistAdded":false,"message":null}

event: progress
data: {"index":0,"total":75,"sourceId":"380090690","bytes":1048576,"totalBytes":5762808,"percent":18}

event: track
data: {"index":0,"total":75,"source":"netease","sourceId":"380090690","title":"M&E","artist":"KVKS","status":"imported","musicId":1234,"fileUrl":"/api/music/file/1234","playlistAdded":true,"message":null}

event: done
data: {"total":75,"imported":70,"existed":3,"failed":2}
```

**前端集成示例（仅适用于支持 GET 的四个来源）**

```javascript
const token = localStorage.getItem('userToken');
const base = 'https://music.nekocore.cn/loser';

// 方式一：导入到已有歌单（targetPlaylistId）
const neteaseUrl = `${base}/netease/pull?playlistId=7011264340&targetPlaylistId=12&token=${encodeURIComponent(token)}`;
// 方式二：新建歌单导入（targetPlaylistName）
const qqUrl = `${base}/qq/pull?disstid=7011264340&targetPlaylistName=${encodeURIComponent('我的导入歌单')}&token=${encodeURIComponent(token)}`;
// 方式三：酷狗歌单导入（listid 支持数字 ID / 链接 / gcid 分享链接）
const kugouUrl = `${base}/kugou/pull?listid=${encodeURIComponent('1234567')}&targetPlaylistId=12&token=${encodeURIComponent(token)}`;
// 方式四：汽水音乐歌单导入（playlist_id 支持数字 ID / 分享链接 / 短链）
const qishuiUrl = `${base}/qishui/pull?playlist_id=${encodeURIComponent('7434476168507637799')}&targetPlaylistId=12&token=${encodeURIComponent(token)}`;

function importPlaylist(url) {
  const es = new EventSource(url);
  es.addEventListener('start', e => console.log('start', JSON.parse(e.data)));
  es.addEventListener('track', e => console.log('track', JSON.parse(e.data)));
  es.addEventListener('progress', e => console.log('progress', JSON.parse(e.data)));
  es.addEventListener('done', e => { console.log('done', JSON.parse(e.data)); es.close(); });
  es.addEventListener('error', e => { console.error('导入失败', e); es.close(); });
}

importPlaylist(neteaseUrl);
// importPlaylist(kugouUrl);
```

**说明**：上述导入接口必须携带用户令牌，且必须指定 `targetPlaylistId` 或 `targetPlaylistName`；站外匹配与下载全部在服务端完成。`source` 为 `kugou`、`qishui`、`lxmc` 或 `apple` 时曲目只有元数据，后端会先做站内匹配、再按歌名与歌手补全。

---

## 一起听 API

### 概述

一起听房间只由 NekoMusic 客户端创建和加入。网页端 `/together/{token}` 不提供房间操作，只负责把随机房间地址交给已安装的 NekoMusic 客户端。

房间规则：

- 创建房间不需要房间名、人数、播放列表等任何参数。
- 每个房间最多 10 个不同账号同时存在；同一账号多标签页或多连接不重复占名额。
- 创建后自动生成一个空的房间临时播放列表。
- 同一个 `trackId` 在一个房间的临时播放列表中最多只能出现一次；重复添加会被拒绝，“播放全部”会按原顺序自动去重。
- 房间内所有成员拥有相同的播放和临时歌单操作权限。
- 临时播放列表不写入用户歌单，房间结束后消失。
- 最后一条 WebSocket 连接断开后，房间地址和共享播放列表保留 30 分钟。保留期内可重新加入；重新建立连接后，下次从最后一条连接断开时重新计时。房主主动关闭房间会立即结束；房间不会跨服务端重启保留。
- 所有播放状态和列表变更由服务端确认后，通过 WebSocket 推送给房间内所有客户端。

### 认证

除 `/together/{token}` 网页外，以下接口都需要：

```text
Authorization: <token>
```

### 1. 创建房间

**端点:** `POST /api/listen/rooms`

**请求头:**

```text
Authorization: <token>
```

无请求体。服务端自动创建房间、空临时播放列表，并返回可分享的随机 URL。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "房间已创建",
  "data": {
    "url": "https://music.nekocore.cn/together/J8mY2qW9xK4vN7bT1cR6pA"
  }
}
```

**状态码:**

- `200`: 创建成功
- `401`: 未登录或令牌无效
- `429`: 请求过于频繁
- `503`: 一起听服务暂时不可用

### 2. 通过房间地址加入

客户端从随机 URL 中取出路径最后一段作为 `token`。

**端点:** `POST /api/listen/rooms/{token}/join`

**请求头:**

```text
Authorization: <token>
```

无请求体。接口幂等：同一账号重复调用不会重复占用名额。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "已加入一起听房间",
  "data": {
    "ticket": "短时一次性实时连接凭证",
    "room": {
      "type": "snapshot",
      "revision": 0,
      "token": "J8mY2qW9xK4vN7bT1cR6pA",
      "ownerUserId": 42,
      "memberCount": 1,
      "maxMembers": 10,
      "serverTime": 1763000000000,
      "members": [
        {
          "userId": 42,
          "nickname": "小明",
          "owner": true,
          "online": false
        }
      ],
      "playlist": {
        "revision": 0,
        "items": [],
        "currentEntryId": null,
        "repeatMode": "list_repeat"
      },
      "playback": {
        "currentEntryId": null,
        "playing": false,
        "positionMs": 0,
        "effectiveAt": 1763000000000,
        "repeatMode": "list_repeat"
      }
    }
  }
}
```

**状态码:**

- `200`: 加入成功
- `401`: 未登录或令牌无效
- `403`: 不是房间成员
- `404`: 房间不存在或已结束
- `409`: 房间已达到 10 个不同账号
- `503`: 实时连接凭证暂时无法签发

### 3. 重新获取实时连接凭证

**端点:** `POST /api/listen/rooms/{token}/ticket`

**请求头:**

```text
Authorization: <token>
```

无需请求体。尚为房间成员的客户端可用新凭证重新连接；若返回 `403`，可通过加入房间接口重新加入并取得凭证。每次成功建立 WebSocket 后，客户端应使用新快照恢复同步。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "实时连接凭证已签发",
  "data": {
    "ticket": "短时一次性实时连接凭证"
  }
}
```

**状态码:**

- `200`: 签发成功
- `401`: 未登录或凭证无效
- `403`: 不是房间成员
- `404`: 房间不存在或已结束

### 4. 获取房间快照

**端点:** `GET /api/listen/rooms/{token}`

**请求头:**

```text
Authorization: <token>
```

用于客户端重新进入房间后恢复成员、临时播放列表和播放状态。

**响应示例（成功）:**

```json
{
  "success": true,
  "message": "已加入一起听房间",
  "data": {
    "type": "snapshot",
    "revision": 3,
    "token": "J8mY2qW9xK4vN7bT1cR6pA",
    "ownerUserId": 42,
    "memberCount": 2,
    "maxMembers": 10,
    "serverTime": 1763000000000,
    "members": [],
    "playlist": {},
    "playback": {}
  }
}
```

### 5. 离开房间

**端点:** `DELETE /api/listen/rooms/{token}/members/me`

**请求头:**

```text
Authorization: <token>
```

成功后服务端移除该成员并关闭其实时连接。最后一条连接关闭后房间仍按上述规则保留 30 分钟；主动离开的客户端不应自动重新加入。

### 6. 关闭房间

**端点:** `DELETE /api/listen/rooms/{token}`

**请求头:**

```text
Authorization: <token>
```

仅房间 owner 可以关闭。关闭后随机 URL 失效，临时播放列表立即销毁。

### 7. WebSocket 实时连接

**端点:** `WS /api/listen/ws?ticket={ticket}`

服务端可能返回的文字帧：

- `snapshot`: 首次连接或重连后的完整房间快照
- `room.updated`: 成员在线状态或 owner 变化
- `playlist.updated`: 临时播放列表完整更新
- `playback.updated`: 播放状态、当前条目和同步锚点更新
- `clock`: 时钟同步响应
- `error`: 操作失败
- `room.closed`: 房间被 owner 关闭

客户端不自行修改共享列表，只发送操作并等待服务端广播。

#### 时钟同步

客户端发送：

```json
{
  "type": "clock",
  "requestId": "c1",
  "clientTime": 1763000000000
}
```

服务端返回：

```json
{
  "type": "clock",
  "requestId": "c1",
  "clientTime": 1763000000000,
  "serverTime": 1763000000050
}
```

客户端应使用往返时间估算服务器时钟，并按 `playback.effectiveAt` 与 `positionMs` 计算当前应播放位置。

#### 添加歌曲

```json
{
  "type": "control",
  "action": "playlist.add",
  "opId": "2e7d91b7",
  "trackId": 123
}
```

#### 删除歌曲

```json
{
  "type": "control",
  "action": "playlist.remove",
  "opId": "85a6d512",
  "entryId": "q_8f2a1c",
  "playlistRevision": 3
}
```

#### 移动歌曲

`beforeEntryId` 为空或省略时移动到末尾。

```json
{
  "type": "control",
  "action": "playlist.move",
  "opId": "2b9e65c0",
  "entryId": "q_91bb02",
  "beforeEntryId": "q_8f2a1c",
  "playlistRevision": 3
}
```

#### 清空临时播放列表

```json
{
  "type": "control",
  "action": "playlist.clear",
  "opId": "1a72bb4c",
  "playlistRevision": 4
}
```

#### 设置播放模式

```json
{
  "type": "control",
  "action": "playlist.mode",
  "opId": "6934cba1",
  "mode": "list_repeat"
}
```

`mode`: `list_repeat` / `single_repeat` / `shuffle`

#### 播放

```json
{
  "type": "control",
  "action": "playback.play",
  "opId": "a83d7e21",
  "entryId": "q_8f2a1c"
}
```

`entryId` 可省略；省略时播放当前条目，没有当前条目则播放列表第一项。

#### 从歌曲列表直接播放

房间内从搜索结果、排行榜、歌单等位置点播某首歌时使用：

```json
{
  "type": "control",
  "action": "playback.playTrack",
  "opId": "b1f64d20",
  "trackId": 123
}
```

服务端会把该曲目加入房间临时歌单（已在列表中则复用第一条）并立即切到该曲播放。

#### 播放整个列表

房间内点“播放全部”时使用，会替换房间临时歌单并从 `startIndex` 开始播放：

```json
{
  "type": "control",
  "action": "playlist.playList",
  "opId": "924ef961",
  "trackIds": [12, 45, 67],
  "startIndex": 1
}
```

#### 下一首播放

```json
{
  "type": "control",
  "action": "playlist.addNext",
  "opId": "e56a9b31",
  "trackId": 123
}
```

服务端把曲目排到当前条目之后；已在列表中的曲目移动原条目，不重复添加。指定的是当前曲目时，
只安排下一次重播，不改变队列顺序。没有当前条目时，会直接加入并开始播放；否则不会打断或恢复当前播放。

曲终或主动切换到下一首时，优先播放最近一次指定的曲目一次，随后继续按房间的播放模式运行。
该曲目被移除，或者列表被清空或替换时，取消这次安排。

#### 暂停

```json
{
  "type": "control",
  "action": "playback.pause",
  "opId": "18c1e0aa"
}
```

#### 跳转进度

```json
{
  "type": "control",
  "action": "playback.seek",
  "opId": "1f3e990a",
  "positionMs": 42000
}
```

#### 选择条目

```json
{
  "type": "control",
  "action": "playback.select",
  "opId": "fa7e2301",
  "entryId": "q_8f2a1c"
}
```

#### 上一首 / 下一首

```json
{
  "type": "control",
  "action": "playback.prev",
  "opId": "743bda19"
}
```

```json
{
  "type": "control",
  "action": "playback.next",
  "opId": "743bda20"
}
```

#### 列表更新广播

```json
{
  "type": "playlist.updated",
  "revision": 4,
  "token": "J8mY2qW9xK4vN7bT1cR6pA",
  "ownerUserId": 42,
  "memberCount": 2,
  "maxMembers": 10,
  "playlist": {
    "revision": 4,
    "items": [],
    "currentEntryId": null,
    "repeatMode": "list_repeat"
  },
  "actor": {
    "userId": 57,
    "nickname": "小红"
  }
}
```

#### 播放更新广播

```json
{
  "type": "playback.updated",
  "revision": 5,
  "serverTime": 1763000000000,
  "playback": {
    "currentEntryId": "q_8f2a1c",
    "playing": true,
    "positionMs": 42000,
    "effectiveAt": 1763000000000,
    "repeatMode": "list_repeat"
  },
  "actor": {
    "userId": 42,
    "nickname": "小明"
  }
}
```

#### WebSocket 错误

```json
{
  "type": "error",
  "code": "playlist_changed",
  "message": "临时播放列表已变化，请重试",
  "opId": "85a6d512"
}
```

常见错误码：

- `room_full`
- `member_required`
- `playlist_empty`
- `playlist_full`
- `playlist_changed`
- `entry_not_found`
- `track_not_found`
- `bad_position`
- `bad_mode`
- `duplicate_operation`
- `duplicate_track`
- `room_not_found`

客户端应以稳定错误码为准，不要匹配 `message` 文案。

---

## 法律文档 API

隐私政策与用户协议由服务端统一维护，Web、Android 与 PC 客户端都从本接口获取同一份内容。
接口一次返回两种文档的全部语言版本，客户端按自身语言与回落链选择译文，不应再内置固定的政策正文。

### 1. 获取隐私政策与用户协议

**端点:** `GET /api/legal/documents`

**请求头:**

- 无需登录。
- `Accept: application/json`

**响应示例（成功）**

```json
{
  "success": true,
  "data": {
    "schema": "nekomusic-legal/v1",
    "revision": "7f3c2d9e8b1a6c5d4e3f2a1b0c9d8e7f6a5b4c3d2e1f0a9b8c7d6e5f4a3b2c1d",
    "privacyPolicy": {
      "type": "privacy_policy",
      "publishedAt": "2026-06-20",
      "updatedAt": "2026-11-08",
      "effectiveAt": "2026-11-08",
      "translations": {
        "zh-CN": {
          "title": "Neko歌姬计划隐私政策",
          "summary": "本政策说明 Neko歌姬计划在提供网页、Android 与 PC 客户端服务时如何收集、使用、保存、共享和保护您的个人信息。",
          "content": "## 引言\n\n...",
          "contentHash": "0d4a1c..."
        },
        "en": {
          "title": "NekoMusic privacy policy",
          "summary": "This policy explains how NekoMusic collects, uses, stores, shares and protects your personal information...",
          "content": "## Introduction\n\n...",
          "contentHash": "91fe30..."
        }
      }
    },
    "userAgreement": {
      "type": "user_agreement",
      "publishedAt": "2026-09-29",
      "updatedAt": "2026-09-29",
      "effectiveAt": "2026-09-29",
      "translations": {
        "zh-CN": {
          "title": "Neko歌姬计划用户协议",
          "summary": "本协议说明您在使用 Neko歌姬计划网站、Android 客户端与 PC 客户端等服务时的权利与义务。",
          "content": "## 一、协议主体与适用范围\n\n...",
          "contentHash": "6c1b2a..."
        }
      }
    }
  }
}
```

**字段说明:**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `schema` | string | 固定为 `nekomusic-legal/v1` |
| `revision` | string | 当前全部法律文档内容的版本摘要；任一语言、标题、正文或日期变化后都会改变 |
| `privacyPolicy` / `userAgreement` | object | 隐私政策 / 用户协议；字段结构相同 |
| `type` | string | `privacy_policy` 或 `user_agreement` |
| `publishedAt` | string | 发布日期，`YYYY-MM-DD`；可能为空 |
| `updatedAt` | string | 更新日期，`YYYY-MM-DD`；可能为空 |
| `effectiveAt` | string | 生效日期，`YYYY-MM-DD`；可能为空 |
| `translations` | object | 以语言标签为键的译文表；当前可能包含 `zh-CN`、`zh-TW`、`zh-HK`、`en`、`ja`、`ko` |
| `translations[locale].title` | string | 该语言的文档标题 |
| `translations[locale].summary` | string | 该语言的摘要 |
| `translations[locale].content` | string | Markdown 正文，支持二级/三级标题、段落、加粗、链接、引用、列表与表格 |
| `translations[locale].contentHash` | string | 该语言正文的内容摘要 |

**客户端选择语言:** 优先使用当前界面语言；若 `translations` 中没有对应语言，按客户端语言回落链选择，并最终回落到 `zh-CN`。`zh-TW` / `zh-HK` 可回落到 `zh-CN`，`ja` / `ko` 可回落到 `en` 再回落到 `zh-CN`。

**响应示例（失败/未登录）**

```json
{
  "success": false,
  "message": "法律文档暂时不可用"
}
```

**状态码:**

- `200`：成功返回隐私政策与用户协议。
- `304`：请求头 `If-None-Match` 与当前 `ETag` 一致，响应体为空。
- `429`：请求过于频繁。
- `503`：法律文档暂时不可用。

**缓存:** 响应使用 `Cache-Control: public, max-age=60, must-revalidate` 与 `ETag`；客户端和 CDN 可在 60 秒内复用缓存，并通过 `If-None-Match` 再校验。响应与查询参数无关，不需要 `Vary`。

---

## 错误码说明

| 状态码 | 说明 |
|--------|------|
| 200 | 请求成功 |
| 202 | 任务已接受（异步处理中） |
| 400 | 请求参数错误 |
| 401 | 未授权，需要登录或 Token 无效 |
| 403 | 禁止访问，权限不足 |
| 404 | 资源不存在 |
| 409 | 资源状态冲突（如视频尚未渲染完成） |
| 429 | 请求过于频繁或超出每日配额 |
| 503 | 服务不可用（功能关闭或渲染队列已满） |
| 500 | 服务器内部错误 |

### 错误响应格式

```json
{
  "success": false,
  "message": "错误描述"
}
```

- `400` 会指出具体哪个字段不合法（如「musicId 必须为数字」），客户端可直接展示。
- `500` 一律返回上面的通用结构，`message` 固定为「服务器内部错误」，**不含**异常类名、堆栈、服务端路径或请求原文；
  这些细节只写服务端日志。

---

## 前端集成示例

### NekoAuth 登录入口

```javascript
async function openLogin(returnTo = location.pathname) {
  const response = await fetch('https://music.nekocore.cn/api/user/sso/login-entry', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ client: 'web', returnTo })
  });

  const data = await response.json();
  if (data.success && data.data?.url) {
    location.assign(data.data.url);
  }
  return data;
}
```

### 搜索音乐（模糊）

```javascript
async function searchMusic(query) {
  const response = await fetch('https://music.nekocore.cn/api/music/search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ query })
  });

  const data = await response.json();
  // data.results: Music[] | null
  // 封面/音频: `/api/music/cover/${id}`, `/api/music/file/${id}`
  return data;
}
```

### 批量精确搜索音乐

```javascript
async function searchMusicBatch(items) {
  const response = await fetch('https://music.nekocore.cn/api/music/search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      items: items // [{ title: '晴天', artist: '周杰伦' }, ...]
    })
  });

  const data = await response.json();
  // data.results.length === items.length
  // data.results[i] 对应 items[i]，未找到为 null
  return data;
}
```

### 获取收藏列表

```javascript
async function getFavorites() {
  const token = localStorage.getItem('userToken');
  const response = await fetch('https://music.nekocore.cn/api/user/favorites', {
    method: 'GET',
    headers: {
      'Authorization': token
    }
  });
  
  return await response.json();
}
```

### 搜索歌单

```javascript
async function searchPlaylists(query) {
  const response = await fetch('https://music.nekocore.cn/api/playlists/search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      query: query
    })
  });

  const data = await response.json();
  if (data.success) {
    console.log(`搜索到 ${data.total} 个歌单:`, data.results);
    // data.results 是一个数组，包含匹配的歌单
    // 每个歌单包含：
    // - id, name, description, musicCount, createdAt, updatedAt
    // - firstMusicId: 第一首音乐的 ID
    // - firstMusicCover: 第一首音乐的封面 URL
  } else {
    console.error('搜索歌单失败:', data.message);
  }
  return data;
}
```

### 搜索歌手

```javascript
async function searchArtists(query) {
  const response = await fetch('https://music.nekocore.cn/api/artists/search', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      query: query
    })
  });

  const data = await response.json();
  if (data.success) {
    const artist = data.artist;
    console.log(`歌手: ${artist.name}`);
    console.log(`音乐数量: ${artist.musicCount}`);
    console.log(`音乐列表:`, artist.musicList);
    // artist.musicList 是一个数组，包含该歌手的所有音乐
    // 每首音乐包含：id, title, artist, album, duration, fileFormat, language
    // 封面/音频请用 id 拼接：/api/music/cover/{id}、/api/music/file/{id}
  } else {
    console.error('搜索歌手失败:', data.message);
  }
  return data;
}
```

### 获取歌单详情

```javascript
async function getPlaylistDetail(playlistId) {
  // 无需登录即可访问
  const response = await fetch(`https://music.nekocore.cn/api/playlist/${playlistId}`, {
    method: 'GET'
  });

  const data = await response.json();
  if (data.success) {
    console.log('歌单详情:', data.playlist);
    // data.playlist 包含歌单的基本信息
    // - id: 歌单 ID
    // - userId: 创建者 ID
    // - name: 歌单名称
    // - description: 歌单描述
    // - musicCount: 音乐数量
    // - createdAt: 创建时间
    // - updatedAt: 更新时间
  } else {
    console.error('获取歌单详情失败:', data.message);
  }
  return data;
}
```

### 创建歌单

```javascript
async function createPlaylist(name, description) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/playlist/create', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: name,
      description: description
    })
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('歌单创建成功:', data.playlist);
  } else {
    console.error('歌单创建失败:', data.message);
  }
  return data;
}
```

### 获取歌单列表

```javascript
async function getPlaylists() {
  const token = localStorage.getItem('userToken');

  const response = await fetch('https://music.nekocore.cn/api/user/playlists', {
    method: 'GET',
    headers: {
      'Authorization': token
    }
  });

  const data = await response.json();
  if (data.success) {
    console.log('获取到我的歌单列表:', data.playlists);
    // data.playlists 只包含当前用户创建的歌单
    // 不会混合其他用户的歌单
  } else {
    console.error('获取歌单列表失败:', data.message);
  }
  return data;
}
```

### 更新歌单

```javascript
async function updatePlaylist(playlistId, name, description) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/playlist/update', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      id: playlistId,
      name: name,
      description: description
    })
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('歌单更新成功:', data.playlist);
  } else if (data.message === '无权限修改此歌单') {
    alert('您没有权限修改此歌单');
  } else {
    console.error('歌单更新失败:', data.message);
  }
  return data;
}
```

### 删除歌单

```javascript
async function deletePlaylist(playlistId) {
  const token = localStorage.getItem('userToken');

  const response = await fetch('https://music.nekocore.cn/api/user/playlist/delete', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      id: playlistId
    })
  });

  const data = await response.json();
  if (data.success) {
    console.log('歌单删除成功');
    // 可以在这里刷新歌单列表
  } else if (data.message === '无权限删除此歌单') {
    alert('您没有权限删除此歌单');
  } else {
    console.error('歌单删除失败:', data.message);
  }
  return data;
}
```

### 获取歌单音乐列表

```javascript
async function getPlaylistMusic(playlistId) {
  // 无需登录即可访问
  const response = await fetch(`https://music.nekocore.cn/api/user/playlist/music/${playlistId}`, {
    method: 'GET'
  });

  const data = await response.json();
  if (data.success) {
    console.log(`获取到 ${data.total} 首音乐:`, data.musicList);
    // data.musicList 是一个数组，包含歌单中的所有音乐
  } else {
    console.error('获取歌单音乐列表失败:', data.message);
  }
  return data;
}
```

### 添加音乐到歌单

`musicIds` 可为单个数字或数字数组；请求体使用 `musicIds` 数组与后端批量语义一致（也可继续只传 `musicId`）。

```javascript
async function addMusicToPlaylist(playlistId, musicIds) {
  const token = localStorage.getItem('userToken');
  const ids = Array.isArray(musicIds) ? musicIds : [musicIds];

  const response = await fetch('https://music.nekocore.cn/api/user/playlist/music/add', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      playlistId: playlistId,
      musicIds: ids
    })
  });

  const data = await response.json();
  if (data.success) {
    console.log('添加成功', data.addedCount, data.message);
  } else if (data.failedMusicIds) {
    console.warn('部分未添加', data.failedMusicIds, data.message);
  } else {
    console.error('添加失败:', data.message);
  }
  return data;
}
```

### 从歌单中移除音乐

`musicIds` 可为单个数字或数字数组；请求体使用 `musicIds` 数组与后端批量语义一致（也可继续只传 `musicId`）。

```javascript
async function removeMusicFromPlaylist(playlistId, musicIds) {
  const token = localStorage.getItem('userToken');
  const ids = Array.isArray(musicIds) ? musicIds : [musicIds];

  const response = await fetch('https://music.nekocore.cn/api/user/playlist/music/remove', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      playlistId: playlistId,
      musicIds: ids
    })
  });

  const data = await response.json();
  if (data.success) {
    console.log(data.message || '音乐从歌单中移除成功', data.removedCount != null ? `removedCount=${data.removedCount}` : '');
    // 可以在这里刷新歌单内容
  } else if (data.message === '无权限修改此歌单') {
    alert('您没有权限修改此歌单');
  } else if (Array.isArray(data.failedMusicIds) && data.failedMusicIds.length) {
    console.error('部分音乐未能移除', data.failedMusicIds, 'removedCount=', data.removedCount);
    alert(data.message || '部分音乐未能从歌单中移除');
  } else {
    console.error('音乐从歌单中移除失败:', data.message);
  }
  return data;
}
```

### 获取收藏歌单列表

```javascript
async function getFavoritePlaylists() {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/favorite-playlists', {
    method: 'GET',
    headers: {
      'Authorization': token
    }
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('收藏歌单列表:', data.playlists);
    // data.playlists 包含用户收藏的所有歌单
    // 每个歌单包含：
    // - id, name, description, musicCount
    // - createdAt, updatedAt, favoriteTime (Unix时间戳)
    // - creator: 创建者信息 {id, nickname}
  } else {
    console.error('获取收藏歌单列表失败');
  }
  return data;
}
```

### 收藏歌单

```javascript
async function favoritePlaylist(playlistId) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch('https://music.nekocore.cn/api/user/favorite-playlists', {
    method: 'POST',
    headers: {
      'Authorization': token,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      playlistId: playlistId
    })
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('收藏歌单成功');
    // 可以在这里刷新收藏列表
  } else if (data.message.includes('已收藏')) {
    alert('您已经收藏过这个歌单了');
  } else {
    console.error('收藏歌单失败:', data.message);
  }
  return data;
}
```

### 取消收藏歌单

```javascript
async function unfavoritePlaylist(playlistId) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch(`https://music.nekocore.cn/api/user/favorite-playlists/${playlistId}`, {
    method: 'DELETE',
    headers: {
      'Authorization': token
    }
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('取消收藏歌单成功');
    // 可以在这里刷新收藏列表
  } else {
    console.error('取消收藏歌单失败:', data.message);
  }
  return data;
}
```

### 获取收藏歌单内音乐

```javascript
async function getFavoritePlaylistMusic(playlistId) {
  const token = localStorage.getItem('userToken');
  
  const response = await fetch(`https://music.nekocore.cn/api/user/favorite-playlists/${playlistId}`, {
    method: 'GET',
    headers: {
      'Authorization': token
    }
  });
  
  const data = await response.json();
  if (data.success) {
    console.log('歌单音乐列表:', data.music);
    // data.music 包含歌单内的所有音乐
    // 每首音乐包含：
    // - id, title, artist, album, duration, filename, position
  } else if (data.message === '用户未收藏该歌单') {
    alert('您未收藏该歌单，无法查看音乐');
  } else {
    console.error('获取歌单音乐失败:', data.message);
  }
  return data;
}
```

---

## 注意事项

1. **CORS:** 所有 API 都支持跨域请求
2. **Token 管理:** 用户 Token 由 NekoAuth 签发，第一方登录默认有效期为 365 天；修改密码、管理员重置密码、账号停用、主动登出或 NekoAuth 吊销后立即失效。客户端应把 401 / `Token 失效` 视为需要重新登录，而不是尝试复用旧 token。
3. **错误处理:** 所有 API 都返回统一的 JSON 格式，包含 `success` 和 `message` 字段
4. **速率限制:** 建议客户端实现适当的请求速率限制，避免频繁请求
5. **头像上传:**
   - 支持的图片格式：jpg, jpeg, png, gif, webp, bmp
   - 最大文件大小：10MiB
   - 只允许图片类型文件上传，会严格验证 MIME 类型
   - 头像上传转发到 NekoAuth，NekoMusic 不再独立保存头像文件
6. **密码修改:**
   - 新密码长度不能少于 6 位
   - 新密码不能与原密码相同
   - 需要提供正确的原密码才能修改
   - 使用 Argon2 算法加密密码
7. **歌单管理:**
   - 每个歌单都有唯一的 ID 和创建者（user_id）
   - 任何用户（包括未登录用户）都可以搜索歌单、查看歌单详情和歌单内容
   - 任何登录用户可以查看自己创建的歌单列表（不会混合其他用户的歌单）
   - 只有歌单的创建者才能更新和删除歌单（通过 token 验证）
   - 删除歌单会级联删除歌单中的所有音乐关联
   - 歌单名称长度限制：255 个字符
   - 歌单描述长度限制：500 个字符
   - `musicCount` 字段会自动更新，无需手动维护
   - 歌单按创建时间倒序排列（最新的在前面）
   - 响应中包含 `userId` 字段，可以识别歌单的创建者
   - 歌单不包含封面字段，客户端应根据歌单中的音乐列表自动选择封面（如使用第一首音乐的封面）
   - 新增 API：`POST /api/playlist/{id}` - 获取歌单详情（无需登录）
   - 新增 API：`POST /api/playlists/search` - 搜索歌单（无需登录）
   - 新增 API：`POST /api/artists/search` - 搜索歌手（无需登录）
   - 获取歌单音乐列表 API 已移除登录要求，任何用户都可以访问
   - 获取歌单列表 API 只返回当前用户的歌单，不会混合其他用户的歌单
   - 搜索歌单 API 会返回歌单的第一首音乐封面 URL，方便客户端展示
   - 搜索歌单 API 使用 POST 方式，参数在请求体中传递
   - 搜索歌手 API 会返回匹配到的第一个歌手及其所有音乐列表
   - 搜索歌手 API 返回的音乐列表包含完整的音乐信息
   - 获取歌单列表 API 只返回当前用户的歌单，不会混合其他用户的歌单
   - 搜索歌单 API 会返回歌单的第一首音乐封面 URL，方便客户端展示
   - 搜索歌单 API 使用 POST 方式，参数在请求体中传递

8. **VIP 与会员:**
   - 用户登录响应 `data.user` 中含 `isVip`、`vipExpiresAt`（与歌单列表根级字段含义一致）。
   - `GET /api/user/playlists` 响应根级含 `isVip`、`vipExpiresAt`，便于未再次登录时刷新会员状态。
   - `GET /api/vip/pricing` 公开读取价目表（无需登录）。
   - `POST /api/vip/pay/create` 需要登录，用于根据 `pricingId` 发起 VIP 购买并返回收银台地址或二维码。
9. **忘记密码:**
   - 浏览器入口通过 `POST /api/user/sso/password-reset-url` 获取 NekoAuth 找回密码地址，由 NekoAuth 完成人机验证、邮箱验证码、新密码设置与 token 失效。

10. **分享视频渲染:**
   - 创建任务与查询状态需要登录；下载成片 **无需登录**。
   - 非 VIP 必须 `watermarked: true`，否则 403；前端与后端均需校验。
   - 创建成功后后台异步渲染，完成后邮件通知（HTML）并附 `/api/video/render/{jobId}/download` 链接。
   - 建议前端：水印确认弹窗 → 提交后 toast 提示查收邮件，勿全屏阻塞轮询。

11. **收藏歌单:**
   - 用户可以收藏其他用户创建的歌单
   - 收藏歌单需要登录，通过 Authorization header 验证
   - 同一用户不能重复收藏同一个歌单
   - 只有收藏过该歌单的用户才能查看歌单内的音乐（权限控制）
   - 取消收藏歌单后，无法再查看该歌单内的音乐
   - 收藏歌单列表按收藏时间倒序排列（最新收藏的在前面）
   - 收藏歌单列表包含歌单的创建者信息
   - 新增 API：`GET /api/user/favorite-playlists` - 获取收藏歌单列表（需要登录）
   - 新增 API：`POST /api/user/favorite-playlists` - 收藏歌单（需要登录）
   - 新增 API：`DELETE /api/user/favorite-playlists/{id}` - 取消收藏歌单（需要登录）
   - 新增 API：`GET /api/user/favorite-playlists/{id}` - 获取收藏歌单内音乐（需要登录）

12. **外部歌单导入:**
   - 支持网易云、QQ、酷狗、汽水音乐、Apple Music 和落雪音乐 `.lxmc` 文件导入，进度统一通过 SSE 返回。
   - Apple Music 公开链接可直接调用 [`POST /loser/apple/pull`](#11-导入-apple-music-歌单)。私人歌单先[连接 Apple Music](#9-初始化-apple-music-网页授权)，再通过 [`POST /loser/apple/library`](#10-读取-apple-music-资料库歌单) 读取列表。
   - 落雪文件先通过 `POST /loser/lxmc/inspect` 解析文件内歌单，再通过 `POST /loser/lxmc/pull` 导入选中歌单。
   - 导入需要登录，使用 `Authorization` 请求头，并指定 `targetPlaylistId` 或 `targetPlaylistName`。
   - 酷狗、汽水和 Apple Music 仅提供元数据（歌名 / 歌手），入库前会先站内匹配；未命中曲目由已启用的下载扩展处理，否则以 `status: failed` 回报。
   - 另提供 `GET /loser/kugou/getSongListDetail?listid=` 与 `GET|POST /loser/qishui/getSongListDetail?playlist_id=` 代理歌单详情（无需登录，仅元数据）。
   - 汽水歌单支持纯 ID、分享链接与短链；公开歌单免登录，已登录时自动带 `sessionid` 读取私密歌单。

---

## 歌手相关 API

### 1. 搜索歌手

**端点:** `POST /api/artists/search`

**无需登录**

**请求头:**
```
Content-Type: application/json
```

**请求体:**
```json
{
  "query": "string"  // 搜索关键词
}
```

**响应示例（成功）:**
```json
{
  "success": true,
  "message": "搜索成功",
  "artist": {
    "name": "周杰伦",
    "musicCount": 50,
    "musicList": [
      {
        "id": 1,
        "title": "七里香",
        "artist": "周杰伦",
        "album": "七里香",
        "duration": 298,
        "fileFormat": "mp3",
        "language": "中文",
        "maxQuality": "sq",
        "playable": true
      },
      {
        "id": 2,
        "title": "晴天",
        "artist": "周杰伦",
        "album": "叶惠美",
        "duration": 269,
        "fileFormat": "mp3",
        "language": "中文",
        "maxQuality": "hires",
        "playable": false
      }
    ]
  }
}
```

**响应示例（未找到歌手）:**
```json
{
  "success": true,
  "message": "搜索成功",
  "artist": {
    "name": "",
    "musicCount": 0,
    "musicList": []
  }
}
```

**说明:**
- 此 API **无需登录**即可访问
- 搜索关键词会匹配歌手名称（模糊匹配）
- 返回匹配到的**第一个**歌手及其所有音乐
- 返回结果包含：
  - 歌手名称（name）
  - 该歌手的音乐数量（musicCount）
  - 该歌手的所有音乐列表（musicList），包含完整的音乐信息
  - musicList 每项含 `maxQuality`：该曲支持的最高音质，可选 `standard` / `hq` / `sq` / `hires` / `dolby`；尚未探测过时为 `null`
  - musicList 每项含 `playable`：当前请求身份下是否允许播放；未登录、token 无效或普通用户按普通用户处理。禁播曲目仍会返回，但客户端必须置灰并禁止播放、下载或转存
- 如果没有找到匹配的歌手，返回空的歌手信息和空的音乐列表

**注意事项:**
- 搜索关键词不能为空
- 搜索是模糊匹配，使用 `LIKE %keyword%`
- 使用 POST 方式，参数在请求体中传递
- 只返回匹配到的第一个歌手（音乐数量最多的歌手）

**使用场景:**
- 用户搜索歌手以查看该歌手的所有音乐
- 展示歌手的音乐作品集
- 音乐分类浏览

---

## 联系方式

如有问题或建议，请联系：support@nekocore.cn

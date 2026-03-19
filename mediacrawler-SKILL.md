---
name: media-crawler-pro
description: "自媒体平台数据爬取工具。支持爬取/搜索/下载小红书、抖音、快手、B站、微博、贴吧、知乎的笔记、视频、评论、创作者信息。当用户需要爬取自媒体内容、搜索平台关键词、下载视频封面图、获取创作者数据时激活。"
---

# Media Crawler Pro Skill

多平台自媒体爬虫系统，由 4 个子项目组成：签名服务 (SignSrv)、Python 爬虫 (文本数据)、下载服务 (视频/图片)、CookieBridge (Cookie 自动同步)。

## 第零步：环境检查与安装

每次执行爬虫任务前，必须先确认子项目是否已安装。

### 定位项目根目录

项目根目录变量 `$MCR_ROOT` 的确定规则（按优先级）：
1. 如果当前工作目录包含 `MediaCrawlerPro-Python` 子目录，则当前目录即为根目录
2. 否则向上查找父目录，直到找到同时包含 `MediaCrawlerPro-Python` 和 `MediaCrawlerPro-SignSrv` 的目录
3. 如果都找不到，提示用户手动指定 `$MCR_ROOT`

后续所有路径均基于 `$MCR_ROOT`。

### 检查子项目是否存在

```bash
# 自动检测 MCR_ROOT（如果当前目录包含子项目）
if [ -d "./MediaCrawlerPro-Python" ]; then
  MCR_ROOT="$(pwd)"
elif [ -d "../MediaCrawlerPro-Python" ]; then
  MCR_ROOT="$(cd .. && pwd)"
else
  echo "ERROR: 无法自动检测 MCR_ROOT，请手动设置"
  exit 1
fi

# 检查必需子项目
ls "$MCR_ROOT/MediaCrawlerPro-SignSrv/app.py" 2>/dev/null && echo "SignSrv OK" || echo "SignSrv MISSING"
ls "$MCR_ROOT/MediaCrawlerPro-Python/main.py" 2>/dev/null && echo "Python OK" || echo "Python MISSING"
ls "$MCR_ROOT/MediaCrawlerPro-Downloader/DownloadServer/app.py" 2>/dev/null && echo "Downloader OK" || echo "Downloader MISSING"
ls "$MCR_ROOT/MediaCrawlerPro-CookieBridge/server/app.py" 2>/dev/null && echo "CookieBridge OK" || echo "CookieBridge MISSING"
```

### 如果缺少子项目，克隆安装

> **注意**：MediaCrawlerPro 所有仓库均为**私有仓库**，用户的 GitHub 账户必须已被邀请加入组织才能访问。
> 如果 `git clone` 遇到 404 错误，提示用户检查：
> 1. GitHub 账户是否已被邀请加入 MediaCrawlerPro 组织
> 2. 本地 Git/SSH 认证是否正常（`ssh -T git@github.com` 或 `gh auth status`）

```bash
cd "$MCR_ROOT"

# 先验证仓库访问权限（避免 clone 时遇到 404）
gh repo view MediaCrawlerPro/MediaCrawlerPro-SignSrv --json name 2>&1 | grep -q '"name"' \
  && echo "GitHub 仓库访问权限正常" \
  || echo "ERROR: 无法访问私有仓库，请确认 GitHub 账户已加入 MediaCrawlerPro 组织"

# SignSrv 签名服务（所有爬虫功能的前置依赖）
git clone git@github.com:MediaCrawlerPro/MediaCrawlerPro-SignSrv.git
cd MediaCrawlerPro-SignSrv && uv venv && uv pip install -r requirements.txt && cd ..

# Python 爬虫（文本数据爬取）
git clone git@github.com:MediaCrawlerPro/MediaCrawlerPro-Python.git
cd MediaCrawlerPro-Python && uv sync && cd ..

# Downloader 下载服务（视频/图片下载）
git clone git@github.com:MediaCrawlerPro/MediaCrawlerPro-Downloader.git
cd MediaCrawlerPro-Downloader/DownloadServer && uv venv && uv pip install -r requirements.txt && cd ../..

# CookieBridge Cookie 自动同步（可选但推荐）
git clone git@github.com:MediaCrawlerPro/MediaCrawlerPro-CookieBridge.git
cd MediaCrawlerPro-CookieBridge/server && uv sync && cd ../..
```

## 第一步：启动依赖服务

所有爬虫功能都依赖 SignSrv 签名服务。CookieBridge 和 DownloadServer 按需启动。

```bash
# 检查并启动 SignSrv（必需）
curl -s http://localhost:8989/signsrv/pong | grep -q "pong" || \
  (cd "$MCR_ROOT/MediaCrawlerPro-SignSrv" && source .venv/bin/activate && python app.py &)

# 检查并启动 CookieBridge（推荐，自动获取 Cookie）
curl -s http://localhost:8274/ping | grep -q "pong" || \
  (cd "$MCR_ROOT/MediaCrawlerPro-CookieBridge" && ./start.sh &)

# 检查并启动 DownloadServer（仅下载场景需要）
curl -s http://localhost:8205/ping | grep -q "pong" || \
  (cd "$MCR_ROOT/MediaCrawlerPro-Downloader/DownloadServer" && source .venv/bin/activate && python app.py &)
```

## Cookie 管理

### 三种 Cookie 来源（按优先级）

1. **CookieBridge（首选，自动获取）**
   - 检查服务: `curl -s http://localhost:8274/ping`
   - 获取 cookies: `curl -s http://localhost:8274/api/cookies/{platform}`
   - 前提: CookieBridge Server 运行中 + Chrome Extension 已安装并连接
   - 支持全部 7 个平台: xhs, dy, ks, bili, wb, tieba, zhihu
   - Python 爬虫环境变量: `ACCOUNT_POOL_SAVE_TYPE=cookie_bridge`

2. **Excel Account Pool**
   - 文件: `$MCR_ROOT/MediaCrawlerPro-Python/config/accounts_cookies.xlsx`
   - Python 爬虫环境变量: `ACCOUNT_POOL_SAVE_TYPE=xlsx`

3. **MySQL Account Pool**
   - 需要 MySQL 数据库
   - Python 爬虫环境变量: `ACCOUNT_POOL_SAVE_TYPE=mysql`

### Cookie 获取决策流程

```
CookieBridge 在线？
  ├─ 是 → 使用 cookie_bridge 模式
  └─ 否 → Excel 有该平台 cookies？
              ├─ 是 → 使用 xlsx 模式
              └─ 否 → 要求用户提供 cookies 字符串，写入 Excel 或手动设置到 CookieBridge
```

### DownloadServer API 使用 Cookie

DownloadServer API 需在每个请求体中传入 `cookies` 字段。可从 CookieBridge 获取：

```bash
COOKIES=$(curl -s http://localhost:8274/api/cookies/xhs | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['cookies'])")
curl -s -X POST http://localhost:8205/api/v1/content_detail \
  -H 'Content-Type: application/json' \
  -d "{\"platform\": \"xhs\", \"content_url\": \"https://...\", \"cookies\": \"$COOKIES\"}"
```

详见 [references/cookie-bridge.md](references/cookie-bridge.md)

## 第二类功能：获取内容详情 & 下载（DownloadServer API）

**适用场景**：获取单条/多条内容的详情（视频下载 URL、封面图、作者信息、互动数据），以及下载视频/图片。支持平台：xhs、dy、ks、bili。

**重要**：这是获取内容详情的首选方式，不需要修改任何代码，直接调用 HTTP API。

### API 接口

```bash
# 获取内容详情（含视频下载URL、封面图、互动数据）
curl -s -X POST http://localhost:8205/api/v1/content_detail \
  -H 'Content-Type: application/json' \
  -d '{"platform": "xhs", "content_url": "https://...", "cookies": "..."}'

# 查询创作者信息
curl -s -X POST http://localhost:8205/api/v1/creator_query \
  -H 'Content-Type: application/json' \
  -d '{"platform": "dy", "creator_url": "https://...", "cookies": "..."}'

# 查询创作者内容列表（支持分页）
curl -s -X POST http://localhost:8205/api/v1/creator_contents \
  -H 'Content-Type: application/json' \
  -d '{"platform": "dy", "creator_id": "xxx", "cursor": "", "cookies": "..."}'
```

### 下载文件

```bash
curl -L -o video.mp4 "$VIDEO_DOWNLOAD_URL"
curl -L -o cover.jpg "$COVER_URL"
# B站视频需要 Referer
curl -L -H "Referer: https://www.bilibili.com/" -o video.mp4 "$BILI_VIDEO_URL"
```

详细说明见 [references/downloader.md](references/downloader.md)

## 第一类功能：文本数据爬虫（Python CLI）

**适用场景**：关键词搜索、爬取评论、首页推荐、批量爬取。数据存入 SQLite。

### CLI 命令

```bash
# 搜索模式（CookieBridge 自动获取 Cookie）
DB_TYPE=sqlite ACCOUNT_POOL_SAVE_TYPE=cookie_bridge \
  uv run --project "$MCR_ROOT/MediaCrawlerPro-Python" \
  "$MCR_ROOT/MediaCrawlerPro-Python/main.py" \
  --platform xhs --type search --keywords "关键词1,关键词2"

# 如果 CookieBridge 不可用，用 Excel 模式
DB_TYPE=sqlite ACCOUNT_POOL_SAVE_TYPE=xlsx \
  uv run --project "$MCR_ROOT/MediaCrawlerPro-Python" \
  "$MCR_ROOT/MediaCrawlerPro-Python/main.py" \
  --platform xhs --type search --keywords "关键词1,关键词2"

# 首页推荐
DB_TYPE=sqlite ACCOUNT_POOL_SAVE_TYPE=cookie_bridge \
  uv run --project "$MCR_ROOT/MediaCrawlerPro-Python" \
  "$MCR_ROOT/MediaCrawlerPro-Python/main.py" \
  --platform xhs --type homefeed
```

### detail/creator 模式（通过 --urls 传入 URL/ID）

```bash
# detail 模式
DB_TYPE=sqlite ACCOUNT_POOL_SAVE_TYPE=cookie_bridge \
  uv run --project "$MCR_ROOT/MediaCrawlerPro-Python" \
  "$MCR_ROOT/MediaCrawlerPro-Python/main.py" \
  --platform xhs --type detail \
  --urls "https://www.xiaohongshu.com/explore/xxx?xsec_token=xxx&xsec_source=pc_user"

# creator 模式
DB_TYPE=sqlite ACCOUNT_POOL_SAVE_TYPE=cookie_bridge \
  uv run --project "$MCR_ROOT/MediaCrawlerPro-Python" \
  "$MCR_ROOT/MediaCrawlerPro-Python/main.py" \
  --platform dy --type creator \
  --urls "sec_uid1,sec_uid2"
```

各平台 URL/ID 格式见 [references/platforms.md](references/platforms.md)

### 查询爬取结果

```bash
DB_PATH="$MCR_ROOT/MediaCrawlerPro-Python/media_crawler.db"

# 小红书笔记
sqlite3 "$DB_PATH" "SELECT note_id, title, liked_count, source_keyword FROM xhs_note ORDER BY add_ts DESC LIMIT 20;"

# 评论
sqlite3 "$DB_PATH" "SELECT content, nickname, like_count FROM xhs_note_comment WHERE note_id='xxx' ORDER BY create_time DESC;"
```

详细说明见 [references/text-crawler.md](references/text-crawler.md)
SQLite 表结构见 [references/sqlite-tables.md](references/sqlite-tables.md)

## 任务决策流程

| 用户需求 | 使用工具 | 是否需改代码 |
|---------|---------|------------|
| 获取单条内容详情/视频URL/封面图 | DownloadServer API | 否 |
| 下载视频/图片 | DownloadServer API + curl | 否 |
| 获取创作者信息 | DownloadServer API | 否 |
| 关键词搜索 | Python CLI `--type search` | 否 |
| 首页推荐 | Python CLI `--type homefeed` | 否 |
| 爬取评论 | Python CLI `--type detail --urls "..."` | 否 |
| 爬取创作者作品列表+评论 | Python CLI `--type creator --urls "..."` | 否 |

## 端口速查

| 服务 | 端口 | 健康检查 |
|------|------|---------|
| SignSrv | 8989 | `curl http://localhost:8989/signsrv/pong` |
| CookieBridge | 8274 | `curl http://localhost:8274/ping` |
| DownloadServer | 8205 | `curl http://localhost:8205/ping` |

## 注意事项

- 仅供学习和研究目的使用，不得用于商业用途
- 遵守目标平台的使用条款和 robots.txt 规则
- 控制爬取频率（`MAX_CONCURRENCY_NUM=1`, `CRAWLER_TIME_SLEEP=1`）
- 不得进行大规模爬取或对平台造成运营干扰

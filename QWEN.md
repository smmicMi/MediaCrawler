# QWEN.md — MediaCrawler 项目上下文

## 项目概述

MediaCrawler 是一个多平台自媒体数据采集工具，支持小红书、抖音、快手、B站、微博、贴吧、知乎等主流平台的公开信息抓取。核心技术基于 Playwright 浏览器自动化保存登录态，通过 JS 表达式获取签名参数，无需逆向加密算法。

**仅供学习和研究用途，禁止商业用途。**

## 技术栈

| 类别       | 技术                                                    |
| ---------- | ------------------------------------------------------- |
| 语言       | Python 3.11                                             |
| 包管理     | uv（推荐），也支持原生 venv + pip                       |
| 浏览器自动化 | Playwright 1.45 + CDP 模式（默认连接已有 Chrome）      |
| CLI 框架   | Typer                                                   |
| Web 框架   | FastAPI + Uvicorn（WebUI / API 服务）                   |
| 数据库 ORM | SQLAlchemy 2.0 + Alembic（迁移）                        |
| 数据存储   | CSV / JSON / JSONL / Excel / SQLite / MySQL / MongoDB / PostgreSQL |
| JS 执行    | PyExecJS（抖音、知乎签名）                              |
| 类型检查   | mypy                                                    |
| 代码质量   | pre-commit（文件头检查、trailing whitespace 等）        |
| 测试       | pytest + pytest-asyncio                                 |
| 前端依赖   | Node.js >= 16（用于 JS 签名）                           |

## 项目结构

```
MediaCrawler/
├── main.py                  # 入口文件，CrawlerFactory 工厂模式
├── var.py                   # 全局 ContextVar 状态（keyword、crawler_type 等）
├── config/                  # 配置模块
│   ├── base_config.py       # 全局基础配置（平台、登录、代理、存储等）
│   └── <platform>_config.py # 各平台独立配置
├── cmd_arg/                 # CLI 参数解析（Typer）
├── base/                    # 抽象基类
│   └── base_crawler.py      # AbstractCrawler 接口定义
├── media_platform/          # 各平台爬虫实现
│   ├── xhs/                 # 小红书
│   ├── douyin/              # 抖音
│   ├── kuaishou/            # 快手
│   ├── bilibili/            # B站
│   ├── weibo/               # 微博
│   ├── tieba/               # 贴吧
│   └── zhihu/               # 知乎
├── store/                   # 各平台数据存储实现
│   ├── <platform>/          # 平台专属存储
│   └── excel_store_base.py  # Excel 存储基类
├── database/                # 数据库层（ORM 模型、连接池、MongoDB）
├── api/                     # WebUI / REST API（FastAPI）
│   ├── main.py              # API 入口
│   ├── routers/             # 路由
│   ├── schemas/             # 数据模型
│   ├── services/            # 业务逻辑
│   └── webui/               # 前端静态资源
├── libs/                    # JS 签名脚本（douyin.js, zhihu.js, stealth.min.js）
├── proxy/                   # IP 代理池实现
├── cache/                   # 登录态缓存
├── tools/                   # 工具函数
├── tests/                   # 测试用例（pytest）
└── docs/                    # 文档与静态资源
```

## 构建与运行

### 环境安装

```bash
# 安装依赖（uv 方式，推荐）
uv sync

# 或 venv 方式
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt

# 安装 pre-commit hooks
pre-commit install
```

### 运行爬虫

```bash
# 关键词搜索模式（默认小红书）
uv run main.py --platform xhs --lt qrcode --type search

# 指定帖子 ID 详情模式
uv run main.py --platform xhs --lt qrcode --type detail --specified_id "note_id_1,note_id_2"

# 创作者主页模式
uv run main.py --platform xhs --lt qrcode --type creator --creator_id "creator_id_1"

# 查看所有 CLI 选项
uv run main.py --help
```

### 支持的 `--platform` 值

| 值     | 平台   |
| ------ | ------ |
| `xhs`  | 小红书 |
| `dy`   | 抖音   |
| `ks`   | 快手   |
| `bili` | B站    |
| `wb`   | 微博   |
| `tieba`| 贴吧   |
| `zhihu`| 知乎   |

### WebUI 服务

```bash
uv run uvicorn api.main:app --port 8080 --reload
# 访问 http://localhost:8080
```

### 数据库初始化

```bash
uv run main.py --init_db sqlite   # SQLite
uv run main.py --init_db mysql    # MySQL
uv run main.py --init_db postgres # PostgreSQL
```

### 测试

```bash
# 运行全部测试
uv run pytest

# 运行特定测试文件
uv run pytest tests/test_store_factory.py
```

### 类型检查

```bash
uv run mypy .
```

## 开发约定

### 架构模式

- **工厂模式**：`CrawlerFactory`（`main.py`）根据平台名创建对应爬虫实例
- **抽象基类**：所有平台爬虫继承自 `AbstractCrawler`（`base/base_crawler.py`）
- **每平台独立模块**：`media_platform/<platform>/` 包含爬虫逻辑，`store/<platform>/` 包含存储逻辑
- **ContextVar 全局状态**：通过 `var.py` 中的 `ContextVar` 传递运行时上下文（关键词、爬虫类型等）

### 配置管理

- 全局配置集中在 `config/base_config.py`，含中文注释
- 各平台有独立配置文件 `config/<platform>_config.py`
- 环境变量通过 `.env` 文件加载（参考 `.env.example`）
- CLI 参数可覆盖配置文件中的值

### 浏览器模式

- **CDP 模式（默认）**：连接用户已有的 Chrome/Edge 浏览器（`ENABLE_CDP_MODE = True`），复用真实浏览器环境
- **Playwright 模式**：标准自动化模式（`ENABLE_CDP_MODE = False`），需 `playwright install`

### 代码风格

- 所有 Python 文件必须包含版权头（pre-commit hook 自动检查/添加）
- 使用 mypy 进行类型检查，`warn_return_any = True`
- pre-commit 配置了 trailing-whitespace、end-of-file-fixer、check-yaml 等标准 hooks
- 代码注释以中文为主

### 添加新平台

1. 在 `media_platform/` 下创建新目录，实现 `AbstractCrawler` 接口
2. 在 `store/` 下创建对应存储目录
3. 在 `config/` 下添加平台配置文件
4. 在 `CrawlerFactory.CRAWLERS` 字典中注册新平台
5. 在 `PlatformEnum` 中添加新枚举值

## 环境变量

复制 `.env.example` 为 `.env` 后配置，主要包括：
- MySQL / PostgreSQL / MongoDB / Redis 连接信息
- 代理服务商（快代理、豌豆 HTTP、极速 HTTP）的 API 密钥
- 敏感配置不应硬编码到代码中

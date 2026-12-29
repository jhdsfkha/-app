# Campus Message Wall / 校园留言墙

一个面向 macOS、Windows、Android 的开源校园留言墙应用骨架。前端使用 Flutter，后端使用 NestJS，支持微信/QQ OAuth 适配、帖子审核、好友同意后私聊、违规处罚通知、隐私最小化设计，以及“公会”占位页。

> 当前版本是**可运行的前后端工程骨架**，不是已经完成合规、上架、密钥配置和压测的生产系统。微信/QQ 登录、内容审核、推送、对象存储、数据库持久化等需要使用方补齐资质、密钥、备案和法律评估。

## 功能范围

- 跨端响应式 UI：Flutter 一套代码适配 macOS、Windows、Android，并适配窗口缩放、手机屏幕、安全区和输入法。
- 液态玻璃视觉：半透明层、背景模糊、高光描边、渐变背景和页面/按钮/打字动效。
- 留言墙：发帖、列表、删除自己的帖子；发帖前进行服务端内容审核。
- 登录体系：开发环境登录、微信/QQ OAuth 适配器、JWT 会话、第三方身份标识哈希存储。
- 私聊与好友同意：默认不能直接发起私聊，必须发送好友/会话请求并经对方同意。
- 内容安全：涉黄、赌博、暴力、斗殴等类别通过审核接口统一拦截；支持本地规则和外部审核服务适配。
- 处罚中心：警告、禁言、禁止发帖、封禁等状态；处罚结果通过通知中心下发。
- 公会页面：功能开关默认关闭，展示“待开发”和 Emoji 动效。
- 隐私保护：最小化采集、敏感内容不落明文审计、身份标识哈希、CORS/Helmet/校验管道、账号导出与注销入口。

## 目录结构

```text
campus-message-wall/
├── app/                 # Flutter 客户端
├── server/              # NestJS API 服务
├── docs/                # 架构、隐私、审核和 OAuth 文档
├── docker-compose.yml   # 可选的 PostgreSQL/Redis 本地依赖
└── .env.example
```

## 快速开始

### 1. 启动后端

```bash
cd server
npm install
cp .env.example .env
npm run start:dev
```

默认地址：`http://localhost:3000/api/v1`

开发环境可使用：

```bash
curl -X POST http://localhost:3000/api/v1/auth/dev/login \
  -H 'Content-Type: application/json' \
  -d '{"handle":"demo-user"}'
```

### 2. 启动 Flutter 客户端

```bash
cd app
flutter pub get
flutter run
```

未配置 `API_BASE_URL` 时，客户端使用内置 Mock 数据，可直接体验页面和交互。连接真实后端：

```bash
flutter run --dart-define=API_BASE_URL=http://localhost:3000/api/v1
```

首次拉取代码后，如果当前 Flutter 版本没有对应平台目录，可在 `app/` 下补齐：

```bash
flutter create . --platforms=android,windows,macos --project-name campus_wall
```

### 3. 可选数据库与缓存

```bash
docker compose up -d postgres redis
```

当前骨架默认使用进程内存储，便于零外部依赖启动。生产环境应替换为 PostgreSQL + Redis，并完成迁移、备份、限流和密钥管理。

## 重要合规说明

- 微信/QQ 登录需要在对应开放平台注册应用、配置回调地址并取得 AppID/AppSecret；本仓库不提供任何真实密钥。
- 涉黄、赌博、暴力等审核规则需要由运营方结合法律法规和平台规则维护。本地关键词只能作为兜底，不能替代专业内容安全服务和人工复核。
- “服务端审核私信”和“服务器完全无法读取私信的端到端加密”不能同时无条件成立。详见 [隐私设计](docs/PRIVACY.md)。
- 面向校园场景时，应补充用户协议、隐私政策、未成年人保护、举报入口、投诉处理和日志留存策略。

## 开源协议

[MIT License](LICENSE)

> （注：部分内容由豆包 AI 生成）

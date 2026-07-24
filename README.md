# HAI AI Code

> 一个我用来探索 AI 应用生成、流式交互与全栈工程化的个人项目。

HAI AI Code 是一个面向 Web 小应用的 AI 编程实验平台：输入自然语言需求，系统会判断更适合的生成方式，调用大模型产出代码，并把生成过程、预览、二次修改、下载和部署串成一个可用闭环。

我做这个项目的重点不只是“让 AI 写出一段页面代码”，而是把一次生成后的体验也补齐：可以在浏览器里即时预览，选中页面元素后带着上下文继续对话修改，也可以把结果打包下载或部署成独立链接。

## 我实现了什么

- **自然语言生成应用**：创建应用时由路由模型选择生成策略，当前支持单文件 HTML、HTML + CSS + JavaScript 多文件网页，以及 Vue 工程。
- **流式生成反馈**：后端通过 SSE 推送模型文本与工具调用状态，前端边接收边展示，让生成过程可见。
- **对话式迭代**：每个应用保存独立的对话记录；用户可以继续描述修改需求，而不是每次从零开始。
- **实时预览与可视化编辑辅助**：生成结果在 iframe 中预览；编辑模式可选择页面元素，将元素信息带入下一轮对话。
- **交付能力**：支持下载生成项目；Vue 工程会先构建，再复制到部署目录并返回可访问地址。部署后会异步截取页面封面。
- **基础平台能力**：包含注册登录、用户作品列表、精选作品、应用与对话记录管理，以及管理员后台。
- **可观测性与保护**：接入 Actuator / Prometheus 指标，使用 Redis Session、Caffeine 缓存和基于用户维度的 AI 请求限流。

## 运行流程

```text
输入需求
  → 创建应用并选择代码生成类型
  → SSE 流式调用大模型 / 工具
  → 解析并写入本地项目目录
  → 浏览器预览与继续对话修改
  → 下载源码或构建后部署
```

代码生成类型由 `CodeGenTypeEnum` 管理：

| 类型 | 适用场景 | 产物 |
| --- | --- | --- |
| `html` | 简单落地页、静态页面 | 单个 HTML 文件 |
| `multi_file` | 有样式和交互的网页 | HTML / CSS / JavaScript |
| `vue_project` | 需要工程化组织的页面 | 可构建的 Vue 项目 |

## 技术选型

| 层级 | 主要技术 |
| --- | --- |
| 前端 | Vue 3、TypeScript、Vite、Ant Design Vue、Pinia、Vue Router |
| 单体后端 | Java 21、Spring Boot 3.5、WebFlux / Reactor、MyBatis-Flex |
| AI 能力 | LangChain4j、OpenAI 兼容接口、DeepSeek、通义千问路由模型、DashScope 图像模型 |
| 数据与缓存 | MySQL、Redis、Spring Session、Caffeine、Redisson |
| 文件与交付 | 本地文件系统、Selenium 截图、腾讯云 COS（可选）、项目 ZIP 下载 |
| 监控 | Spring Boot Actuator、Micrometer、Prometheus、Grafana |

仓库同时保留了两种后端组织方式：

- `src/`：当前可直接启动的单体实现，也是本地开发的默认入口。
- `hai-ai-code-microservice/`：按 `app`、`user`、`ai`、`screenshot` 等模块拆分的微服务实验实现，依赖 Dubbo / Nacos，适合继续研究服务拆分，不建议作为第一次运行的起点。

## 目录说明

```text
hai-ai-code/
├── src/                         # 单体后端：接口、AI 编排、代码保存、部署与监控
├── hai-ai-code-frontend/        # Vue 3 前端：创建、对话、预览、编辑和后台页面
├── hai-ai-code-microservice/    # 微服务拆分实验
├── sql/create_table.sql         # MySQL 表结构
├── prometheus.yml               # Prometheus 抓取配置
└── grafana/                     # Grafana 仪表盘配置
```

## 本地启动

### 1. 准备环境

- JDK 21
- Node.js 22 或更新的 LTS 版本
- MySQL 8+
- Redis
- Chrome / Chromium（仅部署后自动截图时需要）

### 2. 初始化数据库

创建名为 `yu_ai_code_mother` 的数据库，并执行 [`sql/create_table.sql`](sql/create_table.sql)。

```sql
CREATE DATABASE yu_ai_code_mother
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 3. 配置后端

编辑 [`src/main/resources/application.yml`](src/main/resources/application.yml)，至少替换以下内容：

- MySQL 与 Redis 的连接信息；
- `langchain4j.open-ai` 下各模型的 API Key；
- 如需图片搜索、文生图与封面上传，再配置 Pexels、DashScope 与 COS。

当前示例默认使用 DeepSeek 的 OpenAI 兼容接口生成代码，使用通义千问进行类型路由；两者都可以替换成兼容接口的其他模型。生产环境可参考 [`src/main/resources/application-prod-sample.yml`](src/main/resources/application-prod-sample.yml)。

> 请不要把真实 API Key、数据库密码或 COS 密钥提交到仓库。

### 4. 启动后端

在项目根目录执行：

```powershell
.\mvnw.cmd spring-boot:run
```

默认地址为 `http://localhost:8123/api`，接口文档由 Knife4j / OpenAPI 提供。Prometheus 指标可通过 `/actuator/prometheus` 获取。

### 5. 启动前端

```powershell
cd hai-ai-code-frontend
npm install
npm run dev
```

前端默认请求 `http://localhost:8123/api`。需要修改地址时，在 `hai-ai-code-frontend` 下创建 `.env.local`：

```dotenv
VITE_API_BASE_URL=http://localhost:8123/api
VITE_DEPLOY_DOMAIN=http://localhost
```

完整字段说明见 [`hai-ai-code-frontend/src/config/env.example.ts`](hai-ai-code-frontend/src/config/env.example.ts)。

## 开发检查

```powershell
# 后端
.\mvnw.cmd test

# 前端
cd hai-ai-code-frontend
npm run type-check
npm run build
```

## 已知边界

- 生成代码的质量、构建是否成功以及运行成本都受所选模型和提示词影响；这是一个实验与学习项目，不承诺生产级代码生成结果。
- “一键部署”实际会把构建产物复制到后端运行目录下的 `tmp/code_deploy`，因此还需要由 Nginx 或其他静态文件服务将该目录暴露到 `code.deploy-host` 对应的地址。
- 微服务目录需要额外准备 Nacos、Dubbo 等依赖，配置与单体版本并不共用。
- Selenium 截图在无图形界面服务器上通常需要额外配置浏览器驱动与 headless 运行环境。

## 后续想继续完善的方向

- 将模型、提示词和生成任务做成可观测、可重试的异步任务；
- 为生成项目增加更稳定的沙箱预览和构建隔离；
- 补充自动化测试、部署容器化与更完善的错误恢复；
- 完善微服务版本与单体版本的配置、部署文档。

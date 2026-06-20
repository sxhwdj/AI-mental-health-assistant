# 心理健康 AI 助手前端

基于 Vue 3 + Vite 开发的心理健康 AI 助手前端项目，包含用户端和后台管理端两部分。用户端提供 AI 心理咨询、情绪日记、心理健康知识库等功能；后台管理端提供数据分析、知识文章管理、咨询记录查看和情绪日记管理能力。

> 本项目中的心理健康内容和 AI 建议仅用于辅助记录、科普和自我觉察，不能替代专业医疗诊断、心理治疗或危机干预。
> 管理员账号：admin
> 管理员密码：123456

## 技术栈

- 核心框架：Vue 3、Vite
- 路由管理：Vue Router
- 状态管理：Pinia
- UI 组件库：Element Plus、Element Plus Icons
- 网络请求：Axios
- AI 流式响应：@microsoft/fetch-event-source
- 富文本编辑：wangEditor
- 图表可视化：ECharts
- 样式预处理：Sass

## 功能特性

### 用户端

- 用户注册、登录和退出登录
- 首页产品介绍和功能入口
- AI 心理咨询对话
  - 新建咨询会话
  - 查看历史会话
  - 删除咨询会话
  - SSE 流式接收 AI 回复
  - 查看会话情绪分析结果
- 情绪日记
  - 记录情绪评分、主要情绪、触发因素、睡眠质量、压力水平和今日感想
  - 提交后由系统进行情绪分析
- 心理健康知识库
  - 查看知识文章列表
  - 查看推荐阅读
  - 分页浏览文章
  - 阅读文章详情

### 后台管理端

- 数据分析仪表盘
  - 用户数据统计
  - 情绪日记统计
  - 咨询会话统计
  - 情绪趋势、咨询趋势和用户活跃度图表
- 知识文章管理
  - 查询文章
  - 新增文章
  - 编辑文章
  - 发布 / 下线文章
  - 删除文章
  - 上传文章封面
  - 富文本编辑文章内容
- 咨询记录管理
  - 查看咨询会话列表
  - 查看用户与 AI 的对话详情
- 情绪日记管理
  - 查看用户情绪日记列表
  - 查看情绪分析详情
  - 删除情绪日记

## 项目结构

```text
ai-vue
├─ public/                 # 公共静态资源
│  ├─ favicon.svg
│  └─ icons.svg
├─ src/
│  ├─ api/                 # API 请求封装
│  │  ├─ admin.js          # 后台管理相关接口
│  │  └─ frontend.js       # 用户端相关接口
│  ├─ assets/              # 项目静态资源
│  │  └─ images/           # 图片资源
│  ├─ components/          # 通用组件和布局组件
│  │  ├─ AuthLayout.vue
│  │  ├─ BackendLayout.vue
│  │  ├─ FrontendLayout.vue
│  │  ├─ Navbar.vue
│  │  ├─ Sidebar.vue
│  │  ├─ ArticleDialog.vue
│  │  ├─ RichTextEditor.vue
│  │  ├─ MarkdownRenderer.vue
│  │  ├─ PageHead.vue
│  │  └─ TableSearch.vue
│  ├─ config/              # 项目配置
│  │  └─ index.js
│  ├─ router/              # 路由配置
│  │  └─ index.js
│  ├─ stores/              # Pinia 状态管理
│  │  └─ admin.js
│  ├─ utils/               # 工具方法
│  │  └─ request.js        # Axios 实例和拦截器
│  ├─ views/               # 页面组件
│  │  ├─ home.vue
│  │  ├─ consultation.vue
│  │  ├─ emotionalDiary.vue
│  │  ├─ frontendKnowledge.vue
│  │  ├─ articleDetail.vue
│  │  ├─ login.vue
│  │  ├─ register.vue
│  │  ├─ dashboard.vue
│  │  ├─ knowledge.vue
│  │  ├─ consultations.vue
│  │  └─ emotional.vue
│  ├─ App.vue
│  ├─ main.js
│  └─ style.css
├─ index.html
├─ package.json
├─ package-lock.json
├─ vite.config.js
└─ README.md
```

## 快速开始

### 环境要求

建议使用 Node.js 20+ 和 npm。

### 安装依赖

```bash
npm install
```

### 本地开发

```bash
npm run dev
```

启动后根据终端输出访问本地开发地址，通常为：

```text
http://localhost:5173
```

### 生产构建

```bash
npm run build
```

构建产物默认输出到 `dist/` 目录。

### 本地预览构建产物

```bash
npm run preview
```

## NPM 脚本

| 命令              | 说明                   |
| ----------------- | ---------------------- |
| `npm run dev`     | 启动 Vite 本地开发服务 |
| `npm run build`   | 构建生产环境静态资源   |
| `npm run preview` | 本地预览生产构建产物   |

当前项目未配置 `test`、`lint` 或 `typecheck` 脚本。

## 路由说明

### 用户端路由

| 路径                     | 页面                              | 说明           |
| ------------------------ | --------------------------------- | -------------- |
| `/`                      | `src/views/home.vue`              | 首页           |
| `/consultation`          | `src/views/consultation.vue`      | AI 心理咨询    |
| `/emotion-diary`         | `src/views/emotionalDiary.vue`    | 情绪日记       |
| `/knowledge`             | `src/views/frontendKnowledge.vue` | 心理健康知识库 |
| `/knowledge/article/:id` | `src/views/articleDetail.vue`     | 文章详情       |

用户端页面使用 `src/components/FrontendLayout.vue` 作为布局组件。

### 认证路由

| 路径             | 页面                     | 说明 |
| ---------------- | ------------------------ | ---- |
| `/auth/login`    | `src/views/login.vue`    | 登录 |
| `/auth/register` | `src/views/register.vue` | 注册 |

认证页面使用 `src/components/AuthLayout.vue` 作为布局组件。

### 后台管理路由

| 路径                  | 页面                          | 说明                       |
| --------------------- | ----------------------------- | -------------------------- |
| `/back`               | -                             | 重定向到 `/back/dashboard` |
| `/back/dashboard`     | `src/views/dashboard.vue`     | 数据分析                   |
| `/back/knowledge`     | `src/views/knowledge.vue`     | 知识文章管理               |
| `/back/consultations` | `src/views/consultations.vue` | 咨询记录管理               |
| `/back/emotional`     | `src/views/emotional.vue`     | 情绪日记管理               |

后台页面使用 `src/components/BackendLayout.vue` 作为布局组件。

## 鉴权说明

项目通过 `localStorage` 保存登录状态：

- `token`：登录令牌
- `userInfo`：用户信息

用户类型通过 `userInfo.userType` 判断：

- `1`：普通用户
- `2`：管理员

路由守卫位于 `src/router/index.js`：

- 管理员登录后只能访问后台管理路由，访问其他页面会跳转到 `/back/dashboard`
- 普通用户登录后不能访问后台和登录注册页，访问这些页面会跳转到 `/`
- 未登录用户访问 `/back` 开头的后台路由时会跳转到 `/auth/login`

请求拦截器位于 `src/utils/request.js`，会自动从 `localStorage` 读取 `token` 并放入请求头。后端返回登录过期状态时，会清除本地登录信息并跳转到登录页。

## 后端接口与代理配置

项目中的普通接口请求统一以 `/api` 为前缀，Axios 实例配置位于 `src/utils/request.js`：

```js
const service = axios.create({
  baseURL: "/api",
  timeout: 5000,
});
```

本地开发时，Vite 会将 `/api` 代理到后端服务，配置位于 `vite.config.js`：

```js
server: {
  proxy: {
    '/api': {
      target: 'http://159.75.169.224:1235',
      changeOrigin: true,
    },
  },
}
```

文件资源基础地址配置位于 `src/config/index.js`：

```js
export const fileBaseUrl = "http://159.75.169.224:1235";
```

如需更换后端服务地址，需要同时检查：

- `vite.config.js` 中的代理目标地址
- `src/config/index.js` 中的文件资源基础地址
- 页面中可能存在的图片或资源地址拼接逻辑

## 主要接口模块

### 用户相关

| 方法 | 路径           | 说明     |
| ---- | -------------- | -------- |
| POST | `/user/login`  | 用户登录 |
| POST | `/user/add`    | 用户注册 |
| POST | `/user/logout` | 退出登录 |

### AI 咨询相关

| 方法   | 路径                                                | 说明             |
| ------ | --------------------------------------------------- | ---------------- |
| POST   | `/psychological-chat/session/start`                 | 创建咨询会话     |
| GET    | `/psychological-chat/sessions`                      | 获取咨询会话列表 |
| DELETE | `/psychological-chat/sessions/{sessionId}`          | 删除咨询会话     |
| GET    | `/psychological-chat/sessions/{sessionId}/messages` | 获取会话消息     |
| GET    | `/psychological-chat/session/{sessionId}/emotion`   | 获取会话情绪分析 |
| POST   | `/psychological-chat/stream`                        | AI 流式对话接口  |

AI 流式对话使用 `@microsoft/fetch-event-source` 调用 SSE 接口，核心逻辑位于 `src/views/consultation.vue`。

### 情绪日记相关

| 方法   | 路径                        | 说明                 |
| ------ | --------------------------- | -------------------- |
| POST   | `/emotion-diary`            | 新增情绪日记         |
| GET    | `/emotion-diary/admin/page` | 后台分页查询情绪日记 |
| DELETE | `/emotion-diary/admin/{id}` | 后台删除情绪日记     |

### 知识文章相关

| 方法   | 路径                             | 说明             |
| ------ | -------------------------------- | ---------------- |
| GET    | `/knowledge/category/tree`       | 获取文章分类树   |
| GET    | `/knowledge/article/page`        | 获取文章分页列表 |
| POST   | `/knowledge/article`             | 新增文章         |
| GET    | `/knowledge/article/{id}`        | 获取文章详情     |
| PUT    | `/knowledge/article/{id}`        | 更新文章         |
| PUT    | `/knowledge/article/{id}/status` | 修改文章状态     |
| DELETE | `/knowledge/article/{id}`        | 删除文章         |
| POST   | `/file/upload`                   | 上传文章封面     |

### 数据分析相关

| 方法 | 路径                       | 说明                 |
| ---- | -------------------------- | -------------------- |
| GET  | `/data-analytics/overview` | 获取后台数据分析总览 |

## 开发说明

- 项目入口文件为 `src/main.js`
- 路由配置集中在 `src/router/index.js`
- 请求封装集中在 `src/utils/request.js`
- 后台侧边栏折叠状态由 `src/stores/admin.js` 管理
- 项目当前未使用 `.env` 环境变量文件，后端地址以配置文件或代码常量形式存在
- VS Code 推荐安装 Volar 扩展以获得更好的 Vue 开发体验

## 注意事项

- 当前项目依赖后端接口服务，若接口不可用，登录、AI 咨询、知识库、情绪日记和后台数据等功能会受到影响
- 本地开发时需要确保 Vite 代理目标地址可访问
- 生产部署时需要根据实际部署环境处理 `/api` 反向代理和静态资源访问地址

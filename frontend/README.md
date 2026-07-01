# TaskFlow Frontend

TaskFlow 前端应用，基于 Vue 3 + TypeScript 构建，提供任务管理、团队协作、依赖关系可视化和操作日志展示。

## 🛠 技术栈

- **Vue 3.5+** + **TypeScript** — 渐进式框架与类型安全
- **Vite 8.x** — 构建工具与开发服务器
- **Element Plus 2.14+** — UI 组件库
- **Pinia 3.x** — 状态管理
- **Vue Router 4.x** — 路由与导航守卫
- **Axios** — HTTP 请求封装
- **AntV G6 5.x** — 任务依赖关系图可视化

## 📁 项目结构

```
frontend/
├── index.html                         # 入口 HTML
├── package.json                       # 依赖与脚本
├── vite.config.ts                     # Vite 配置
├── tsconfig.json                      # TypeScript 配置
├── public/                            # 静态资源
└── src/
    ├── main.ts                        # 应用入口
    ├── App.vue                        # 根组件
    ├── style.css                      # 全局样式
    ├── api/                           # API 请求封装
    │   ├── http.ts                    # Axios 实例与拦截器
    │   ├── auth.ts                    # 认证接口
    │   ├── task.ts                    # 任务接口
    │   ├── team.ts                    # 团队接口
    │   ├── taskLog.ts                 # 操作日志接口
    │   └── user.ts                    # 用户接口
    ├── assets/                        # 图片等静态资源
    ├── components/                    # 组件
    │   ├── common/                    # 通用组件（对话框、页头、导航、分页等）
    │   ├── task/                      # 任务组件（表单、列表、详情、操作日志面板）
    │   └── team/                      # 团队组件（团队卡片、创建/加入对话框、成员管理等）
    ├── composables/                   # 组合式函数（useTaskForm、useTaskList 等）
    ├── constants/                     # 常量定义
    ├── router/                        # 路由配置与导航守卫
    ├── stores/                        # Pinia 状态（认证、通知）
    ├── types/                         # TypeScript 类型定义
    ├── utils/                         # 工具函数
    └── views/                         # 页面视图
        ├── LoginView.vue              # 登录页
        ├── RegisterView.vue           # 注册页
        ├── TasksView.vue              # 个人任务中心
        ├── TaskDetailView.vue         # 任务详情页
        ├── TeamsView.vue              # 团队空间
        └── TeamDetailView.vue         # 团队详情页
```

## 🚀 快速开始

### 环境要求

- Node.js 20 LTS
- npm 10+

### 启动开发服务器

```bash
cd frontend
npm install
npm run dev
```

开发服务器默认运行在 `http://localhost:5173`，API 请求会自动代理到 `http://localhost:8080`。

### 生产构建

```bash
npm run build
```

该命令会先执行 `vue-tsc -b` 进行 TypeScript 类型检查，再通过 Vite 打包。产物输出到 `dist/` 目录。

## 🔐 路由守卫

前端通过 Vue Router 导航守卫控制页面访问：

- 未登录用户访问需要认证的页面 → 重定向到登录页
- 已登录用户访问登录/注册页 → 重定向到任务中心
- Token 过期或无效 → 清除登录状态并跳转登录页

## 🎨 主要页面

| 页面 | 路由 | 说明 |
|------|------|------|
| 登录 | `/login` | 用户登录 |
| 注册 | `/register` | 用户注册 |
| 任务中心 | `/tasks` | 个人任务列表，支持搜索、筛选、分页 |
| 任务详情 | `/tasks/:id` | 任务详情、编辑、依赖图、操作日志 |
| 团队空间 | `/teams` | 团队列表，创建/加入团队 |
| 团队详情 | `/teams/:id` | 团队任务看板、统计面板、成员管理、全量日志 |

## 📊 状态管理

使用 Pinia 管理全局状态：

- **authStore**：登录态、Token、当前用户信息，持久化到 localStorage
- **noticeStore**：全局通知消息

页面级状态（任务列表、筛选条件等）由各页面的 composable 自行管理，不放入全局 store。

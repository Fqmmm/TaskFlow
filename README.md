# TaskFlow - 团队协作任务管理系统

该仓库为复旦大学25-26春软件工程课程的项目。TaskFlow 是一个轻量级的团队协作任务管理平台，支持个人任务管理、团队协作、任务依赖关系可视化和操作留痕审计。

## ✨ 功能特性

- **用户认证** — 基于 JWT 的注册与登录，支持角色权限控制
- **个人任务管理** — 创建、编辑、删除个人任务，支持优先级、截止时间和状态流转
- **团队协作** — 创建团队、邀请成员、角色管理（OWNER / ADMIN / MEMBER）、成员退出与移除
- **团队任务** — 团队内任务分配、状态跟踪、任务统计面板
- **任务依赖图** — 支持任务间依赖关系，基于 AntV G6 可视化展示 DAG 依赖图，自动检测循环依赖
- **操作日志** — 全量记录任务相关操作（创建、修改、删除、分配、依赖变更），支持审计追溯
- **搜索与筛选** — 按标题和描述关键词搜索，结合状态、优先级筛选和分页
- **截止时间提醒** — 任务逾期、即将到期等截止状态实时展示

## 🛠 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| **前端框架** | Vue 3 + TypeScript | 3.5+ |
| **构建工具** | Vite | 8.x |
| **UI 组件库** | Element Plus | 2.14+ |
| **状态管理** | Pinia | 3.x |
| **路由** | Vue Router | 4.x |
| **图可视化** | AntV G6 | 5.x |
| **后端框架** | Spring Boot 3 | 3.3+ |
| **语言** | Java | 17 |
| **构建工具** | Maven | 3.9+ |
| **安全框架** | Spring Security + JWT | — |
| **ORM** | Spring Data JPA / Hibernate | — |
| **数据库迁移** | Flyway | — |
| **数据库** | MySQL | 8.0 |

## 🚀 快速开始

### 环境要求

- JDK 17+
- Maven 3.9+
- Node.js 20 LTS
- npm 10+
- MySQL 8.0

### 1. 准备数据库

创建 MySQL 数据库：

```sql
CREATE DATABASE IF NOT EXISTS group6_task
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 2. 启动后端

编辑 `application-dev.yml`，填入你的数据库连接信息：

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3306/group6_task?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Shanghai&characterEncoding=utf8}
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:root}
```

启动后端服务：

```bash
mvn spring-boot:run
```

后端默认运行在 `http://localhost:8080`。

### 3. 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端默认运行在 `http://localhost:5173`。

### 运行测试

```bash
cd backend
mvn test
```

## 📊 数据库设计

系统使用 Flyway 管理数据库版本，首次启动时自动执行迁移脚本。核心表结构如下：

### 用户表 `users`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| username | VARCHAR(20) | 用户名，唯一 |
| password_hash | VARCHAR(255) | 密码哈希 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

### 任务表 `tasks`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| creator_user_id | BIGINT | 创建者，外键关联 users |
| team_id | BIGINT | 所属团队，可为空（个人任务） |
| title | VARCHAR(100) | 任务标题 |
| description | TEXT | 任务描述 |
| status | VARCHAR(20) | 状态：TODO / IN_PROGRESS / DONE |
| priority | VARCHAR(20) | 优先级：LOW / MEDIUM / HIGH / URGENT |
| due_at | DATETIME | 截止时间 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

### 团队表 `teams`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| name | VARCHAR(100) | 团队名称 |
| created_by | BIGINT | 创建者，外键关联 users |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

### 团队成员表 `team_members`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| team_id | BIGINT | 团队 ID |
| user_id | BIGINT | 用户 ID |
| role | VARCHAR(20) | 角色：OWNER / ADMIN / MEMBER |
| joined_at | DATETIME | 加入时间 |

### 任务分配表 `task_assignees`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| task_id | BIGINT | 任务 ID |
| user_id | BIGINT | 被分配用户 ID |
| assigned_at | DATETIME | 分配时间 |

### 任务依赖表 `task_dependencies`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| task_id | BIGINT | 当前任务 ID |
| depends_on_task_id | BIGINT | 前置任务 ID |
| created_at | DATETIME | 创建时间 |

`(task_id, depends_on_task_id)` 为唯一约束，表示 task_id 依赖于 depends_on_task_id，即 depends_on_task_id 是 task_id 的前置任务。系统通过后端校验防止循环依赖。

### 操作日志表 `task_operation_logs`

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| operator_id | BIGINT | 操作人 ID |
| operator_username | VARCHAR(50) | 操作人用户名（快照） |
| operation_type | VARCHAR(20) | 操作类型：CREATE / UPDATE / DELETE |
| object_type | VARCHAR(30) | 操作对象：TASK_INFO / TASK_DEPENDENCY / TASK_ASSIGNEE |
| scope_type | VARCHAR(20) | 作用域：PERSONAL / TEAM |
| task_id | BIGINT | 关联任务 ID |
| task_title | VARCHAR(100) | 任务标题（快照） |
| team_id | BIGINT | 关联团队 ID |
| team_name | VARCHAR(100) | 团队名称（快照） |
| summary | VARCHAR(500) | 变更摘要 |
| operation_time | DATETIME | 操作时间 |

## 🧠 核心设计

### 分层架构

系统采用经典的三层架构：Controller（接口层）→ Service（业务层）→ Repository（数据访问层）。前后端完全分离，通过 RESTful API 通信，所有响应统一封装为 `{ code, message, data }` 格式。前端通过 Axios 拦截器统一注入 JWT Token，后端通过 Spring Security Filter 校验身份。

### JWT 无状态认证

用户登录后获得 JWT Token，后续请求在 Header 中携带 `Authorization: Bearer <token>`。Token 包含用户 ID 和用户名，服务端不存储会话状态。密码使用 BCrypt 哈希存储，原始密码绝不出现在日志或响应中。

### 任务依赖图与循环检测

任务之间可建立前置依赖关系，形成有向无环图（DAG）。系统在添加依赖时使用深度优先搜索（DFS）检测循环依赖，拒绝形成环路。将任务标记为 DONE 时，会递归检查其所有祖先任务是否均已完成，防止依赖链上游未完成就关闭下游任务。删除任务时仅移除相关依赖边，后继任务保留，避免级联删除。

### 操作日志与快照模式

`task_operation_logs` 表采用快照设计——记录操作时的 `operator_username`、`task_title`、`team_name` 等冗余字段，而非仅存外键。这样即使任务被删除或团队解散，历史日志仍可独立还原操作上下文。日志由后端在业务操作成功后自动写入，前端不可伪造操作人、内容或时间。

### 团队生命周期管理

- **Owner 转让机制**：Owner 离开团队前必须将所有权转让给其他成员，确保团队始终有负责人。仅剩 Owner 一人时允许直接离开并自动解散团队。
- **成员离开清理**：成员离开或被移除时，自动取消其在团队任务中的分配；若某任务因此无负责人，则置为未分配状态供团队重新认领。
- **团队解散级联**：解散团队时级联删除所有团队任务、依赖关系和成员记录，避免产生孤儿数据。

## 📁 项目结构

```
TaskFlow/
├── backend/                    # Spring Boot 后端
│   ├── src/main/java/com/taskmanagement/
│   │   ├── controller/         # REST API 控制器
│   │   ├── dto/                # 数据传输对象
│   │   ├── entity/             # JPA 实体与枚举
│   │   ├── repository/         # 数据访问层
│   │   ├── security/           # Spring Security + JWT 配置
│   │   └── service/            # 业务逻辑层
│   ├── src/main/resources/
│   │   ├── db/migration/       # Flyway 迁移脚本
│   │   └── application*.yml   # 配置文件
│   └── src/test/               # 单元测试与集成测试
├── frontend/                   # Vue 3 前端
│   ├── src/
│   │   ├── api/                # API 请求封装
│   │   ├── components/         # 公共组件与业务组件
│   │   ├── composables/        # 组合式函数
│   │   ├── router/             # 路由配置
│   │   ├── stores/             # Pinia 状态管理
│   │   ├── types/              # TypeScript 类型定义
│   │   ├── utils/              # 工具函数
│   │   └── views/              # 页面视图
│   └── public/                 # 静态资源
└── docs/                       # 项目文档
```

## 🙏 鸣谢

感谢小组全体成员在本项目开发过程中的共同努力与付出：
- **fqm**
- **lqy**
- **syy**
- **sjk**
- **wqz**

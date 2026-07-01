# TaskFlow Backend

TaskFlow 后端服务，基于 Spring Boot 3 构建，提供 RESTful API，支持 JWT 认证、团队协作、任务管理和操作日志审计。

## 🛠 技术栈

- **Java 17** + **Spring Boot 3.3.3**
- **Spring Security** + **JWT**（jjwt 0.12.6）— 无状态认证与鉴权
- **Spring Data JPA / Hibernate** — ORM 与数据访问
- **Flyway** — 数据库版本迁移
- **MySQL 8.0** — 关系型数据库
- **Maven 3.9+** — 构建与依赖管理
- **JUnit 5** + **Spring Boot Test** — 单元测试与集成测试

## 📁 项目结构

```
backend/
├── src/main/java/com/taskmanagement/
│   ├── TaskManagementApplication.java   # 启动入口
│   ├── common/                          # 公共模块
│   │   ├── dto/                         # 统一响应 ApiResponse、分页 PageResult
│   │   ├── exception/                   # 业务异常与全局异常处理
│   │   └── utils/                       # 工具类
│   ├── config/                          # Spring 配置（CORS、Jackson 等）
│   ├── controller/                      # REST API 控制器
│   ├── dto/                             # 请求/响应 DTO
│   │   ├── request/                     # 入参对象
│   │   └── response/                    # 出参对象
│   ├── entity/                          # JPA 实体与枚举
│   │   └── enums/                       # TaskStatus、TaskPriority、TeamRole 等
│   ├── repository/                      # Spring Data JPA Repository
│   ├── security/                        # Spring Security 配置、JWT 工具、鉴权过滤器
│   └── service/                         # 业务接口
│       └── impl/                        # 业务实现
├── src/main/resources/
│   ├── application.yml                  # 主配置（环境、JPA、Flyway、JWT、CORS）
│   ├── application-dev.yml.example      # 开发环境配置模板
│   ├── application-prod.yml             # 生产环境配置
│   └── db/migration/                    # Flyway 迁移脚本（V1 ~ V6）
├── src/test/java/com/taskmanagement/    # 测试代码
└── pom.xml                              # Maven 配置
```

## 🚀 快速开始

### 环境要求

- JDK 17+
- Maven 3.9+
- MySQL 8.0

### 1. 准备数据库

```sql
CREATE DATABASE IF NOT EXISTS group6_task
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 2. 配置并启动

```bash
cd backend

# 创建开发环境配置
cp src/main/resources/application-dev.yml.example src/main/resources/application-dev.yml
```

编辑 `application-dev.yml`，填入数据库连接信息：

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3306/group6_task?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Shanghai&characterEncoding=utf8}
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:root}
```

启动服务：

```bash
mvn spring-boot:run
```

服务默认运行在 `http://localhost:8080`。首次启动时 Flyway 会自动执行数据库迁移。

### 3. 运行测试

```bash
mvn test
```

## 📊 数据库迁移

项目使用 Flyway 管理数据库版本，迁移脚本位于 `src/main/resources/db/migration/`：

| 脚本 | 说明 |
|------|------|
| `V1__init_schema.sql` | 用户表、个人任务表 |
| `V2__add_team_tables.sql` | 团队、成员、任务分配表 |
| `V3__add_task_assignee_indexes.sql` | 任务分配索引优化 |
| `V4__align_schema_with_lab2_doc.sql` | 团队字段对齐（created_by、joined_at 等） |
| `V5__add_task_dependencies.sql` | 任务依赖关系表 |
| `V6__add_task_operation_logs.sql` | 任务操作日志表 |

配置 `spring.jpa.hibernate.ddl-auto=validate`，表结构完全由 Flyway 管理，应用不会自动建表。

## 🔐 安全设计

- **认证**：JWT 无状态认证，登录后获取 Token，每次请求通过 `Authorization: Bearer <token>` 携带
- **密码**：BCrypt 哈希存储，原始密码不出现在日志或任何响应中
- **鉴权**：Spring Security Filter 链校验 Token，个人任务隔离（用户只能操作自己的任务），团队操作校验成员身份与角色
- **配置**：生产环境敏感信息（数据库密码、JWT 密钥）必须通过环境变量注入

## 📡 API 概览

| 模块 | 路径前缀 | 说明 |
|------|---------|------|
| 认证 | `/api/v1/auth` | 注册、登录 |
| 任务 | `/api/v1/tasks` | 个人任务 CRUD、搜索、筛选 |
| 团队 | `/api/v1/teams` | 团队 CRUD、成员管理、角色管理 |
| 团队任务 | `/api/v1/teams/{teamId}/tasks` | 团队任务管理、分配、统计 |
| 操作日志 | `/api/v1/task-logs` | 任务操作日志查询 |
| 用户查询 | `/api/v1/users` | 用户信息查询 |

所有接口统一返回格式：

```json
{
  "code": 200,
  "message": "success",
  "data": { }
}
```

详细的接口定义请参考 `docs/` 目录下的接口文档。

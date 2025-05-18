
</html># 智能相册系统 - 开发者文档

*技术参考与开发指南*

## 1. 系统架构

智能相册系统采用现代微服务架构，包含三个主要组件：

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Vue 前端   │───▶│   Java 后端  │───▶│ PostgreSQL  │
└─────────────┘    └──────┬──────┘    └─────────────┘
                         │
                         ▼
                   ┌─────────────┐
                   │ Python 服务 │
                   └─────────────┘
```

- **前端**: Vue.js 构建的SPA应用
- **后端**: Spring Boot REST API服务
- **数据库**: PostgreSQL 关系型数据库
- **AI服务**: Flask Python服务，提供视频生成和AI分析

## 2. 技术栈

### 2.1 前端
- Vue.js 3 + Vue Router + Vuex
- Element Plus UI组件库
- Axios HTTP客户端
- SCSS 样式处理

### 2.2 后端
- Java 21 + Spring Boot 3.x
- MyBatis-Plus ORM框架
- JWT 认证
- Maven 构建工具

### 2.3 Python服务
- Flask Web框架
- OpenCV 图像处理
- FFmpeg 视频处理
- NumPy 数值计算

### 2.4 数据存储
- PostgreSQL 数据库
- 文件存储: 本地文件系统

### 2.5 部署与集成
- Docker + Docker Compose
- Jenkins CI/CD
- Apifox 接口测试

## 3. 开发环境设置

### 3.1 前提条件
- JDK 21
- Node.js 16+
- Python 3.8+
- PostgreSQL 13+
- Docker & Docker Compose
- Git

### 3.2 后端设置
```bash
# 克隆代码
git clone -b master https://github.com/sustech-cs304/team-project-25spring-14_.git backend

# 进入项目目录
cd backend

# 构建项目
mvn clean install -DskipTests

# 运行应用
mvn spring-boot:run
```

### 3.3 前端设置
```bash
# 克隆代码
git clone -b vue https://github.com/sustech-cs304/team-project-25spring-14_.git frontend

# 进入项目目录
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run serve
```

### 3.4 Python服务设置
```bash
# 克隆代码
git clone -b python https://github.com/sustech-cs304/team-project-25spring-14_.git python-service

# 进入项目目录
cd python-service

# 安装依赖
pip install -r requirements.txt

# 启动服务
python app.py
```

### 3.5 数据库设置
```bash
# 创建数据库
createdb smart_photo_album

# 导入初始架构
psql -d smart_photo_album -f backend/album.sql
```

## 4. API文档

系统API遵循RESTful设计原则，详细文档已在Apifox中维护：

[[API文档链接](https://apifox.com/apidoc/shared-a472ed7f-c497-42c9-977f-b67fde9e980d)](https://apifox.com/apidoc/shared-a472ed7f-c497-42c9-977f-b67fde9e980d)

### 4.1 主要API端点

| 模块 | 基础路径 | 功能描述 |
|------|----------|----------|
| 用户 | `/user` | 用户注册、登录、信息管理 |
| 相册 | `/albums` | 相册CRUD操作 |
| 照片 | `/photos` | 照片上传、管理、编辑 |
| 社交 | `/social` | 点赞、评论、关注等社交功能 |
| 视频 | `/video` | 视频生成、处理 |

### 4.2 认证方式

系统使用JWT令牌进行API认证：

1. 客户端通过 `/user/login` 获取令牌
2. 所有后续请求在HTTP头部添加 `Authorization: Bearer {token}`
3. 令牌默认有效期为24小时

## 5. 数据库结构

### 5.1 核心表结构

- **tb_user**: 用户信息表
- **tb_album**: 相册表
- **tb_photo**: 照片表
- **tb_post**: 社交动态表
- **tb_comment**: 评论表
- **tb_like**: 点赞表
- **tb_follow**: 关注关系表
- **tb_report**: 内容举报表
- **tb_photo_ai**: 照片AI分析结果表

### 5.2 关键关系

- 一个用户可以拥有多个相册
- 一个相册包含多张照片
- 一个用户可以创建多个社交动态帖子
- 帖子可以包含多张照片引用
- 用户之间可以建立关注关系

## 6. 代码组织结构

### 6.1 后端项目结构

```
src/main/java/com/example/album/
├── config/          # 应用配置
├── controller/      # REST控制器
├── dto/             # 数据传输对象
├── entity/          # 实体类
├── mapper/          # MyBatis接口
├── service/         # 业务逻辑
│   └── impl/        # 服务实现
├── utils/           # 工具类
└── vo/              # 视图对象
```

### 6.2 前端项目结构

```
src/
├── api/             # API调用
├── assets/          # 静态资源
├── components/      # 组件
├── router/          # 路由配置
├── store/           # Vuex状态管理
├── utils/           # 工具函数
└── views/           # 页面视图
```

### 6.3 Python服务结构

```
python-service/
├── app.py           # Flask应用入口
```


## 9. 部署指南

### 9.1 Docker部署

系统使用Docker Compose进行容器化部署：

```yaml
# docker-compose.yml 示例
version: '3.8'
services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: smart_photo_album
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./sql-init:/docker-entrypoint-initdb.d
  
  backend:
    image: photo-album-backend:latest
    depends_on:
      - postgres
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/smart_photo_album
  
  python:
    image: photo-album-python:latest
    ports:
      - "5000:5000"
  
  frontend:
    image: photo-album-frontend:latest
    ports:
      - "80:80"
    depends_on:
      - backend
      - python

volumes:
  pg_data:
```

### 9.2 CI/CD流程

项目使用Jenkins实现CI/CD自动化：

1. 代码推送触发Jenkins构建
2. 执行代码编译和测试
3. 构建Docker镜像
4. 部署到目标环境

## 10. 故障排除

### 10.1 常见问题

- **数据库连接失败**: 检查PostgreSQL配置和网络连接
- **照片上传失败**: 确认存储路径权限和存储空间
- **Python服务不可用**: 检查依赖安装和Flask服务日志

*如需更多技术支持，请联系开发团队或提交Issue*
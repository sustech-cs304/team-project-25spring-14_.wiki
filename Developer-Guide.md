<html>
<body>
<!--StartFragment--><html><head></head><body><h1>智能相册系统 - 开发者文档</h1>
<p><em>技术参考与开发指南</em></p>
<h2>1. 系统架构</h2>
<p>智能相册系统采用现代微服务架构，包含三个主要组件：</p>
<pre><code>┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Vue 前端   │───▶│   Java 后端  │───▶│ PostgreSQL  │
└─────────────┘    └──────┬──────┘    └─────────────┘
                         │
                         ▼
                   ┌─────────────┐
                   │ Python 服务 │
                   └─────────────┘
</code></pre>
<ul>
<li><strong>前端</strong>: Vue.js 构建的SPA应用</li>
<li><strong>后端</strong>: Spring Boot REST API服务</li>
<li><strong>数据库</strong>: PostgreSQL 关系型数据库</li>
<li><strong>AI服务</strong>: Flask Python服务，提供视频生成和AI分析</li>
</ul>
<h2>2. 技术栈</h2>
<h3>2.1 前端</h3>
<ul>
<li>Vue.js 3 + Vue Router + Vuex</li>
<li>Element Plus UI组件库</li>
<li>Axios HTTP客户端</li>
<li>SCSS 样式处理</li>
</ul>
<h3>2.2 后端</h3>
<ul>
<li>Java 21 + Spring Boot 3.x</li>
<li>MyBatis-Plus ORM框架</li>
<li>JWT 认证</li>
<li>Maven 构建工具</li>
</ul>
<h3>2.3 Python服务</h3>
<ul>
<li>Flask Web框架</li>
<li>OpenCV 图像处理</li>
<li>FFmpeg 视频处理</li>
<li>NumPy 数值计算</li>
</ul>
<h3>2.4 数据存储</h3>
<ul>
<li>PostgreSQL 数据库</li>
<li>文件存储: 本地文件系统</li>
</ul>
<h3>2.5 部署与集成</h3>
<ul>
<li>Docker + Docker Compose</li>
<li>Jenkins CI/CD</li>
<li>Apifox 接口测试</li>
</ul>
<h2>3. 开发环境设置</h2>
<h3>3.1 前提条件</h3>
<ul>
<li>JDK 21</li>
<li>Node.js 16+</li>
<li>Python 3.8+</li>
<li>PostgreSQL 13+</li>
<li>Docker &amp; Docker Compose</li>
<li>Git</li>
</ul>
<h3>3.2 后端设置</h3>
<pre><code class="language-bash"># 克隆代码
git clone -b master https://github.com/sustech-cs304/team-project-25spring-14_.git backend

# 进入项目目录
cd backend

# 构建项目
mvn clean install -DskipTests

# 运行应用
mvn spring-boot:run
</code></pre>
<h3>3.3 前端设置</h3>
<pre><code class="language-bash"># 克隆代码
git clone -b vue https://github.com/sustech-cs304/team-project-25spring-14_.git frontend

# 进入项目目录
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run serve
</code></pre>
<h3>3.4 Python服务设置</h3>
<pre><code class="language-bash"># 克隆代码
git clone -b python https://github.com/sustech-cs304/team-project-25spring-14_.git python-service

# 进入项目目录
cd python-service

# 安装依赖
pip install -r requirements.txt

# 启动服务
python app.py
</code></pre>
<h3>3.5 数据库设置</h3>
<pre><code class="language-bash"># 创建数据库
createdb smart_photo_album

# 导入初始架构
psql -d smart_photo_album -f backend/album.sql
</code></pre>
<h2>4. API文档</h2>
<p>系统API遵循RESTful设计原则，详细文档已在Apifox中维护：</p>
<p><a href="https://apifox.com/apidoc/shared-a472ed7f-c497-42c9-977f-b67fde9e980d">API文档链接</a></p>
<h3>4.1 主要API端点</h3>

模块 | 基础路径 | 功能描述
-- | -- | --
用户 | /user | 用户注册、登录、信息管理
相册 | /albums | 相册CRUD操作
照片 | /photos | 照片上传、管理、编辑
社交 | /social | 点赞、评论、关注等社交功能
视频 | /video | 视频生成、处理


<h3>4.2 认证方式</h3>
<p>系统使用JWT令牌进行API认证：</p>
<ol>
<li>客户端通过 <code>/user/login</code> 获取令牌</li>
<li>所有后续请求在HTTP头部添加 <code>Authorization: Bearer {token}</code></li>
<li>令牌默认有效期为24小时</li>
</ol>
<h2>5. 数据库结构</h2>
<h3>5.1 核心表结构</h3>
<ul>
<li><strong>tb_user</strong>: 用户信息表</li>
<li><strong>tb_album</strong>: 相册表</li>
<li><strong>tb_photo</strong>: 照片表</li>
<li><strong>tb_post</strong>: 社交动态表</li>
<li><strong>tb_comment</strong>: 评论表</li>
<li><strong>tb_like</strong>: 点赞表</li>
<li><strong>tb_follow</strong>: 关注关系表</li>
<li><strong>tb_report</strong>: 内容举报表</li>
<li><strong>tb_photo_ai</strong>: 照片AI分析结果表</li>
</ul>
<h3>5.2 关键关系</h3>
<ul>
<li>一个用户可以拥有多个相册</li>
<li>一个相册包含多张照片</li>
<li>一个用户可以创建多个社交动态帖子</li>
<li>帖子可以包含多张照片引用</li>
<li>用户之间可以建立关注关系</li>
</ul>
<h2>6. 代码组织结构</h2>
<h3>6.1 后端项目结构</h3>
<pre><code>src/main/java/com/example/album/
├── config/          # 应用配置
├── controller/      # REST控制器
├── dto/             # 数据传输对象
├── entity/          # 实体类
├── mapper/          # MyBatis接口
├── service/         # 业务逻辑
│   └── impl/        # 服务实现
├── utils/           # 工具类
└── vo/              # 视图对象
</code></pre>
<h3>6.2 前端项目结构</h3>
<pre><code>src/
├── api/             # API调用
├── assets/          # 静态资源
├── components/      # 组件
├── router/          # 路由配置
├── store/           # Vuex状态管理
├── utils/           # 工具函数
└── views/           # 页面视图
</code></pre>
<h3>6.3 Python服务结构</h3>
<pre><code>python-service/
├── app.py           # Flask应用入口
├── video_generator/ # 视频生成模块
└── image_analysis/  # 图像分析模块
</code></pre>
<h2>7. 核心模块介绍</h2>
<h3>7.1 用户认证模块</h3>
<p>用户认证基于JWT实现，主要包含：</p>
<ul>
<li><code>UserController</code>: 处理注册、登录请求</li>
<li><code>JwtUtil</code>: 生成和验证JWT令牌</li>
<li><code>TokenInterceptor</code>: 拦截请求并验证令牌</li>
</ul>
<h3>7.2 存储服务</h3>
<p><code>StorageService</code>接口定义了照片存储的核心功能：</p>
<pre><code class="language-java">public interface StorageService {
    PhotoStorageResult storePhoto(MultipartFile file, int userId) throws IOException;
    void deletePhoto(String fileUrl) throws IOException;
    Photo getById(Integer coverPhotoId);
    List&lt;Photo&gt; getPhotosByAlbumId(Integer albumId);
    String getFullUrl(String fileUrl);
}
</code></pre>
<h3>7.3 视频生成服务</h3>
<p>Python视频生成服务提供以下API：</p>
<ul>
<li><code>/image_to_video</code>: 将照片集合转换为视频</li>
<li><code>/add_captions</code>: 为视频添加字幕</li>
</ul>
<h2>8. 开发流程与规范</h2>
<h3>8.1 Git工作流</h3>
<p>项目采用基于分支的开发模式：</p>
<ul>
<li><code>master</code>: 主分支，保持稳定可部署状态</li>
<li><code>vue</code>: 前端开发分支</li>
<li><code>python</code>: Python服务分支</li>
<li><code>feature/*</code>: 功能开发分支</li>
<li><code>bugfix/*</code>: 问题修复分支</li>
</ul>
<h3>8.2 代码风格</h3>
<ul>
<li><strong>Java代码</strong>: 遵循Google Java代码规范</li>
<li><strong>JavaScript/Vue</strong>: 使用ESLint和Prettier</li>
<li><strong>Python</strong>: 遵循PEP 8规范</li>
</ul>
<h3>8.3 提交规范</h3>
<p>提交信息格式：</p>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;subject&gt;

&lt;body&gt;
</code></pre>
<p>类型包括：</p>
<ul>
<li><code>feat</code>: 新功能</li>
<li><code>fix</code>: 修复bug</li>
<li><code>docs</code>: 文档修改</li>
<li><code>style</code>: 代码格式修改</li>
<li><code>refactor</code>: 重构</li>
<li><code>test</code>: 添加测试</li>
<li><code>chore</code>: 构建过程或辅助工具变动</li>
</ul>
<h3>8.4 测试规范</h3>
<ul>
<li>API测试使用Apifox进行自动化测试</li>
<li>核心业务逻辑应编写单元测试</li>
<li>提交前运行测试确保代码质量</li>
</ul>
<h2>9. 部署指南</h2>
<h3>9.1 Docker部署</h3>
<p>系统使用Docker Compose进行容器化部署：</p>
<pre><code class="language-yaml"># docker-compose.yml 示例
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
</code></pre>
<h3>9.2 CI/CD流程</h3>
<p>项目使用Jenkins实现CI/CD自动化：</p>
<ol>
<li>代码推送触发Jenkins构建</li>
<li>执行代码编译和测试</li>
<li>构建Docker镜像</li>
<li>部署到目标环境</li>
</ol>
<h2>10. 故障排除</h2>
<h3>10.1 常见问题</h3>
<ul>
<li><strong>数据库连接失败</strong>: 检查PostgreSQL配置和网络连接</li>
<li><strong>照片上传失败</strong>: 确认存储路径权限和存储空间</li>
<li><strong>Python服务不可用</strong>: 检查依赖安装和Flask服务日志</li>
</ul>
<h3>10.2 日志查看</h3>
<ul>
<li>后端日志: <code>backend/logs/</code></li>
<li>Python服务日志: 标准输出或配置的日志文件</li>
<li>容器日志: <code>docker logs &lt;container_name&gt;</code></li>
</ul>
<hr>
<p><em>如需更多技术支持，请联系开发团队或提交Issue</em></p></body></html><!--EndFragment-->
</body>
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
├── video_generator/ # 视频生成模块
└── image_analysis/  # 图像分析模块
```

## 7. 核心模块介绍

### 7.1 用户认证模块

用户认证基于JWT实现，主要包含：

- `UserController`: 处理注册、登录请求
- `JwtUtil`: 生成和验证JWT令牌
- `TokenInterceptor`: 拦截请求并验证令牌

### 7.2 存储服务

`StorageService`接口定义了照片存储的核心功能：

```java
public interface StorageService {
    PhotoStorageResult storePhoto(MultipartFile file, int userId) throws IOException;
    void deletePhoto(String fileUrl) throws IOException;
    Photo getById(Integer coverPhotoId);
    List<Photo> getPhotosByAlbumId(Integer albumId);
    String getFullUrl(String fileUrl);
}
```

### 7.3 视频生成服务

Python视频生成服务提供以下API：

- `/image_to_video`: 将照片集合转换为视频
- `/add_captions`: 为视频添加字幕

## 8. 开发流程与规范

### 8.1 Git工作流

项目采用基于分支的开发模式：

- `master`: 主分支，保持稳定可部署状态
- `vue`: 前端开发分支
- `python`: Python服务分支
- `feature/*`: 功能开发分支
- `bugfix/*`: 问题修复分支

### 8.2 代码风格

- **Java代码**: 遵循Google Java代码规范
- **JavaScript/Vue**: 使用ESLint和Prettier
- **Python**: 遵循PEP 8规范

### 8.3 提交规范

提交信息格式：
```
<type>(<scope>): <subject>

<body>
```

类型包括：
- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档修改
- `style`: 代码格式修改
- `refactor`: 重构
- `test`: 添加测试
- `chore`: 构建过程或辅助工具变动

### 8.4 测试规范

- API测试使用Apifox进行自动化测试
- 核心业务逻辑应编写单元测试
- 提交前运行测试确保代码质量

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

### 10.2 日志查看

- 后端日志: `backend/logs/`
- Python服务日志: 标准输出或配置的日志文件
- 容器日志: `docker logs <container_name>`

---

*如需更多技术支持，请联系开发团队或提交Issue*
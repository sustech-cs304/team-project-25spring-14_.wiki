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
</code></pre>
</body>

*如需更多技术支持，请联系开发团队或提交Issue*
# 智能相册系统 - 用户指南

*简明部署与使用手册*

## 1. 系统介绍

智能相册系统是一个照片管理和分享平台，支持照片上传、智能分类、社交分享以及视频生成功能。系统采用前后端分离架构，使用Docker容器化部署，包含Java后端、Vue前端和Python服务组件。

## 2. 部署指南

### 2.1 使用Jenkins部署（推荐）

使用Jenkins可实现一键式自动部署：

1. 访问Jenkins控制台，创建新任务
2. 配置代码仓库：
   - 后端分支: `master`
   - 前端分支: `vue`
   - Python服务分支: `python`
3. 使用提供的Jenkinsfile作为流水线脚本
4. 点击"立即构建"，Jenkins将自动完成：
   - 代码拉取
   - 前后端构建
   - Docker镜像创建
   - 容器部署
   - 数据库初始化

部署完成后，可通过以下地址访问：
- 前端: `http://localhost`
- 后端API: `http://localhost:8080`

### 2.2 手动部署（无Jenkins环境）

如无Jenkins环境，按以下步骤手动部署：

1. 克隆代码仓库：
```bash
# 后端（包含SQL脚本）
git clone -b master https://github.com/sustech-cs304/team-project-25spring-14_.git backend
# 前端
git clone -b vue https://github.com/sustech-cs304/team-project-25spring-14_.git frontend
# Python服务
git clone -b python https://github.com/sustech-cs304/team-project-25spring-14_.git python-service
```

2. 部署Python服务：
```bash
cd python-service
# 安装依赖
pip install -r requirements.txt
# 启动Flask服务
python app.py
```

3. 准备数据库初始化脚本：
```bash
mkdir -p sql-init
# 从backend仓库中复制SQL脚本到sql-init目录
cp backend/album.sql sql-init/01-init-schema.sql
```

4. 构建后端：
```bash
cd backend
mvn clean package -DskipTests
```

5. 构建前端：
```bash
cd frontend
npm install
npm run build
```

6. 使用Docker Compose部署：
```bash
# 创建docker-compose.yml文件
# 使用README中提供的模板
docker-compose up -d
```

## 3. 基本使用指南

### 3.1 账户管理

- **注册**: 访问首页，点击"注册"按钮，填写用户名、邮箱和密码
- **登录**: 使用用户名和密码登录系统
- **设置**: 点击头像→"设置"可修改个人信息

### 3.2 相册功能

- **创建相册**: 点击"+"按钮，输入名称和描述，选择隐私设置
- **上传照片**: 进入相册，点击"上传"按钮，选择文件或拖放照片，上传的照片可能被ai模型识别并自动给出tag分类
- **管理照片**: 选择照片可进行编辑、移动、删除等操作
- **分享相册**: 点击"分享"按钮，可以把照片分享到用户共享空间

### 3.3 视频功能

- **创建视频**: 选择多张照片，点击"创建视频"按钮
- **添加音频**: 上传背景音乐或使用系统提供的音效
- **设置转场效果**: 选择照片间的过渡效果
- **添加字幕**: 使用字幕编辑器为视频添加文字

### 3.4 社交功能

- **关注用户**: 访问用户主页，点击"关注"按钮
- **点赞评论**: 在照片下方可进行点赞和评论互动
- **发布动态**: 点击"发布"按钮创建包含照片的动态
- **私信**: 点击消息图标与其他用户进行私聊

### 3.5 搜索功能

- **基本搜索**: 使用顶部搜索框输入关键词
- **高级搜索**: 可按日期、内容类型等多种类型筛选，还可以根据ai生成的tag智能查询

### 3.6 照片剪辑

- 可以在照片剪辑页面剪辑或美化照片


## 4. 管理员功能

使用管理员账户登录可访问以下功能：

- **用户管理**: 查看、编辑和禁用用户账户
- **内容审核**: 处理被举报的内容
- **系统监控**: 查看系统运行状态和使用统计

---

*如需更多帮助，请联系系统管理员或查阅开发者文档*
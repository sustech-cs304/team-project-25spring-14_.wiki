# 开发者文档

## 目录
- [技术架构](#技术架构)
- [开发环境设置](#开发环境设置)
- [API文档](#api文档)
- [数据库设计](#数据库设计)
- [贡献指南](#贡献指南)

## 技术架构
智能相册系统采用前后端分离架构:
- 前端: Vue.js
- 后端: Spring Boot
- 数据库: PostgreSQL
- 存储: 文件系统/对象存储

[查看详细架构文档](./Architecture)

## 开发环境设置
1. [本地开发环境配置](./Local-Dev-Setup)
2. [Docker开发环境](./Docker-Dev-Setup)

## API文档
- [认证API](./Auth-API)
- [用户API](./User-API)
- [相册API](./Album-API)
- [照片API](./Photo-API)
- [社交API](./Social-API)

## 数据库设计
- [ER图](./ER-Diagram)
- [表结构](./Database-Schema)
- [索引设计](./Database-Indexes)

## 贡献指南
- [代码规范](./Code-Style)
- [Git工作流](./Git-Workflow)
- [提交PR流程](./Pull-Request)
- [CI/CD流程](./CI-CD-Pipeline)
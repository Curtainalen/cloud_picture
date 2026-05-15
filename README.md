# 智能协同云图库

面向团队与个人的图片素材管理平台，支持公开图库、私有/团队空间、协同编辑、AI 扩图、以图搜图、数据分析等能力。

## 技术栈

| 模块 | 技术 |
|------|------|
| 前端 | Vue 3、TypeScript、Vite、Ant Design Vue、Pinia、ECharts |
| 后端 | Spring Boot 2.7、MyBatis-Plus、Sa-Token、Redis、MySQL |
| 存储 | 腾讯云 COS |
| 其他 | WebSocket 协同编辑、阿里云 AI 扩图、Knife4j 接口文档 |

## 项目结构

```
├── yu-picture-frontend/      # 前端工程
├── yu-picture-backend/       # 后端工程（主版本）
└── yu-picture-backend-ddd/   # 后端 DDD 分层版本（可选参考）
```

## 环境要求

- JDK 8+
- Maven 3.6+
- Node.js 18+
- MySQL 8+
- Redis 6+

## 快速开始

### 1. 后端

```bash
cd yu-picture-backend
```

复制配置示例并填写真实信息：

```bash
# 将 application-example.yml 复制为 application-local.yml 后修改
cp src/main/resources/application-example.yml src/main/resources/application-local.yml
```

在 `application-local.yml` 中配置 MySQL、Redis、腾讯云 COS、阿里云 AI 等密钥。

启动：

```bash
mvn spring-boot:run
```

默认地址：`http://localhost:8123/api`  
接口文档：`http://localhost:8123/api/doc.html`

### 2. 前端

```bash
cd yu-picture-frontend
npm install
cp .env.example .env
```

编辑 `.env`（生产环境可使用 `.env.production`）：

```env
VITE_API_BASE_URL=http://localhost:8123
VITE_WS_BASE_URL=ws://localhost:8123
```

启动开发服务：

```bash
npm run dev
```

浏览器访问终端提示的本地地址（一般为 `http://localhost:5173`）。

## 主要功能

- 用户注册、登录、权限与 VIP 兑换
- 图片上传（本地上传 / URL 上传）、审核、检索与批量管理
- 公开图库、私有空间、团队空间及成员权限
- 图片协同编辑（WebSocket）
- AI 扩图、以图搜图
- 空间用量与标签等数据分析

## 配置说明

| 文件 | 说明 |
|------|------|
| `application.yml` | 默认配置模板（占位符，可提交仓库） |
| `application-local.yml` | 本地真实配置（已 gitignore，勿提交） |
| `application-example.yml` | 配置字段说明示例 |
| `.env` | 前端 API / WebSocket 地址（已 gitignore） |
| `.env.example` | 前端环境变量示例 |

## 构建部署

**后端打包：**

```bash
cd yu-picture-backend
mvn clean package -DskipTests
java -jar target/yu-picture-backend-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

**前端打包：**

```bash
cd yu-picture-frontend
npm run build
# 产物在 dist/ 目录，可部署到 Nginx 等静态服务器
```

## 许可证

仅供学习与交流使用；部署生产环境前请自行完善安全与合规配置。

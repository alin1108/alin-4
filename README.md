# AI掘金头条新闻系统(Toutiao News)
- 一个基于FastAPI和SQLAlchemy构建的现代化新闻系统，支持用户注册登录、新闻浏览、收藏和历史记录等功能，配套Vue3移动端前端

## 项目概述
- 这是一个仿今日头条的新闻系统，采用前后端分离架构：
  - **后端**：异步Python框架FastAPI + MySQL数据库 + SQLAlchemy ORM，提供完整的用户管理、新闻浏览、收藏和历史记录API
  - **前端**：Vue3 + Vant移动端SPA，支持新闻浏览、AI问答、收藏/历史、主题切换和中英文国际化

## 技术栈

### 后端
- 后端框架：FastAPI
- 数据库：MySQL
- ORM：SQLAlchemy(异步)
- 数据库驱动：aiomysql
- 密码加密：passlib+bcrypt
- 缓存系统：Redis
- 异步支持：Python asyncio

### 前端
- 前端框架：Vue 3 (Composition API)
- 构建工具：Vite
- UI组件库：Vant 4 (移动端)
- 状态管理：Pinia + 持久化插件
- 路由：Vue Router 4
- 国际化：vue-i18n (中/英双语)
- 网络请求：axios
- AI问答：阿里云DashScope (SSE流式输出) + marked + DOMPurify

## 项目结构

```
alin-4/
├── backend/                          # 后端项目 (toutiao_backend)
│   ├── crud/                      # 数据访问层（CRUD操作）
│   │   ├── favorite.py            # 收藏相关数据库操作
│   │   ├── history.py             # 历史记录相关数据库操作
│   │   ├── news.py                # 新闻相关数据库操作
│   │   └── users.py               # 用户相关数据库操作
│   ├── models/                      # 数据模型定义
│   ├── routers/                     # API路由定义
│   ├── schemas/                     # 数据验证模型（Pydantic模型）
│   ├── utils/                       # 工具函数目录
│   ├── config/                      # 配置相关
│   │   ├── db_conf.py              # 数据库配置文件
│   │   └── cache_conf.py           # Redis缓存配置
│   ├── main.py                      # 应用入口文件
│   └── test_main.http              # HTTP接口测试文件
│
├── frontend/                         # 前端项目 (Vue3 + Vant 移动端)
│   ├── index.html                   # 入口HTML
│   ├── package.json                 # 依赖配置
│   ├── vite.config.js               # Vite构建配置
│   ├── public/                      # 静态资源
│   └── src/
│       ├── main.js                  # 前端入口 (注册Vant/i18n/路由/Pinia)
│       ├── App.vue                  # 根组件 (keep-alive路由缓存)
│       ├── config/api.js            # API地址与AI问答配置
│       ├── router/index.js          # 路由配置 (11个页面)
│       ├── store/                   # Pinia状态管理
│       │   ├── user.js             # 用户登录/注册/信息/改密
│       │   ├── theme.js            # 主题切换 (4套主题)
│       │   ├── language.js         # 语言切换
│       │   └── modules/            # news/favorite/history 模块
│       ├── i18n/                    # 国际化 (zh-CN / en-US)
│       ├── components/              # 公共组件 (NewsItem/TabBar)
│       └── views/                   # 页面组件
│           ├── Home.vue            # 首页 (分类Tab+下拉刷新+上拉加载)
│           ├── NewsDetail.vue      # 新闻详情 (收藏+相关推荐)
│           ├── Category.vue        # 分类页
│           ├── AIChat.vue          # AI问答 (SSE流式对话)
│           ├── Login.vue / Register.vue   # 登录/注册
│           ├── My.vue / Profile.vue       # 我的/个人信息
│           ├── Favorite.vue / History.vue # 收藏/浏览历史
│           └── Settings.vue        # 设置 (主题+语言)
│
├── 头条新闻学习笔记/                  # 学习笔记
└── README.md
```

> 说明：后端目录当前位于仓库根目录（`crud/`、`routers/` 等），上图为规划中的理想结构；如需将后端整体移入 `backend/` 子目录可另行操作。

## 功能模块

### 用户管理模块
- 用户注册 / 登录 / 信息获取 / 信息更新 / 密码修改

### 新闻模块
- 新闻分类获取、新闻列表（分页+分类筛选）、新闻详情、浏览量统计

### 收藏模块
- 添加/取消收藏、收藏列表、清空收藏、收藏状态检查

### 浏览历史模块
- 添加浏览记录、历史列表、删除单条、清空历史

### 缓存模块 (Redis)
- 新闻详情缓存（1小时）、新闻列表缓存（30分钟）、分类数据缓存（2小时）、用户历史记录缓存（1小时）

### 前端特色功能
- **AI问答**：接入阿里云DashScope大模型，SSE流式输出，支持Markdown渲染（DOMPurify防XSS）
- **主题切换**：浅色/深色/蓝色/绿色 4套主题，CSS变量动态切换
- **国际化**：中英文双语一键切换
- **移动端体验**：750px适配、iPhone安全区、下拉刷新、骨架屏动画

## 数据库设计

### 主要数据表
1. **用户表(user)**：用户名、密码(加密)、昵称、头像等
2. **用户令牌表(user_token)**：认证令牌管理，支持过期机制
3. **新闻分类表(news_category)**：分类信息
4. **新闻表(news)**：标题、内容、作者、浏览量等
5. **收藏表(favorite)**：关联用户和新闻
6. **浏览历史表(history)**：关联用户和新闻

## API接口说明

### 用户相关接口
| 接口 | 方法 | 说明 |
| ---- | ---- | ---- |
| `/api/user/register` | POST | 用户注册 |
| `/api/user/login` | POST | 用户登录 |
| `/api/user/info` | GET | 获取用户信息 |
| `/api/user/update` | PUT | 更新用户信息 |
| `/api/user/password` | PUT | 修改用户密码 |

### 新闻相关接口
| 接口 | 方法 | 说明 |
| ---- | ---- | ---- |
| `/api/news/categories` | GET | 获取新闻分类列表 |
| `/api/news/list` | GET | 获取新闻列表 |
| `/api/news/detail` | GET | 获取新闻详情 |

### 收藏相关接口
| 接口 | 方法 | 说明 |
| ---- | ---- | ---- |
| `/api/favorite/check` | GET | 检查新闻收藏状态 |
| `/api/favorite/add` | POST | 添加收藏 |
| `/api/favorite/remove` | DELETE | 取消收藏 |
| `/api/favorite/list` | GET | 获取收藏列表 |
| `/api/favorite/clear` | DELETE | 清空所有收藏 |

### 浏览历史相关接口
| 接口 | 方法 | 说明 |
| ---- | ---- | ---- |
| `/api/history/add` | POST | 添加浏览记录 |
| `/api/history/list` | GET | 获取浏览历史列表 |
| `/api/history/delete/{history_id}` | DELETE | 删除单条浏览记录 |
| `/api/history/clear` | DELETE | 清空浏览历史 |

## 快速开始

### 环境要求
- Python 3.10+ / Node.js 18+
- MySQL 8.0+ / Redis

### 启动后端
```bash
# 安装依赖
pip install -r requirements.txt

# 配置数据库 (config/db_conf.py) 和 Redis (config/cache_conf.py)

# 启动服务 (默认 http://127.0.0.1:8000)
uvicorn main:app --reload
```

### 启动前端
```bash
cd frontend

# 安装依赖
npm install

# 配置API地址与AI问答Key
# 修改 src/config/api.js:
#   - baseURL: 后端地址 (默认 http://127.0.0.1:8000)
#   - apiKey: 你的DashScope API Key

# 启动开发服务器 (默认 http://localhost:5173)
npm run dev

# 构建生产版本
npm run build
```

> ⚠️ 安全提示：`src/config/api.js` 中的 API Key 请勿提交到仓库，已通过 `.gitignore` 排除 `.env` 文件，建议后续将 Key 迁移至环境变量。

### 测试账号
- 用户名：admin
- 密码：123456

## 认证机制

系统使用基于令牌(Token)的认证机制：
1. 用户登录成功后返回访问令牌
2. 需要认证的接口在请求头中添加 `Authorization: {token}`
3. 令牌有效期为7天

## 错误处理

- 用户认证失败返回401状态码
- 资源不存在返回404状态码
- 服务器内部错误返回500状态码

## 开发规范

- 后端使用异步数据库操作，所有密码均加密存储
- 接口返回统一的JSON格式
- 缓存操作封装成独立函数便于调用
- 前端状态集中管理（Pinia），组件按页面/公共组件分层

## 性能优化

- Redis缓存热点数据
- 异步数据库提升并发性能
- 合理的数据库索引设计
- 连接池管理减少连接开销
- 前端路由懒加载 + keep-alive页面缓存

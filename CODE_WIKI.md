# 第二曲线 · 成都AI创客社区 - Code Wiki

> 本文档为「第二曲线」项目提供全面的代码架构参考，包括项目结构、模块职责、关键类函数、依赖关系和运行方式。

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术栈](#2-技术栈)
- [3. 项目结构](#3-项目结构)
- [4. 核心模块详解](#4-核心模块详解)
- [5. 组件系统](#5-组件系统)
- [6. 页面路由](#6-页面路由)
- [7. 数据库设计](#7-数据库设计)
- [8. 权限系统](#8-权限系统)
- [9. 环境配置](#9-环境配置)
- [10. 运行与部署](#10-运行与部署)

---

## 1. 项目概述

### 1.1 项目简介

**第二曲线 · 成都AI创客社区** 是一个面向成都地区AI创业者和开发者的社区网站平台。

**项目特点**：
- 全栈 Next.js 应用
- 基于 Supabase 的 BaaS 后端服务
- 响应式移动优先设计
- 社区内容管理 + 用户系统

### 1.2 核心功能

| 模块 | 描述 | 状态 |
|------|------|------|
| 首页 | 社区概览、案例展示、活动预告、积分排行 | ✅ 完成 |
| 知识库 | 学习资料、工具库、专题系列 | ✅ 完成 |
| 实战案例 | 案例列表、详情、发布功能 | ✅ 完成 |
| 资源对接 | 成员墙、需求广场 | ✅ 完成 |
| 社区论坛 | 帖子列表、发布、评论、点赞收藏 | ✅ 完成 |
| 线下活动 | 活动列表、报名管理 | ✅ 完成 |
| VIP会员 | 会员权益、升级管理 | ✅ 完成 |
| 用户系统 | 注册登录、个人中心、站内信 | ✅ 完成 |
| 后台管理 | 积分管理、内容审核 | ✅ 完成 |
| 积分系统 | 积分奖励、排行榜、交易记录 | ✅ 完成 |

---

## 2. 技术栈

### 2.1 前端技术

| 技术 | 版本 | 用途 |
|------|------|------|
| Next.js | 14.1.0 | React 框架，页面路由 |
| React | 18.2.0 | UI 库 |
| Tailwind CSS | 3.4.1 | 样式框架 |
| PostCSS | 8.4.33 | CSS 处理 |
| Autoprefixer | 10.4.17 | CSS 前缀处理 |

### 2.2 后端服务

| 服务 | 用途 |
|------|------|
| Supabase | 数据库 + 认证 + 存储 |
| Vercel | 静态部署 |

### 2.3 核心依赖

```json
{
  "@supabase/auth-helpers-nextjs": "^0.15.0",
  "@supabase/supabase-js": "^2.99.3",
  "gray-matter": "^4.0.3",
  "marked": "^12.0.0",
  "next": "14.1.0",
  "react": "18.2.0",
  "react-dom": "18.2.0"
}
```

---

## 3. 项目结构

```
secondcurve-website/
├── components/              # React 组件
│   ├── CasePublishModal.js  # 案例发布弹窗
│   ├── MemberPublishModal.js# 成员发布弹窗
│   ├── Pagination.js        # 分页组件
│   ├── Skeleton.js          # 加载骨架屏
│   └── Toast.js              # 通知提示组件
│
├── lib/                      # 核心业务逻辑
│   ├── auth/                 # 认证模块
│   │   ├── index.js         # 用户认证
│   │   └── permissions.js    # 权限管理
│   ├── supabase/            # 数据库客户端
│   │   └── client.js        # Supabase 初始化
│   ├── data.js              # 本地静态数据
│   ├── forum.js             # 论坛功能
│   ├── messages.js          # 站内信
│   ├── points.js            # 积分系统
│   └── upload.js            # 文件上传
│
├── pages/                    # Next.js 页面
│   ├── _app.js              # 全局布局
│   ├── index.js             # 首页
│   ├── about.js              # 关于我们
│   ├── admin/               # 后台管理
│   │   ├── points.js        # 积分设置
│   │   └── knowledge.js     # 知识库管理
│   ├── card/                 # 名片模块
│   │   ├── [id].js          # 名片详情
│   │   ├── edit.js          # 编辑名片
│   │   └── index.js         # 名片列表
│   ├── cases/               # 案例模块
│   │   └── [id].js          # 案例详情
│   ├── events/              # 活动模块
│   │   ├── index.js         # 活动列表
│   │   └── [id]/register.js # 活动报名
│   ├── forum/               # 论坛模块
│   │   ├── index.js         # 论坛首页
│   │   ├── [id].js          # 帖子详情
│   │   └── new.js           # 发布帖子
│   ├── knowledge/           # 知识库模块
│   │   ├── materials/       # 学习资料
│   │   ├── tools/           # 工具库
│   │   └── topics/          # 专题系列
│   ├── messages/            # 站内信模块
│   │   ├── index.js         # 消息列表
│   │   ├── [id].js          # 消息详情
│   │   └── new.js           # 发送消息
│   └── profile/             # 个人中心
│       ├── edit.js          # 编辑资料
│       ├── likes-favorites.js# 点赞收藏
│       └── transactions.js  # 交易记录
│
├── docs/                     # 文档目录
├── public/                   # 静态资源
├── styles/                  # 样式文件
│   └── globals.css          # 全局样式
├── scripts/                 # 脚本工具
├── next.config.js           # Next.js 配置
├── tailwind.config.js       # Tailwind 配置
└── package.json             # 依赖配置
```

---

## 4. 核心模块详解

### 4.1 数据库客户端 (`lib/supabase/client.js`)

**职责**：初始化 Supabase 客户端，提供数据库连接能力。

**核心代码**：
```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: true,
    flowType: 'pkce',
  }
})

// 服务端客户端（用于后台操作）
export const createServerClient = () => {
  const serviceRoleKey = process.env.SUPABASE_SERVICE_ROLE_KEY
  return createClient(supabaseUrl, serviceRoleKey, {
    auth: { autoRefreshToken: false, persistSession: false }
  })
}
```

**环境变量**：
| 变量名 | 说明 |
|--------|------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 项目地址 |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 匿名密钥（客户端用） |
| `SUPABASE_SERVICE_ROLE_KEY` | 服务密钥（服务端用） |

---

### 4.2 用户认证 (`lib/auth/index.js`)

**职责**：封装用户注册、登录、登出、资料管理等认证相关功能。

**主要函数**：

| 函数名 | 参数 | 返回值 | 说明 |
|--------|------|--------|------|
| `signUp(email, password, name)` | 邮箱、密码、昵称 | User | 用户注册 |
| `signIn(email, password)` | 邮箱、密码 | User | 用户登录 |
| `signOut()` | - | void | 用户登出 |
| `getCurrentUser()` | - | User | 获取当前用户 |
| `getProfile(userId)` | 用户ID | Profile | 获取用户资料 |
| `getCurrentProfile()` | - | Profile | 获取当前用户资料 |
| `updateProfile(userId, updates)` | 用户ID、更新对象 | Profile | 更新用户资料 |
| `updatePassword(newPassword)` | 新密码 | User | 修改密码 |

**用户角色枚举**：
```javascript
export const USER_ROLES = {
  GUEST: 'guest',        // 访客
  MEMBER: 'member',      // 普通会员
  VIP: 'vip',            // VIP会员
  ADMIN: 'admin',        // 管理员
  SUPER_ADMIN: 'super_admin' // 超级管理员
}
```

---

### 4.3 权限管理 (`lib/auth/permissions.js`)

**职责**：提供基于角色的权限检查功能。

**权限级别定义**：
```javascript
export const ROLE_LEVELS = {
  guest: 0,
  member: 1,
  vip: 2,
  admin: 3,
  super_admin: 4
}
```

**核心函数**：

| 函数名 | 说明 |
|--------|------|
| `hasPermission(userRole, requiredRole)` | 检查是否有指定权限 |
| `isVIP(profile)` | 检查是否为VIP会员 |
| `canPostContent(profile)` | 检查是否可以发布内容 |
| `canJoinFreeEvent(profile)` | 检查是否可以参加免费活动 |
| `canAccessAdmin(profile)` | 检查是否可以访问后台 |
| `isSuperAdmin(profile)` | 检查是否为超级管理员 |
| `withAuth(Component, requiredRole)` | 高阶组件：页面权限保护 |
| `usePermission(profile, requiredRole)` | Hook：组件内权限检查 |

---

### 4.4 积分系统 (`lib/points.js`)

**职责**：管理用户积分的奖励、扣除、记录和排行榜。

**主要函数**：

| 函数名 | 说明 |
|--------|------|
| `awardPoints(userId, actionKey)` | 奖励积分 |
| `deductPoints(userId, points, reason, adminUserId)` | 扣除积分 |
| `getUserPointRecords(userId, limit)` | 获取用户积分记录 |
| `getLeaderboard(limit)` | 获取积分排行榜 |
| `getPointSettings()` | 获取所有积分设置 |
| `updatePointSetting(settingId, updates)` | 更新积分设置 |
| `createPointSetting(setting)` | 创建积分设置 |
| `deletePointSetting(settingId)` | 删除积分设置 |

**便捷方法**：
```javascript
awardPostPoints(userId)      // 发布帖子奖励
awardCasePoints(userId)       // 发布案例奖励
awardEventPoints(userId)      // 参加活动奖励
awardCommentPoints(userId)    // 发表评论奖励
awardFeaturedPostPoints(userId) // 精华帖奖励
```

---

### 4.5 站内信系统 (`lib/messages.js`)

**职责**：管理用户之间的私信和系统通知。

**主要函数**：

| 函数名 | 说明 |
|--------|------|
| `sendMessage(senderId, receiverId, title, content)` | 发送私信 |
| `sendSystemNotification(receiverId, title, content)` | 发送系统通知 |
| `getMessages(userId, options)` | 获取消息列表 |
| `getMessage(messageId, userId)` | 获取消息详情 |
| `markMessageAsRead(messageId, userId)` | 标记消息已读 |
| `markAllMessagesAsRead(userId)` | 标记所有消息已读 |
| `deleteMessage(messageId, userId)` | 删除消息 |
| `getUnreadMessageCount(userId)` | 获取未读消息数 |
| `searchUsers(query, currentUserId)` | 搜索用户 |

**便捷方法**：
```javascript
notifyFeaturedPost(userId, postTitle)    // 精华帖通知
notifyPointsChange(userId, points, reason) // 积分变动通知
notifyVIPExpiring(userId, days)           // VIP到期提醒
```

---

### 4.6 论坛功能 (`lib/forum.js`)

**职责**：管理帖子的点赞和收藏功能。

**主要函数**：

| 函数名 | 说明 |
|--------|------|
| `likePost(postId)` | 点赞帖子 |
| `unlikePost(postId)` | 取消点赞 |
| `favoritePost(postId)` | 收藏帖子 |
| `unfavoritePost(postId)` | 取消收藏 |
| `checkPostLiked(postId)` | 检查是否已点赞 |
| `checkPostFavorited(postId)` | 检查是否已收藏 |
| `getUserLikedPosts(userId)` | 获取用户点赞列表 |
| `getUserFavoritePosts(userId)` | 获取用户收藏列表 |

---

### 4.7 文件上传 (`lib/upload.js`)

**职责**：封装图片上传到 Supabase Storage 的功能。

**主要函数**：

| 函数名 | 参数 | 说明 |
|--------|------|------|
| `uploadImage(file, folder)` | 文件、文件夹 | 上传单张图片 |
| `uploadMultipleImages(files, folder, maxFiles)` | 文件列表 | 批量上传 |
| `deleteImage(url)` | 图片URL | 删除图片 |
| `compressImage(file, maxWidth, quality)` | 文件、压缩参数 | 图片压缩 |

**存储文件夹**：
- `avatars` - 用户头像
- `cases` - 案例图片
- `images` - 通用图片

---

### 4.8 本地数据 (`lib/data.js`)

**职责**：管理静态数据和案例详情。

**导出内容**：

| 导出项 | 说明 |
|--------|------|
| `defaultData` | 默认案例、成员、活动数据 |
| `caseDetails` | 案例详细信息 |
| `getData()` | 获取数据（支持 localStorage） |
| `saveData(data)` | 保存数据到 localStorage |
| `getCaseIds()` | 获取案例ID列表 |
| `getCaseDetail(id)` | 获取案例详情 |

---

## 5. 组件系统

### 5.1 Toast 通知组件 (`components/Toast.js`)

**功能**：全局通知提示组件。

**使用方法**：
```javascript
import { useToast, ToastProvider } from '../components/Toast'

// 在 _app.js 中使用
<ToastProvider>
  <Component {...pageProps} />
</ToastProvider>

// 在组件中使用
const toast = useToast()
toast.success('操作成功')
toast.error('操作失败')
toast.warning('警告')
toast.info('提示')
```

**样式类型**：
| 类型 | 颜色 | 用途 |
|------|------|------|
| success | 绿色 | 成功提示 |
| error | 红色 | 错误提示 |
| warning | 黄色 | 警告提示 |
| info | 蓝色 | 信息提示 |

---

### 5.2 分页组件 (`components/Pagination.js`)

**功能**：通用分页组件。

**Props**：
| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| total | number | - | 总数据量 |
| pageSize | number | 10 | 每页数量 |
| currentPage | number | 1 | 当前页码 |
| onPageChange | function | - | 页码变化回调 |

**使用方法**：
```javascript
<Pagination
  total={totalPosts}
  pageSize={20}
  currentPage={currentPage}
  onPageChange={setCurrentPage}
/>
```

---

### 5.3 案例发布弹窗 (`components/CasePublishModal.js`)

**功能**：发布实战案例的模态框组件。

**Props**：
| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| user | object | 是 | 当前用户 |
| profile | object | 是 | 用户资料 |
| onClose | function | 是 | 关闭回调 |
| onSuccess | function | 是 | 成功回调 |

**表单字段**：
- 案例图片（最多5张）
- 案例标题
- 分类（AI应用/产品实战/创业经验/技术开发/其他）
- 案例描述
- 作者
- 标签

---

### 5.4 成员发布弹窗 (`components/MemberPublishModal.js`)

**功能**：发布成员信息的模态框组件。

**表单字段**：
- 头像
- 姓名
- 角色/职业
- 技能标签
- 正在寻找

---

### 5.5 骨架屏组件 (`components/Skeleton.js`)

**功能**：加载过程中的占位动画组件。

**导出组件**：
| 组件名 | 用途 |
|--------|------|
| `ForumPostSkeleton` | 论坛帖子骨架屏 |
| `EventSkeleton` | 活动列表骨架屏 |

---

## 6. 页面路由

### 6.1 路由结构

| 路径 | 页面 | 说明 | 访问权限 |
|------|------|------|----------|
| `/` | 首页 | 社区概览 | 公开 |
| `/about` | 关于我们 | 社区介绍 | 公开 |
| `/login` | 登录页 | 用户登录 | 公开 |
| `/register` | 注册页 | 用户注册 | 公开 |
| `/forgot-password` | 忘记密码 | 密码重置 | 公开 |
| `/reset-password` | 重置密码 | 设置新密码 | 公开 |
| `/knowledge` | 知识库 | 学习资料/工具/专题 | 公开 |
| `/knowledge/materials` | 学习资料 | 知识库子页面 | 公开 |
| `/knowledge/tools` | 工具库 | 知识库子页面 | 公开 |
| `/knowledge/topics` | 专题系列 | VIP专属内容 | VIP |
| `/cases` | 案例列表 | 实战案例浏览 | 公开 |
| `/cases/[id]` | 案例详情 | 查看案例 | 公开 |
| `/cases/edit` | 编辑案例 | 修改案例 | 作者/管理员 |
| `/resources` | 资源对接 | 成员墙/需求广场 | 公开 |
| `/forum` | 论坛首页 | 帖子列表 | 公开 |
| `/forum/[id]` | 帖子详情 | 查看帖子 | 公开 |
| `/forum/new` | 发布帖子 | 创建新帖 | 会员+ |
| `/events` | 活动列表 | 线下活动 | 公开 |
| `/events/[id]/register` | 活动报名 | 报名参加 | 公开 |
| `/vip` | VIP会员 | 会员权益 | 公开 |
| `/profile` | 个人中心 | 用户主页 | 需登录 |
| `/profile/edit` | 编辑资料 | 修改个人信息 | 需登录 |
| `/profile/likes-favorites` | 点赞收藏 | 我的收藏 | 需登录 |
| `/profile/transactions` | 交易记录 | 收支明细 | 需登录 |
| `/profile/events` | 我的活动 | 参与的活动 | 需登录 |
| `/profile/password` | 修改密码 | 账户安全 | 需登录 |
| `/messages` | 站内信 | 消息列表 | 需登录 |
| `/messages/[id]` | 消息详情 | 查看消息 | 需登录 |
| `/messages/new` | 发私信 | 发送消息 | 需登录 |
| `/card` | 名片列表 | 成员名片 | 公开 |
| `/card/[id]` | 名片详情 | 查看名片 | 公开 |
| `/card/edit` | 编辑名片 | 修改名片 | 需登录 |
| `/search` | 搜索页 | 全站搜索 | 公开 |
| `/admin` | 后台管理 | 管理面板 | 管理员+ |
| `/admin/points` | 积分设置 | 积分规则管理 | 管理员+ |
| `/admin/knowledge` | 知识库管理 | 知识内容管理 | 管理员+ |
| `/403` | 无权限 | 权限不足提示 | 公开 |

---

### 6.2 页面层级

```
├── 公开页面
│   ├── 首页 (/)
│   ├── 关于 (/about)
│   ├── 认证 (/login, /register)
│   ├── 知识库 (/knowledge/*)
│   ├── 案例 (/cases/*)
│   ├── 资源 (/resources)
│   ├── 论坛 (/forum/*)
│   ├── 活动 (/events/*)
│   ├── VIP (/vip)
│   └── 搜索 (/search)
│
├── 需登录页面
│   ├── 个人中心 (/profile/*)
│   ├── 站内信 (/messages/*)
│   └── 名片 (/card/*)
│
└── 管理页面
    └── 后台 (/admin/*)
```

---

## 7. 数据库设计

### 7.1 数据表

#### profiles（用户资料表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键，关联 auth.users |
| email | VARCHAR(255) | 邮箱，唯一 |
| name | VARCHAR(100) | 昵称 |
| avatar | VARCHAR(500) | 头像URL |
| role | VARCHAR(20) | 角色：guest/member/vip/admin/super_admin |
| total_points | INTEGER | 总积分 |
| vip_expires_at | TIMESTAMP | VIP到期时间 |
| bio | TEXT | 个人简介 |
| company | VARCHAR(100) | 公司 |
| position | VARCHAR(100) | 职位 |
| skills | TEXT[] | 技能标签数组 |
| location | VARCHAR(100) | 所在地 |
| looking_for | TEXT | 正在寻找 |
| needs | TEXT | 需求 |
| can_provide | TEXT | 可以提供 |
| show_on_member_wall | BOOLEAN | 是否在成员墙显示 |
| show_on_needs | BOOLEAN | 是否在需求广场显示 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### posts（帖子表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| title | VARCHAR(255) | 标题 |
| content | TEXT | 内容 |
| category | VARCHAR(50) | 分类 |
| author_id | UUID | 作者ID |
| image_url | VARCHAR(500) | 图片 |
| views | INTEGER | 浏览量 |
| likes_count | INTEGER | 点赞数 |
| favorites_count | INTEGER | 收藏数 |
| comments_count | INTEGER | 评论数 |
| is_pinned | BOOLEAN | 是否置顶 |
| is_elite | BOOLEAN | 是否精华 |
| elite_at | TIMESTAMP | 设为精华时间 |
| elite_by | UUID | 设为精华的管理员 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### comments（评论表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| post_id | UUID | 帖子ID |
| author_id | UUID | 评论者ID |
| content | TEXT | 评论内容 |
| created_at | TIMESTAMP | 创建时间 |

#### events（活动表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| title | VARCHAR(255) | 标题 |
| description | TEXT | 描述 |
| location | VARCHAR(255) | 地点 |
| event_date | TIMESTAMP | 活动时间 |
| max_participants | INTEGER | 最大人数 |
| current_participants | INTEGER | 当前人数 |
| price_non_vip | DECIMAL | 非VIP价格 |
| image_url | VARCHAR(500) | 图片 |
| mini_program_link | VARCHAR(500) | 小程序链接 |
| status | VARCHAR(20) | 状态 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### cases（案例表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| title | VARCHAR(255) | 标题 |
| category | VARCHAR(50) | 分类 |
| description | TEXT | 描述 |
| author_id | UUID | 作者ID |
| author | VARCHAR(100) | 作者名 |
| tags | TEXT[] | 标签数组 |
| images | TEXT[] | 图片数组 |
| thumbnail | VARCHAR(500) | 缩略图 |
| overview | TEXT | 概述 |
| background | TEXT | 背景 |
| challenge | TEXT[] | 挑战 |
| solution | TEXT | 解决方案 |
| tech_stack | TEXT[] | 技术栈 |
| results | TEXT[] | 成果 |
| learnings | TEXT | 经验总结 |
| views | INTEGER | 浏览量 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### messages（站内信表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| sender_id | UUID | 发送者ID |
| receiver_id | UUID | 接收者ID |
| title | VARCHAR(255) | 标题 |
| content | TEXT | 内容 |
| is_read | BOOLEAN | 是否已读 |
| read_at | TIMESTAMP | 阅读时间 |
| is_system | BOOLEAN | 是否系统消息 |
| created_at | TIMESTAMP | 创建时间 |

#### point_records（积分记录表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| user_id | UUID | 用户ID |
| points | INTEGER | 积分（正负） |
| action_key | VARCHAR(50) | 操作键 |
| action_name | VARCHAR(100) | 操作名称 |
| description | TEXT | 描述 |
| admin_user_id | UUID | 管理员ID |
| created_at | TIMESTAMP | 创建时间 |

#### point_settings（积分设置表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| action_key | VARCHAR(50) | 操作键，唯一 |
| action_name | VARCHAR(100) | 操作名称 |
| points | INTEGER | 积分值 |
| description | TEXT | 描述 |
| is_active | BOOLEAN | 是否启用 |
| created_at | TIMESTAMP | 创建时间 |

#### knowledge_items（知识库表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| type | VARCHAR(50) | 类型：topic_series/learning_material/tool |
| title | VARCHAR(255) | 标题 |
| description | TEXT | 描述 |
| content | TEXT | 内容 |
| link | VARCHAR(500) | 链接 |
| is_vip_only | BOOLEAN | 是否VIP专属 |
| created_at | TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | 更新时间 |

#### post_likes（帖子点赞表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| post_id | UUID | 帖子ID |
| user_id | UUID | 用户ID |
| created_at | TIMESTAMP | 创建时间 |

#### post_favorites（帖子收藏表）

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| post_id | UUID | 帖子ID |
| user_id | UUID | 用户ID |
| created_at | TIMESTAMP | 创建时间 |

---

## 8. 权限系统

### 8.1 权限级别

```
guest (0) < member (1) < vip (2) < admin (3) < super_admin (4)
```

### 8.2 权限对照表

| 操作 | guest | member | vip | admin | super_admin |
|------|-------|--------|-----|-------|-------------|
| 浏览公开内容 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 登录/注册 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 发布帖子 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 发布案例 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 点赞/收藏 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 参加免费活动 | ❌ | ❌ | ✅ | ✅ | ✅ |
| 设为精华帖 | ❌ | ❌ | ❌ | ✅ | ✅ |
| 访问后台 | ❌ | ❌ | ❌ | ✅ | ✅ |
| 管理积分规则 | ❌ | ❌ | ❌ | ✅ | ✅ |
| 管理知识库 | ❌ | ❌ | ❌ | ✅ | ✅ |

### 8.3 权限检查示例

```javascript
import { hasPermission, isVIP, canAccessAdmin } from '../lib/auth/permissions'

// 检查是否有发帖权限
if (hasPermission(profile.role, 'member')) {
  // 可以发帖
}

// 检查是否为VIP
if (isVIP(profile)) {
  // VIP专属功能
}

// 检查是否管理员
if (canAccessAdmin(profile)) {
  // 访问后台
}
```

---

## 9. 环境配置

### 9.1 必需环境变量

创建 `.env.local` 文件：

```env
# Supabase 配置
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### 9.2 可选环境变量

```env
# 微信支付配置
WECHAT_PAY_APP_ID=
WECHAT_PAY_MCH_ID=
WECHAT_PAY_KEY=

# 飞书配置
FEISHU_APP_ID=
FEISHU_APP_SECRET=
```

---

## 10. 运行与部署

### 10.1 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 访问 http://localhost:3000
```

### 10.2 构建生产版本

```bash
# 构建
npm run build

# 启动生产服务器
npm run start
```

### 10.3 部署到 Vercel

1. Fork 或克隆项目到 GitHub
2. 登录 Vercel 并导入项目
3. 配置环境变量
4. 点击 Deploy

### 10.4 数据库初始化

在 Supabase SQL Editor 中执行初始化脚本：

```bash
# 按顺序执行以下文件
docs/init-database.sql           # 基础表结构
docs/init-points.sql              # 积分系统
docs/add-post-image-field.sql     # 添加图片字段
docs/add-messages-table.sql       # 站内信
docs/add-images-to-cases.sql      # 案例图片
```

---

## 附录

### A. 常用命令

```bash
npm run dev      # 开发服务器
npm run build    # 构建生产版本
npm run start    # 启动生产服务器
```

### B. 目录规范

- **组件目录**: `components/` - 可复用 UI 组件
- **业务逻辑**: `lib/` - 核心功能模块
- **页面文件**: `pages/` - Next.js 页面
- **静态资源**: `public/` - 图片、字体等

### C. 代码风格

- 使用 React Hooks (`useState`, `useEffect`)
- 使用 Tailwind CSS 进行样式编写
- 使用 async/await 处理异步操作
- 使用 JSDoc 注释关键函数

---

**文档版本**: 1.0.0  
**最后更新**: 2026-05-07  
**维护团队**: 第二曲线技术团队

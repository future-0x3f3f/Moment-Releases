# 恰逢此时（Moment）

<p align="center">
  <b>记录生活点滴，珍藏美好时光</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-4.3-blue" alt="Version">
  <img src="https://img.shields.io/badge/platform-Android%207.0%2B-green" alt="Platform">
  <img src="https://img.shields.io/badge/language-Java%208-orange" alt="Language">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License">
</p>

---

## 下载与安装

- [下载最新正式版 APK](https://github.com/future-0x3f3f/Moment-Releases/releases/latest)
- 当前正式版：`v4.3`
- 安装包使用正式证书签名，可在已有正式版上直接覆盖安装
- 从旧版升级到 `v4.3` 时需要手动安装一次；此后可继续使用应用内更新

> 本仓库仅用于公开发布安装包和版本说明，不包含应用源码。请只从本仓库的 Releases 页面下载安装包。

---

## 目录

1. [项目概述](#1-项目概述)
2. [核心功能](#2-核心功能)
3. [技术架构](#3-技术架构)
4. [模块设计](#4-模块设计)
5. [数据设计](#5-数据设计)
6. [关键设计决策](#6-关键设计决策)
7. [构建与运行](#7-构建与运行)
8. [项目结构](#8-项目结构)
9. [权限说明](#9-权限说明)
10. [已知局限与改进规划](#10-已知局限与改进规划)
11. [开发约定](#11-开发约定)
12. [版本历史](#12-版本历史)
13. [贡献指南](#13-贡献指南)
14. [许可证](#14-许可证)

---

## 1. 项目概述

### 1.1 项目定位

"恰逢此时"是一款面向个人用户的 **Android 本地生活记录应用**，以"日历为入口、记录为核心、图片为增强、中国传统历法为特色"，帮助用户按时间维度组织和管理日常生活中的片段与回忆。

### 1.2 应用场景

| 场景         | 说明                                       |
| ------------ | ------------------------------------------ |
| 日常记录     | 记录当天发生的事、心情、天气和所在位置     |
| 图片日记     | 通过拍照或从相册导入，以图片承载当日记忆   |
| 日期回顾     | 通过日历快速定位某天，查看当天的所有记录   |
| 文化信息参考 | 查看农历、节气、干支纪年、传统节日等       |
| 个性化定制   | 根据偏好调整主题模式、字体大小等视觉参数   |

### 1.3 基本指标

| 指标           | 值                     |
| -------------- | ---------------------- |
| 最低系统版本   | Android 7.0（API 24）  |
| 目标 SDK       | 34                     |
| 编译 SDK       | 34                     |
| 开发语言       | Java 8                 |
| UI 框架        | Android 原生 View 体系 |
| 最低 Gradle    | 8.13                   |
| 当前版本       | 4.3                    |

---

## 2. 核心功能

### 2.1 智能日历系统

- **月份浏览与快速跳转**：支持左右滑动切换月份，点击标题栏年份文字弹出月份快速选择器，允许选择任意年份和月份
- **农历与节气计算**：基于 `LunarCalendar` 工具类，覆盖 1900–2100 年农历数据，支持公历转农历、节气识别、干支纪年、生肖计算
- **法定节假日标记**：内置 2025–2027 年中国法定节假日数据，日历格自动显示"休"标识，同时支持调休工作日区分
- **传统节日展示**：支持春节、元宵、端午、中秋、重阳等传统农历节日自动匹配
- **日期详情面板**：长按日历格可查看该日的公历、农历、干支、节气、节假日和记录统计

### 2.2 时刻记录管理

- **多维信息输入**：每条记录支持标题、正文、心情（20 种可选）、天气（16 种可选）、地理位置
- **图片管理**：
  - 支持拍照和相册选择两种来源
  - 单条记录最多附带 3 张图片
  - 自动压缩（最大尺寸 1024px，JPEG 质量 80%）
  - EXIF 旋转矫正
  - 纯图片记录支持（无文字内容时自动标记为 `[图片记录]`）
- **记录操作**：支持查看详情、删除记录，删除时同步清理关联的图片文件

### 2.3 沉浸式图片浏览
- ViewPager2 多图滑动浏览，支持左右滑动切换图片
- 圆点指示器显示当前图片位置和总数
- 全屏图片展示，状态栏与导航栏透明
- 提供图片详情与更多操作入口
- 点击画面可切换 UI 显隐

### 2.4 数据备份与恢复
- **导出**：将所有时刻记录（JSON 格式）和关联图片打包到 `Documents/moment_backup/` 目录
- **导入**：从备份目录恢复全部数据，包含图片文件，自动清理旧数据
- 恢复前有确认对话框，防止误操作
- 备份与恢复流程可直接在设置面板中完成

### 2.5 个性化设置

| 设置项       | 说明                                     | 默认值   |
| ------------ | ---------------------------------------- | -------- |
| 主题模式     | 浅色 / 深色 / 跟随系统                   | 浅色     |
| 字体大小     | 小 / 中 / 大                              | 中       |
| 每日提醒     | 开启 / 关闭                              | 关闭     |
| 提醒时间     | 自定义提醒时刻                           | 20:00    |
| 重要时刻提醒 | 标记重要日期的提醒开关                   | 开启     |
| 定位服务     | 控制是否启用位置记录                     | 开启     |
| 自动备份     | 控制是否自动执行数据备份                 | 关闭     |
| 备份间隔     | 1 / 3 / 7 / 14 / 30 天                  | 7 天     |

### 2.6 时光长河历史记录

- **全屏历史列表**：从底部弹出的全屏对话框，展示所有历史记录
- **多种排序模式**：支持 5 种排序维度：
  - 时间最新优先 / 时间最早优先
  - 心情更好优先（积极情绪靠前）
  - 图片最多优先
  - 内容最短优先
- **一键切换排序**：通过 PopupMenu 快速切换排序方式

### 2.7 版本检查更新

- 通过公开的 `Moment-Releases` 仓库匿名检查新版本
- 版本号语义化比较，仅在有更新时提示
- 支持一键下载 APK 并自动安装
- 下载进度实时显示
- Android 8+ 适配安装未知应用权限引导
- 不携带 GitHub Token，避免凭据泄露和授权失效

### 2.8 设置动画优化

- 设置弹窗新增底部滑入滑出动画
- 交互更丝滑流畅

### 2.9 权限管理

- 运行时动态申请相机、存储、位置权限
- 永久拒绝后引导用户前往系统设置页手动开启
- Android 13+ 适配 `READ_MEDIA_IMAGES` 新存储权限

---

## 3. 技术架构

### 3.1 架构概览

```
┌─────────────────────────────────────────────────────┐
│                   Presentation Layer                 │
│  ┌───────────────┐  ┌────────────────────────────┐  │
│  │  MainActivity  │  │ ImmersiveImageActivity    │  │
│  │  (主界面)      │  │ (沉浸式图片预览)          │  │
│  └───────┬───────┘  └────────────────────────────┘  │
│          │ 13+ 自定义 Dialog（AlertDialog）          │
│          │  - 添加记录  - 心情/天气选择               │
│          │  - 月份选择  - 日期详情                    │
│          │  - 记录详情  - 设置面板                    │
│          │  - 图片选择  - 删除确认                    │
├──────────┼──────────────────────────────────────────┤
│          │            Service Layer                  │
│  ┌───────┴───────┐  ┌────────────┐  ┌────────────┐  │
│  │ CalendarService│  │ ImageUtils │  │SettingsMgr │  │
│  │ (日历服务)    │  │ (图片工具) │  │ (设置管理) │  │
│  └───────┬───────┘  └────────────┘  └────────────┘  │
├──────────┼──────────────────────────────────────────┤
│          │            Data Layer                     │
│  ┌───────┴───────┐  ┌────────────────────────────┐  │
│  │MomentRepository│  │   DatabaseHelper           │  │
│  │ (数据仓库)    │──│   (SQLiteOpenHelper)        │  │
│  └───────────────┘  └────────────────────────────┘  │
├─────────────────────────────────────────────────────┤
│                   Model Layer                        │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Moment  │  │ LunarCalendar│  │  HolidayData  │  │
│  │(Parcelable)│  │  (农历工具) │  │ (节假日数据)  │  │
│  └──────────┘  └──────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 3.2 技术栈

| 类别         | 技术选型                                    | 版本  |
| ------------ | ------------------------------------------- | ----- |
| 开发语言     | Java                                        | 8     |
| UI 框架      | Android 原生 View + ViewBinding             | —     |
| 图片加载     | Glide                                       | 4.16  |
| 本地存储     | SQLite（通过 SQLiteOpenHelper）             | —     |
| 配置存储     | SharedPreferences                           | —     |
| 构建工具     | Gradle                                      | 8.13  |
| Material Design | Google Material Components              | 1.10  |

### 3.3 数据流

```
用户操作
   │
   ▼
MainActivity（UI 层）
   │
   ├── 日历浏览 ──▶ CalendarService ──▶ LunarCalendar / HolidayData
   │
   ├── 添加记录 ──▶ Moment 对象组装
   │                    │
   │                    ▼
   │               MomentRepository（异步线程池）
   │                    │
   │                    ▼
   │               DatabaseHelper（SQLite 读写）
   │
   ├── 图片操作 ──▶ ImageUtils（压缩 / 旋转 / 文件 IO）
   │                    │
   │                    ▼
   │               外部存储 Pictures 目录
   │
   └── 设置变更 ──▶ SettingsManager（SharedPreferences）
```

---

## 4. 模块设计

### 4.1 核心类职责

| 类名                       | 职责                                     | 代码量 |
| -------------------------- | ---------------------------------------- | ------ |
| `MainActivity.java`        | 主界面入口，集成日历、记录管理、图片处理 | ~2500 行 |
| `Moment.java`              | 记录数据模型，实现 `Parcelable`          | ~130 行  |
| `MomentRepository.java`    | 数据仓库，封装异步数据库操作             | ~45 行   |
| `DatabaseHelper.java`      | SQLite 数据库操作封装                    | ~180 行  |
| `CalendarService.java`     | 日历网格生成、日期详情组装               | ~95 行   |
| `LunarCalendar.java`       | 农历计算核心，支持 1900–2100 年          | ~280 行  |
| `LunarFestivalData.java`   | 节日匹配与标签生成                       | ~95 行   |
| `HolidayData.java`         | 2025–2027 法定节假日硬编码数据           | ~70 行   |
| `ImageUtils.java`          | 图片压缩、旋转矫正、文件 IO              | ~240 行  |
| `SettingsManager.java`     | 设置单例，封装 SharedPreferences         | ~70 行   |
| `ImmersiveImageActivity.java` | 沉浸式全屏图片预览                    | ~120 行  |
| `MomentApp.java`           | Application 入口，全局初始化             | ~28 行   |
| `HistoryDialogHelper.java` | 历史记录全屏列表，排序切换与管理         | ~310 行  |
| `HistoryAdapter.java`      | 历史记录 RecyclerView 适配器             | ~80 行   |
| `UpdateManager.java`       | GitHub Releases 版本检查与 APK 下载安装  | ~310 行  |
| `UpdateInfo.java`          | 版本更新信息数据模型                     | ~60 行   |

### 4.2 主界面 Dialog 清单

| 方法名                          | 对应 Dialog         | 用途                       |
| ------------------------------- | ------------------- | -------------------------- |
| `showAddMomentDialog()`         | `dialog_add_moment` | 新增时刻记录               |
| `showMoodSelectionDialog()`     | `dialog_mood_selection` | 选择心情（20 种）        |
| `showWeatherSelectionDialog()`  | `dialog_weather_selection` | 选择天气（16 种）     |
| `showMonthPickerDialog()`       | `dialog_month_picker` | 年份/月份快速跳转         |
| `showDateDetailDialog()`        | `dialog_date_detail` | 日期详情（农历/干支/节气） |
| `showMomentDetailDialog()`      | `dialog_moment_detail` | 记录详情与删除             |
| `showSettingsDialog()`          | `dialog_settings`    | 应用设置面板               |
| `showImageSelectDialog()`       | `dialog_image_select` | 拍照/相册选择入口          |
| `showDeleteConfirmDialog()`     | 原生 AlertDialog      | 删除确认                   |
| `showFullImageDialog()`         | 启动 Activity         | 沉浸式图片预览             |
| `showHistoryDialog()`           | `dialog_history`      | 全屏历史记录列表与排序       |
| `showGoToSettingsDialog()`      | 原生 AlertDialog      | 引导用户前往系统设置       |
| `showNoCameraAppDialog()`       | 原生 AlertDialog      | 无相机应用时的备选方案     |

---

## 5. 数据设计

### 5.1 数据库结构

**数据库名称**：`moment.db`  
**当前版本**：`4`

**表名**：`moments`

| 字段名       | 类型     | 约束               | 说明                         |
| ------------ | -------- | ------------------ | ---------------------------- |
| `id`         | INTEGER  | PRIMARY KEY AUTOINCREMENT | 记录唯一标识           |
| `date`       | TEXT     | NOT NULL           | 记录日期，格式 `yyyy-MM-dd`  |
| `title`      | TEXT     | —                  | 记录标题                     |
| `content`    | TEXT     | —                  | 记录正文                     |
| `image_paths` | TEXT    | —                  | 图片路径 JSON 数组           |
| `location`   | TEXT     | —                  | 记录位置                     |
| `start_time` | TEXT     | —                  | 记录开始时间                 |
| `end_time`   | TEXT     | —                  | 记录结束时间（实际写入时间） |
| `mood`       | TEXT     | —                  | 心情标签                     |
| `weather`    | TEXT     | —                  | 天气标签                     |
| `is_private` | INTEGER  | DEFAULT 0          | 是否私密                     |

### 5.2 图片路径 JSON 格式

图片路径以 `JSONArray` 形式序列化存储在 `image_paths` 列中：

```json
["/storage/emulated/0/Android/data/com.example.moment/files/Pictures/MOMENT_20250629_120000.jpg"]
```

### 5.3 设置存储

使用 `SharedPreferences`（文件名：`moment_settings`），键值对应关系：

| Key                    | 类型    | 默认值  | 说明         |
| ---------------------- | ------- | ------- | ------------ |
| `theme_mode`           | Integer | 0       | 主题模式     |
| `font_size`            | Integer | 1       | 字体大小     |
| `daily_reminder`       | Boolean | false   | 每日提醒     |
| `reminder_time`        | String  | "20:00" | 提醒时间     |
| `important_reminder`   | Boolean | true    | 重要时刻提醒 |
| `location_service`     | Boolean | true    | 定位服务     |
| `auto_backup`          | Boolean | false   | 自动备份     |
| `backup_interval`      | Integer | 7       | 备份间隔(天) |

---

## 6. 关键设计决策

### 6.1 列表方案：LinearLayout 动态 addView

**背景**：本项目需要在 `NestedScrollView` 中嵌入记录列表。若使用 `ListView` 或 `RecyclerView`，两者均会产生滚动冲突。

**决策**：采用 `LinearLayout` + 代码动态 `addView()` 的方式，逐个添加 `item_moment.xml` 布局实例。

**影响**：
- 消除滚动嵌套冲突
- 无法复用 `RecyclerView` 的 ViewHolder 缓存机制
- 当单日记录数量极大时（> 50 条），可能存在性能瓶颈。当前业务场景下单日记录量极少超过 10 条，在可接受范围内

### 6.2 图片存储：JSON 字符串而非关联表

**背景**：每条记录最多 3 张图片，场景简单。

**决策**：将多图路径以 `JSONArray` 序列化存入 `image_paths` 的 TEXT 列，而非创建独立的关联表。

**影响**：
- 减少表数量和 JOIN 查询
- 无法在 SQL 层面对图片路径做独立查询
- 如果未来需要支持更多图片或图片级元数据（如拍摄时间、GPS），则建议迁移为关联表

### 6.3 异步数据库操作：单线程 ExecutorService

**背景**：SQLite 默认在主线程执行，长时间操作会阻塞 UI。

**决策**：使用 `Executors.newSingleThreadExecutor()` 将所有数据库操作移到后台线程，通过 `Handler.post()` 将结果回调到主线程。

**影响**：
- 防止 UI 卡顿
- 单线程模型保证 SQLite 写入的串行安全，无需额外同步
- 回调模式简单直观，无需引入 RxJava 或 Kotlin 协程

### 6.4 主题/字体生效时机：attachBaseContext

**背景**：Android 主题和字体缩放应在 View 创建前完成配置，否则会导致视觉闪烁。

**决策**：在 `MainActivity.attachBaseContext()` 阶段读取 `SettingsManager` 并应用 `Configuration.fontScale` 和 `AppCompatDelegate.setDefaultNightMode()`。

**影响**：
- 主题和字体在 Activity 布局 inflation 前生效，无闪烁
- 运行时变更需要 `recreate()` 或重启应用才能完全生效

### 6.5 定位策略：GPS 优先 + 网络降级

**背景**：不同设备和场景下，GPS 和网络定位的可用性不同。

**决策**：优先使用 GPS，不可用时降级到网络定位，两者均不可用时提示用户开启定位服务。地理编码（反查地址）失败时，降级显示经纬度坐标。

**影响**：
- 提升定位成功率
- 在室内或 GPS 信号弱的环境下仍有可用定位
- 减少"定位失败"场景

---

## 7. 构建与运行

### 7.1 环境要求

| 组件        | 最低版本 |
| ----------- | -------- |
| Android SDK | 24       |
| JDK         | 8+       |
| Gradle      | 8.13     |
| Android Studio | 任意版本（推荐最新稳定版） |

### 7.2 克隆项目

```bash
git clone https://github.com/future-0x3f3f/Moment.git
cd Moment
```

### 7.3 编译

```bash
# 编译 Debug APK
./gradlew assembleDebug

# 编译 Release APK
./gradlew assembleRelease
```

### 7.4 安装

普通用户请从公开发布页下载安装：

[前往最新版本](https://github.com/future-0x3f3f/Moment-Releases/releases/latest)

开发构建生成的 Debug APK 位于：

```
app/build/outputs/apk/debug/app-debug.apk
```

### 7.5 运行测试

```bash
# 运行单元测试
./gradlew test

# 运行 Android Instrumented 测试（需要连接设备或模拟器）
./gradlew connectedAndroidTest
```

---

## 8. 项目结构

```
moment/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/moment/
│   │       │   ├── MainActivity.java          # 主界面（~2500 行）
│   │       │   ├── ImmersiveImageActivity.java # 沉浸式图片预览
│   │       │   ├── Moment.java                # 记录数据模型（Parcelable）
│   │       │   ├── MomentRepository.java      # 数据仓库层
│   │       │   ├── DatabaseHelper.java        # SQLite 数据库操作
│   │       │   ├── HistoryDialogHelper.java   # 历史记录全屏列表与排序
│   │       │   ├── HistoryAdapter.java        # 历史记录适配器
│   │       │   ├── UpdateManager.java         # GitHub 版本更新管理
│   │       │   ├── UpdateInfo.java            # 版本更新数据模型
│   │       │   ├── CalendarService.java       # 日历服务
│   │       │   ├── LunarCalendar.java         # 农历计算（1900–2100）
│   │       │   ├── LunarFestivalData.java     # 节日匹配
│   │       │   ├── HolidayData.java           # 法定假日数据
│   │       │   ├── ImageUtils.java            # 图片压缩/旋转/文件操作
│   │       │   ├── SettingsManager.java       # 设置管理单例
│   │       │   ├── MomentApp.java             # Application 入口
│   │       │   └── CalendarAdapter.java       # 日历 GridView 适配器
│   │       ├── res/
│   │       │   ├── layout/                    # XML 布局文件
│   │       │   ├── drawable/                  # 图形资源
│   │       │   ├── values/                    # 字符串、颜色、样式
│   │       │   └── mipmap-xxxhdpi/            # 应用图标
│   │       └── AndroidManifest.xml            # 应用清单
│   └── build.gradle                           # 应用模块构建脚本
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties          # Gradle 版本配置
├── build.gradle                               # 项目级构建脚本
├── gradle.properties                          # Gradle 属性
├── settings.gradle                            # 项目设置
└── README.md                                  # 本文件
```

---

## 9. 权限说明

| 权限                                        | 用途               | 申请时机           |
| ------------------------------------------- | ------------------ | ------------------ |
| `android.permission.CAMERA`                 | 拍照功能           | 点击拍照时         |
| `android.permission.READ_EXTERNAL_STORAGE`  | Android 12 及以下访问相册 | 点击选择照片时 |
| `android.permission.READ_MEDIA_IMAGES`      | Android 13+ 访问相册 | 点击选择照片时    |
| `android.permission.ACCESS_FINE_LOCATION`   | 获取精确位置       | 点击定位时         |
| `android.permission.ACCESS_COARSE_LOCATION` | 获取粗略位置       | 与精确位置同时声明 |

**注意**：用户拒绝权限后仍可使用应用的核心功能（日历浏览、文字记录），仅涉及的操作会给出提示。

---

## 10. 已知局限与改进规划

### 10.1 当前局限

| 局限                                       | 影响                   | 优先级 |
| ------------------------------------------ | ---------------------- | ------ |
| `MainActivity.java` 代码量 ~2500 行，职责过多 | 维护困难，新功能添加风险高 | 高     |
| `onActivityResult` 使用已过时 API           | 未来版本兼容性风险     | 高     |
| 节假日数据硬编码仅覆盖 2025–2027 年          | 2028 年后无法正确显示   | 中     |
| 设置项部分需重启应用生效                     | 用户体验不够流畅       | 中     |
| `CalendarAdapter` 未独立为顶层类             | 逻辑耦合在 MainActivity | 低     |

### 10.2 改进规划

```
Phase 1 ─ 稳定性修复 ✅ 已完成
  ├── 修复位置字符串截取问题
  ├── 增强定位容错和降级策略
  ├── 统一 emoji 前缀处理
  └── 增加图片文件有效性检查

Phase 2 ─ 架构拆分 ✅ 已完成
  ├── 提取 PermissionHelper（权限管理）
  ├── 提取 LocationHelper（定位辅助）
  ├── 提取 MomentDialogFactory（对话框工厂）
  ├── 提取 CalendarDialogHelper（日历对话框）
  └── MainActivity 从 ~2560 行缩减至 ~2010 行

Phase 3 ─ 功能增强 ✅ 已完成
  ├── 主题/字体即时切换（设置面板关闭时 recreate）
  ├── 多图滑动浏览（ViewPager2 + 圆点指示器）
  ├── 日历标签样式优化（cell 高度 60dp、休标签 pill、圆点变大）
  ├── 备份/恢复落地（JSON 导出/导入 + 图片打包）
  └── README 企业级文档输出

Phase 4 ─ 稳定与体验优化 ✅ 已完成
  ├── 优化多次提醒授权问题
  ├── 图片浏览链路再优化
  ├── 更新更新日志与说明文档
  └── 推送至 GitHub ljt 分支

v2.0-elite ✨ 已完成
  ├── 时光长河排序多样化（5 种模式）
  ├── 接入 GitHub Releases 检查更新
  ├── 设置动画底部滑入滑出优化
  ├── 修复主题切换不彻底问题
  ├── 精简排序选项，去冗余
  └── 下架中英文切换功能
```

---

## 11. 开发约定

### 11.1 代码规范

- 类名使用 `UpperCamelCase`，方法名使用 `lowerCamelCase`
- 常量使用 `UPPER_SNAKE_CASE`
- 私有方法统一置于公开方法之后
- 每个方法不超过 80 行
- 所有注释和 Git 提交信息使用中文

### 11.2 Git 提交格式

```
<type>(<scope>): <subject>

<body>
```

**Type** 可选值：
- `feat` — 新功能
- `fix` — 缺陷修复
- `refactor` — 代码重构
- `style` — 代码格式（不影响功能）
- `docs` — 文档变更
- `chore` — 构建/工具变更
- `perf` — 性能优化

**示例**：
```
feat(lunar): 扩展农历模块，支持节气、传统节日与干支展示

- 新增 LunarFestivalData 类，统一管理节日匹配逻辑
- 扩展 LunarCalendar，支持月柱和日柱计算
- 日期详情对话框增加干支和节气信息展示
```

### 11.3 命名约定

| 类型       | 前缀/模式                   | 示例                     |
| ---------- | --------------------------- | ------------------------ |
| Activity   | 无特殊前缀                  | `MainActivity`           |
| 工具类     | `Utils` 后缀                | `ImageUtils`             |
| 数据管理   | `Manager` / `Repository`    | `SettingsManager`        |
| 数据模型   | 名词命名                    | `Moment`                 |
| 布局文件   | `activity_` / `dialog_` / `item_` | `dialog_add_moment` |
| 资源 ID    | `camelCase`                 | `tvMonthYear`            |

---

## 12. 版本历史

| 版本    | 日期       | 变更说明                                         |
| ------- | ---------- | ------------------------------------------------ |
| 1.0     | 2025–2026  | 初始版本，包含日历系统、时刻记录管理、图片管理     |
|         |            | 农历计算（1900–2100）、节假日（2025–2027）       |
|         |            | 主题切换、字体缩放、沉浸式图片预览、定位集成      |
| 1.1     | 2026-06    | **Phase 2 架构拆分**                              |
|         |            | 提取 PermissionHelper、LocationHelper              |
|         |            | 提取 MomentDialogFactory、CalendarDialogHelper     |
|         |            | MainActivity 从 ~2560 行缩减至 ~2010 行            |
| 1.2     | 2026-06    | **Phase 3 功能增强**                              |
|         |            | 主题/字体即时切换（关闭设置面板立即可生效）        |
|         |            | 多图滑动浏览（ViewPager2 + 圆点指示器）            |
|         |            | 日历标签样式优化（更大更清晰，视觉层次优化）        |
|         |            | 备份/恢复功能落地（JSON + 图片打包）              |
| 1.3     | 2026-06    | **Phase 4 稳定优化**                              |
|         |            | 优化多次提醒授权问题，减少重复弹窗与打断            |
|         |            | 图片浏览链路再优化，增加更多操作入口与稳定性        |
|         |            | 更新更新日志与说明文档，并同步推送到 ljt 分支      |
| 2.0-elite | 2026-07  | **v2.0 重磅升级**                                  |
|         |            | 时光长河排序多样化（5 种排序模式）                  |
|         |            | 接入 GitHub Releases 检查更新与 APK 自动安装       |
|         |            | 设置弹窗底部滑入滑出动画优化                        |
|         |            | 修复主题切换不彻底问题                              |
|         |            | 排序选项从 10 种精简至 5 种，去冗余                 |
|         |            | 下架中英文切换功能，精简设置项                      |
| 2.01    | 2026-07    | **v2.01 稳定版**                                    |
|         |            | 修复大图编辑闪退问题（ucrop 大尺寸 OOM）            |
|         |            | 历史记录图片列表新增缩略图预览                      |
|         |            | 优化位置与图片选择链路，提升稳定性                  |
| 2.02    | 2026-07    | **v2.02 增量更新**                                  |
|         |            | 版本号升级，内部稳定性改进                          |
| 2.03    | 2026-07    | **v2.03 静默自动更新**                              |
|         |            | 启动时后台静默检查 GitHub Releases 新版本           |
|         |            | 弹出自动/手动/退出更新选择窗口                      |
| 2.04    | 2026-07    | **v2.04 安全加固**                                  |
|         |            | keystore 密码迁移至 gradle.properties 注入          |
|         |            | 裁剪状态通过 onSaveInstanceState 持久化             |
|         |            | 所有 dialog.show() 添加 Activity 生命周期守卫       |
|         |            | 备份恢复添加 SQLite 事务保护，防止中途崩溃丢数据    |
| 3.01    | 2026-07    | **v3.01 稳定版**                                    |
|         |            | 修复时刻详情弹窗按钮重复显示的 UI 缺陷              |
|         |            | 版本号升级至 v3.01-稳定版                           |
| 4.0–4.2 | 2026-07    | 重构色彩体系并持续优化界面视觉与交互                 |
| 4.3     | 2026-07    | **公开更新源过渡版**                                 |
|         |            | 更新源迁移至公开 `Moment-Releases` 仓库              |
|         |            | 删除 GitHub Token 与私有 Release 下载链路            |
|         |            | 关闭系统数据备份、明文流量和旧外部存储兼容配置       |

---

## 13. 贡献指南

### 13.1 提交流程

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/<功能名称>`
3. 提交代码：`git commit -m 'feat(scope): <描述>'`
4. 推送到远程分支：`git push origin feature/<功能名称>`
5. 提交 Pull Request

### 13.2 代码审查要点

- 是否遵循现有代码风格和命名约定
- 是否有充分的异常处理和边缘情况考虑
- 是否引入了新的权限或依赖
- 是否包含必要的中文注释

---

## 14. 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

<p align="center">
  <b>恰逢此时，遇见美好</b>
</p>

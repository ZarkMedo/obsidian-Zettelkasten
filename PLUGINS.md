# 插件列表

本文件记录 obsidian-Zettelkasten 模板所使用的 Obsidian 插件。

## 核心插件

### 数据与查询

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Dataview](https://blacksmithgu.github.io/obsidian-dataview/) | 0.5.68 | 复杂数据视图，为数据爱好者提供强大的查询功能 |
| [DB Folder](https://rafaelgb.github.io/obsidian-db-folder/) | 3.5.1 | 文件夹数据库，可像操作数据库一样存储和检索数据 |

### 搜索

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Omnisearch](https://github.com/scambier/obsidian-omnisearch) | 1.26.1 | 智能搜索引擎，让搜索变得简单高效 |
| [Tag Wrangler](https://github.com/pjeby/tag-wrangler) | 0.6.4 | 标签管理器，可重命名、合并、切换和搜索标签 |

### 版本同步

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Git](https://github.com/Vinzent03/obsidian-git) | 2.33.0 | Git 版本控制集成，支持自动备份 |
| [Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) | 0.24.26 | 自托管实时同步，跨设备即时同步笔记 |
| [Remotely Save](https://remotelysave.com) | 0.5.25 | 云端同步，支持多种云服务 |

### 笔记增强

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Better Word Count](https://lukeleppan.com) | 0.10.1 | 统计选中文字的字数 |
| [Tracker](https://github.com/pyrochlore/obsidian-tracker) | 1.16.0 | 数据追踪器，跟踪笔记中的数值和出现次数 |
| [Advanced Tables](https://github.com/tgrosinger/obsidian-table-editor) | 0.22.1 | 增强表格功能，支持表格导航、格式化和公式 |
| [AnyBlock](https://github.com/any-block/any-block) | 3.3.2 | 灵活的块创建工具，支持列表转表格等功能 |

### 可视化

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Mind Map](https://github.com/denolehov/obsidian-mind-map) | 1.1.0 | 思维导图，将笔记预览为 Markmap 思维导图 |
| [Mindmap NextGen](https://github.com/obsidianmd/obsidian-mindmap-nextgen) | 1.14.1 | 新一代思维导图，将 Markdown 视图为思维导图 |
| [Iconize](https://florianwoelki.com) | 2.14.7 | 为文件、文件夹和文本添加图标 |

### 计划与时间管理

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Day Planner](https://github.com/ivan-lednev/obsidian-day-planner) | 0.28.0 | 日程规划器，提供简洁 UI 和易读语法的每日计划 |

### 媒体

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Media Extended](https://github.com/AidenLx/obsidian-media-extended) | 3.2.6 | 媒体增强，支持视频/音频播放增强 |

### 语言学习

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Language Learner](https://github.com/the-tree/obsidian-language-learner) | 0.2.7 | 语言学习插件，阅读、查词、复习、使用、统计合一 |

### AI 辅助

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Smart Composer](https://github.com/glowingjade/smart-composer) | 1.2.5 | AI 写作辅助，提供笔记上下文聊天和一键编辑 |

### 开发工具

| 插件名称 | 版本 | 描述 |
|---------|------|------|
| [Terminal](https://github.com/polyipseity/obsidian-terminal) | 3.20.0 | 集成终端、Shell |

---

## 插件使用建议

### 日常笔记

- **Dataview**: 用于创建索引和统计页面，如 `= [[6-Full Notes]]` 的文件列表
- **Tag Wrangler**: 管理 @3-Tags/ 目录下的标签文件

### 数据管理

- **DB Folder**: 创建结构化数据库，如阅读清单、项目进度等
- **Advanced Tables**: 手动创建和维护表格

### 搜索

- **Omnisearch**: 全局快速搜索
- **Tag Wrangler**: 搜索特定标签的所有引用

### 可视化

- **Mind Map / Mindmap NextGen**: 将笔记结构可视化为思维导图
- **Iconize**: 为重要文件夹添加图标便于识别

### 时间管理

- **Day Planner**: 每日任务规划和时间块管理
- **Tracker**: 追踪习惯完成情况、阅读进度等

### 版本控制

- **Git**: 本地版本控制，自动备份
- **Remotely Save**: 同步到云端（S3、Dropbox、WebDAV等）
- **LiveSync**: 设备间实时同步

---

## 注意事项

1. 新增或删除插件后，请更新本文件
2. 插件配置存储在 `.obsidian/plugins/` 目录
3. 部分插件需要额外配置，请参考各插件官方文档

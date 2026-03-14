# obsidian-Zettelkasten 知识库

## 项目背景

利用 Obsidian 软件的 [Zettelkasten](https://zettelkasten.de/) 笔记策略，构建个人知识管理系统，实现学习沉淀与知识输出。

## 技术栈

- Obsidian
- Markdown

## 文件树

详见 [FOLDER_STRUCTURE.md](FOLDER_STRUCTURE.md)

| 目录 | 说明 |
|------|------|
| 1-Rough Notes | 临时笔记，捕捉初始想法 |
| 2-Source Material | 原始素材（博客、音频、书籍） |
| 3-Tags | 标签索引，建立知识关联 |
| 4-Indexes | 内容索引 (MOC)，主题导航 |
| 5-Templates | 笔记模板 |
| 6-Full Notes | 永久笔记（原子笔记） |
| 998-Resource | 资源文件（图片、PDF） |
| 999-Read Me | 说明文档 |

---

# Zettelkasten 规范

## 核心原则

### 1. 原子化原则 (Atomicity)

每张卡片只记录一个观点或概念。如果一个主题可以拆分为两个独立的部分，就应该分成两张卡片。

**好处**：方便在不同的上下文中进行引用和链接。

### 2. 自主性原则 (Autonomy)

每张卡片都应该是自洽的。即使脱离了原有的书籍或项目背景，别人（或者一年后的你）也能读懂这张卡片在说什么。

**规范**：使用完整的句子，而不是破碎的关键词。

### 3. 始终建立链接 (Always Link)

一张孤立的卡片在 Zettelkasten 中是没有价值的。每当你添加新笔记时，必须思考：

- 它支持、反驳还是补充了已有的哪张卡片？
- 在 @6-Full Notes/ 目录中，它与哪些原子笔记有逻辑关联？

### 4. 维护索引与标签 (Index & Tags)

- **目录索引**：在 @4-Indexes/ 中维护主题索引，作为进入复杂知识网络的入口。
- **标签规范**：使用双括号引用形式（如 [[Vibe Coding]]），并将这些标签文件统一存放在 @3-Tags/ 目录下，确保标签本身也是可以被检索和描述的节点。

---

## 目录架构

所有文件必须存放在以下指定的顶级目录中：

| 目录 | 用途 |
|------|------|
| @1-Rough Notes/ | 临时笔记，捕捉初始想法、灵感、待处理的内容 |
| @2-Source Material/ | 存放原始物料：博客文章、搜索结果、网页剪藏、对话记录等 |
| @3-Tags/ | 存放标签文件，每个标签作为独立的 .md 文件 |
| @4-Indexes/ | 存放索引、MOC 文件，串联不同主题 |
| @6-Full Notes/ | 存放原子笔记，一事一议，高度简洁独立 |
| @998-Resource/ | 存放静态资源：图片、PDF、录音等 |

---

## 核心操作准则

### A. 临时笔记准则 (@1-Rough Notes/)

- 用于捕捉初始想法、灵感、待处理的内容
- 定期整理，将有价值的内容迁移到 @6-Full Notes/
- 保持简洁快速，不要过度思考格式

### B. 原子笔记准则 (@6-Full Notes/)

- 遵循"一事一议"原则，不写长篇大论
- 标题应具有描述性（例如：`Vibe Coding 的定义.md`）
- 内部链接使用双方括号语法：`[[文件名]]`

### C. 标签与引用规范 (@3-Tags/)

- **禁止**直接使用 `#tag` 字符串
- **必须**使用文件引用的方式打标签，格式为：`[[标签名]]`
- **强制要求**：如果在笔记中引用了某个标签（如 [[Vibe Coding]]），必须同时在 @3-Tags/ 目录下确保存在对应的 `Vibe Coding.md` 文件

### D. 资源引用规范 (@998-Resource/)

- 所有图片或附件必须存放在此目录下
- 引用格式：`![[文件名]]` 或 `[描述](@998-Resource/文件名)`

### E. 索引维护 (@4-Indexes/)

- 定期更新或创建索引文件
- 通过 `[[笔记标题]]` 的列表形式组织相关主题的原子笔记

---

## 禁止事项

### 1. 禁止建立"收藏夹"

不要把 @2-Source Material/ 里的原始素材直接当成你的知识。仅仅搬运博客或搜索结果而不进行原子化处理，只会导致"知识淤积"。

### 2. 禁止过度分类

避免使用层级过深的文件夹结构。Zettelkasten 依赖的是链接（Links）而不是分类（Categories）。过细的分类会限制知识之间的交叉碰撞。

### 3. 禁止使用含义模糊的标签

不要使用类似 `#学习`、`#重要` 这种过于笼统的标签。

- **错误示例**：`#AI`
- **正确示例**：`[[大语言模型微调技术]]`

标签应当具有具体的指向性。

### 4. 禁止为了链接而链接

链接必须有意义。在创建链接时，最好简要说明为什么要链接到那张卡片。

例如："此观点反驳了 [[A 理论]] 中的前提"

### 5. 禁止完美主义

原子笔记不需要字迹工整或辞藻华丽。它的目的是记录思维火花。如果因为追求格式完美而不敢下笔，就违背了笔记法促进思考的初衷。

### 6. 禁止写臃肿的文档

### 7. 禁止文件重名

每个 .md 文件全局唯一，请在命名时确保唯一性。

---

## 操作流程示例

**用户请求**："整理关于 Vibe Coding 的搜索内容。"

**AI 响应步骤**：

1. 将原始搜索结果存入 `@2-Source Material/Vibe_Coding_Search_Raw.md`
2. 提取原子概念，在 `@6-Full Notes/` 创建 `什么是 Vibe Coding.md`
3. 在该笔记底部添加 `[[Vibe Coding]]` 引用
4. 在 `@3-Tags/` 下创建或更新 `Vibe Coding.md`
5. 在 `@4-Indexes/` 的编程技术索引中添加该笔记链接

请在后续的所有操作中严格执行此规范。

---

## 插件使用规范

请参考 [PLUGINS.md](PLUGINS.md) 了解已安装插件的详细信息。

### 1. 灵活使用已安装的插件

在写入笔记时，根据需要使用已安装的插件增强功能：

- 使用 Dataview 创建索引
- 使用 Tracker 追踪数据
- 使用 Mind Map 可视化结构
- 使用 Omnisearch 进行全局搜索

### 2. 插件文档维护

- 新增插件后，需在 PLUGINS.md 中添加插件信息
- 删除插件后，需在 PLUGINS.md 中移除对应条目
- 更新插件版本后，需同步更新 PLUGINS.md 中的版本号

### 3. 常用插件场景

| 场景 | 插件 |
|------|------|
| 搜索 | Omnisearch |
| 标签管理 | Tag Wrangler |
| 数据索引 | Dataview |
| 表格 | Advanced Tables、AnyBlock |
| 可视化 | Mind Map、Mindmap NextGen |
| 版本控制 | Git、Remotely Save |

---

## Git 远程仓库配置

### 首次初始化（推送到新仓库）

```bash
# 进入项目目录
cd /path/to/obsidian-Zettelkasten

# 初始化 Git（如果尚未初始化）
git init

# 添加远程仓库地址
git remote add origin git@github.com:ZarkMedo/obsidian-Zettelkasten.git

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: 初始化 Zettelkasten 知识库模板"

# 推送到远程仓库
git push -u origin main
```

### 修改远程仓库地址

如果需要将本地仓库连接到其他远程仓库：

```bash
# 查看当前远程仓库
git remote -v

# 修改远程仓库地址
git remote set-url origin git@github.com:ZarkMedo/obsidian-Zettelkasten.git

# 或者删除后重新添加
git remote remove origin
git remote add origin git@github.com:ZarkMedo/obsidian-Zettelkasten.git

# 推送到新仓库
git push -u origin main
```

### 常用 Git 命令

| 命令 | 说明 |
|------|------|
| `git status` | 查看当前状态 |
| `git add .` | 添加所有修改 |
| `git commit -m "信息"` | 提交修改 |
| `git push` | 推送到远程 |
| `git pull` | 拉取远程更新 |
| `git remote -v` | 查看远程仓库地址 |

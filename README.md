# obsidian-Zettelkasten 知识库模板

基于 Zettelkasten 方法的 Obsidian 知识管理模板，帮助你构建个人知识管理系统。

## 快速开始

### 1. 克隆或下载模板

```bash
# 克隆到本地
git clone <你的仓库地址> obsidian-knowledge-base

# 进入目录
cd obsidian-knowledge-base

# 初始化 git（如果需要）
git init
```

### 2. 在 Obsidian 中打开

1. 打开 Obsidian 软件
2. 点击 "打开文件夹" (Open folder)
3. 选择刚克隆的 `obsidian-Zettelkasten` 文件夹

### 3. 开始使用

- 使用 `Ctrl+N` (Mac: `Cmd+N`) 创建新笔记
- 使用模板快捷键插入模板（在设置中配置）

## 目录结构

```
obsidian-Zettelkasten/
├── 1-Rough Notes/         # 临时笔记 - 捕捉初始想法
│   ├── 1-Jobs/           # 工作相关
│   ├── 2-Investing/      # 投资相关
│   └── 3-Other/          # 其他
├── 2-Source Material/    # 原始素材
│   ├── 1-Blog/           # 博客文章
│   ├── 2-Audio/          # 音频资料
│   └── 3-Books/          # 书籍笔记
├── 3-Tags/               # 标签索引
├── 4-Indexes/            # 内容索引 (MOC)
├── 5-Templates/          # 笔记模板
│   └── daily-note-template.md
├── 6-Full Notes/         # 永久笔记（原子笔记）
├── 998-Resource/         # 资源文件（图片、PDF等）
├── 999-Read Me/          # 说明文档
├── Excalidraw/           # 图表
├── .gitignore            # Git 忽略配置
├── CLAUDE.md             # Claude AI 指令
└── README.md             # 本文件
```

## 模板使用

### 日记模板

位置：`5-Templates/daily-note-template.md`

在 Obsidian 中配置模板快捷键：
1. 设置 → 核心插件 → 模板
2. 设置模板文件夹路径为 `5-Templates`
3. 配置快捷键（如 `Alt+D`）

### 常用命令

- 插入模板：`Ctrl+P` → 输入 "Insert template"
- 快速切换：`Ctrl+O`
- 反向链接：`Ctrl+Shift+O`

## Git 使用

### 首次初始化（推送到新仓库）

```bash
# 进入项目目录
cd obsidian-Zettelkasten

# 初始化 Git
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

# 方法一：修改远程仓库地址
git remote set-url origin git@github.com:ZarkMedo/obsidian-Zettelkasten.git

# 方法二：删除后重新添加
git remote remove origin
git remote add origin git@github.com:ZarkMedo/obsidian-Zettelkasten.git

# 推送到新仓库
git push -u origin main
```

### 日常提交

```bash
git add .
git commit -m "Update: 添加今日笔记"
git push
```

## 核心原则

1. **原子化笔记** - 每篇笔记只包含一个核心概念
2. **链接一切** - 使用 `[[笔记名称]]` 建立知识连接
3. **定期整理** - 将临时笔记转化为永久笔记
4. **维护索引** - 保持 4-Indexes 目录的更新

## 更多信息

- 详细规范见 [CLAUDE.md](CLAUDE.md)
- 目录结构可视化见 [Excalidraw](Excalidraw/)

---

*祝你的知识管理之旅愉快！*

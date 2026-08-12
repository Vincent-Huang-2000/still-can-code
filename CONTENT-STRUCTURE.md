# 内容结构与规范

本文档定义本仓库的目录组织、文件命名与内容形态约定，是贡献者新增、翻译、重组内容时遵循的唯一规范。

## 设计原则

1. **代码只有一份，叙述才双语。** 可执行代码与语言无关，不随语言复制；只有笔记正文需要双语。
2. **双语按需，不强制成对。** 先写的文章只有中文版，翻译完成后才在旁出现英文版。
3. **结构轻量，不强制层级。** 模块内自由划分主题，主题可嵌套；代码默认内嵌在 markdown 中，只有大练习才建独立目录。
4. **模块 README 是唯一阅读路径。** 无论目录多深，读者始终通过模块 README 按推荐顺序浏览。

## 目录结构

```text
still-can-code/
├── README.md                  # 项目入口
├── CONTENT-STRUCTURE.md       # 本文档
├── CONTRIBUTING.md            # 贡献指南
├── LICENSE                    # CC BY-SA 4.0（内容）
├── LICENSE-CODE               # MIT（代码）
├── assets/                    # 跨模块共享的插图、示意图源文件
│
├── 01-language-and-code/      # 模块
│   ├── README.md              # 模块导读 + 文章索引
│   ├── variables/             # 主题
│   │   ├── 01-what-is-a-variable.zh.md
│   │   ├── 02-scope-and-lifetime.zh.md
│   │   ├── 03-mutation-and-aliasing.en.md   # 已翻译的文章才出现 .en
│   │   └── exercises/         # 大练习（可选，见下）
│   │       └── memory-game/
│   ├── functions/
│   │   ├── 01-call-and-return.zh.md
│   │   └── closures/          # 子主题：允许嵌套
│   │       ├── 01-closure-basics.zh.md
│   │       └── 02-closures-in-loops.zh.md
│   └── ...
│
├── 02-data-and-memory/        # 数据与内存
├── 03-program-execution/      # 程序执行
├── 04-operating-system/       # 操作系统
├── 05-network-and-database/   # 网络与数据库
├── 06-software-engineering/   # 软件工程
├── 07-debugging-and-testing/  # 调试与测试
└── 08-ai-era-programming/     # AI 时代的编程能力
```

## 命名规则

| 层级 | 命名 | 示例 | 说明 |
| --- | --- | --- | --- |
| 模块 | `NN-english-slug/` | `01-language-and-code/` | 数字前缀表达整体学习顺序，固定后不重排 |
| 主题 | `english-slug/` | `variables/` | 自由划分、可嵌套，不加数字；文章多时可加 `README.md` 做索引 |
| 文章 | `NN-slug.zh.md` / `NN-slug.en.md` | `01-what-is-a-variable.zh.md` | 序号表达所属目录内的阅读顺序，独立编号 |
| 大练习 | `exercises/<slug>/` | `exercises/memory-game/` | 仅多文件、需独立运行环境或跨文章复用时出现 |

所有目录名、文件名使用英文 slug（小写、连字符），保证跨语言贡献者可维护、URL 与工具链友好。中文只出现在 README 与文章标题中。

## 双语约定

- 语言后缀唯一标识语言：`.zh.md` 与 `.en.md`。先写的文章是 `xxx.zh.md`，翻译完成后在旁新增 `xxx.en.md`，未翻译的文章只有一份。
- 文件名不因翻译状态而改变，链接保持稳定。
- 同一篇文章的两个语言版本 slug 必须一致，且放在同一主题目录下。
- 代码、练习文件不随语言复制——只有笔记正文双语。

## 代码与练习

- **代码内嵌为主。** 示例、小实验直接写在 markdown 代码块中，并标注运行方式（如 `node lab.mjs`）。
- **大练习才建目录。** 多文件项目、需要独立运行环境或跨文章复用的代码，放入 `exercises/<slug>/`，目录内自带说明，可独立运行。
- 手写练习的题目与参考答案放在同一篇文章内（答案置于文末），避免跨文件跳转。
- 如确有代码需要跨文章复用，按需放在主题或模块级的 `shared/` 目录中，不预先创建。

## 模块 README 的职责

每个模块根目录的 `README.md` 承担目录职责，必须包含：

- 本模块的学习顺序与前置要求；
- 文章索引：按推荐顺序列出链接，中英文版本分列（未翻译的文章只列中文）；
- 本模块内的主题划分说明（如有）。

新增、翻译文章后，必须同步更新所属模块的 `README.md`。

## 新增一篇文章的最小流程

1. 在目标主题目录创建 `NN-slug.zh.md`，按既有顺序编号；
2. 在模块 `README.md` 索引中加一行链接；
3. 需要翻译时，新增 `xxx.en.md` 并在索引中补充英文链接。

## 内容形态落位

| 形态 | 落位 |
| --- | --- |
| 短篇笔记 | 文章 markdown |
| 手写练习 | 文章内嵌（题目 + 文末答案）；大型练习进 `exercises/` |
| 运行实验 | 文章内嵌代码块；大型实验进 `exercises/` |
| 源码追踪 | 笔记的一种写作形态，在文章内实现，不单独建目录 |

---
name: workflow-as-skill
description: 将工作流项目构建为独立工具 + Claude Code Skill 的模式与方法。关键词：skill、工作流、workflow、混合架构、lib模式、install script
---

# Workflow as Skill — 混合架构模式

## 概述

当你开发一个工作流工具（如海报编辑器、自动化脚本、代码生成器等），你面临一个两难：

- 它本身是一个**可独立运行的项目**，有代码、有 UI、有依赖
- 你又想把它**包装成 Claude Code Skill**，方便复用和分享

这两个目标天然冲突。本 skill 提供一套成熟的 **lib/ 模式**来解决这个矛盾：**一套源文件，同时服务两个身份**。

## 核心原则

```
单一源文件目录 + 路由/脚本映射 = 既是独立项目又是 Skill
```

## 目录结构标准

```
你的项目/
├── .claude/
│   └── skills/
│       └── your-skill-name/
│           ├── SKILL.md              ← Skill 定义（本文件）
│           ├── lib/                   ← ★ 唯一源文件目录
│           │   ├── editor.html        ←   核心代码
│           │   ├── server.mjs         ←   后端服务
│           │   ├── templates/         ←   模板文件
│           │   └── ...
│           ├── scripts/               ← 安装、部署等脚本
│           │   └── install.mjs
│           └── references/            ← 参考文档
│               └── hybrid-pattern.md
├── assets/                            ← 素材（由 install script 创建）
├── configs/                           ← 配置（由 install script 创建）
├── output/                            ← 输出（由 install script 创建）
├── 点我启动服务.command               ← ★ 由 install script 生成
└── README.md                          ← ★ 由 install script 复制（同时也是 GitHub 首页）
```

### 关键规则

| 规则 | 说明 |
|------|------|
| **lib/ 是唯一源** | 所有可执行代码只在 `lib/` 中维护，根目录不直接放代码文件 |
| **install script 生成入口** | `.command`、根目录 `README.md` 等由 `scripts/install.mjs` 生成或复制 |
| **服务端路由映射** | 如果项目包含 Web 服务，通过 HTTP 路由把 `/` 映射到 `lib/` 下的资源 |
| **路径解析 hack** | 服务端代码通过上溯 N 级目录找到项目根目录（如 `resolve(libDir, "..", "..", "..", "..")`） |

## 路径解析模式

这是 lib/ 模式最关键的技巧。代码在 `lib/` 深处运行，但需要引用项目根目录的资源：

```js
// serve.mjs — 位于 .claude/skills/name/lib/serve.mjs
import { fileURLToPath } from "url";
import { resolve } from "path";

const LIB_DIR = dirname(fileURLToPath(import.meta.url));
// 上溯到项目根目录：lib/ → skills/ → .claude/ → 项目根
const ROOT = resolve(LIB_DIR, "..", "..", "..", "..");
```

**上溯级数对照**：
| lib/ 路径 | 上溯级数 |
|-----------|---------|
| `.claude/skills/name/lib/` | 4 级 |
| `.claude/skills/name/lib/sub/` | 5 级 |

### 静态服务路由模式

如果项目有 Web 界面，用户访问 `http://localhost/` 时应自动展示 lib/ 中的页面：

```js
// 静态文件服务中的路由映射
if (cleanPath === "/" || cleanPath === "/editor.html") {
  cleanPath = "/.claude/skills/your-skill/lib/editor.html";
}
```

这样用户看到的是根目录 URL，实际服务的是 lib/ 中的源文件。

## Install Script 模式

新用户安装 skill 后需要跑一次 install script，生成根目录的"入口文件"：

```js
// scripts/install.mjs 的核心职责
// 1. 复制 lib/ 中的核心文件（如有必要）
// 2. 生成 .command / .bat 启动脚本
// 3. 复制 README.md（同时也是 GitHub 首页）
// 4. 创建素材/配置/输出目录
// 5. 生成 _manifest.json 等初始索引文件
```

**设计原则**：install 生成的文件应该足够少，且生成逻辑足够简单。`.command` 文件甚至可以直接用 `writeFile` 生成内联内容，避免额外文件同步问题。

## 与其他模式对比

| 方面 | symlink 模式 | lib/ 模式（推荐） | 纯复制模式 |
|------|-------------|-----------------|-----------|
| 源文件唯一性 | ✅ symlink 指向 lib/ | ✅ lib/ 唯一 | ❌ 多份副本 |
| git clone 后可用 | ❌ symlink 可能断 | ✅ 全真实文件 | ✅ 全真实文件 |
| 开发体验 | ✅ 编辑根目录=编辑 lib/ | ✅ 编辑 lib/ 即可 | ❌ 需手动同步 |
| 根目录整洁度 | ❌ 有 symlink 文件 | ✅ 极简入口文件 | ❌ 有真实文件 |
| 理解成本 | 中（symlink 概念） | 低 | 低 |

## 如何同步到 GitHub

```
项目根目录（含 .claude/skills/）→ 整个推送到 GitHub
├── GitHub 上显示为项目主页
├── README.md 作为项目说明（由 install script 复制）
├── .claude/skills/ 作为 Skill 定义
└── 用户 clone 后跑 install script 即可开始使用
```

不需要拆分仓库，不需要 submodule。整个项目是一个 git repo，同时承载项目代码和 skill 定义。

## How To Respond

- "我想新建一个工作流" / "我想创建一个可复用的 skill" → 询问工作流的具体功能 → 提供 lib/ 模式的目录结构和关键代码模板
- "这个模式怎么处理路径问题" → 解释路径上溯 hack 和静态路由映射
- "install script 要做什么" → 列出 install script 的核心职责
- "如何用 GitHub 管理" → 解释单仓库双身份策略
- 用户需要具体例子 → 参考 `poster-workflow` 的代码结构

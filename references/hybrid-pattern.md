# 混合架构模式：项目 × Skill 双身份

## 问题

Claude Code Skill 的标准结构是 `.claude/skills/<name>/SKILL.md`，只包含提示词和少量脚本。但很多工作流工具（如海报编辑器）本身是有代码、有 UI、有依赖的**可独立运行项目**。

当你想把这样一个项目同时变成 Skill 时，会遇到三个矛盾：

1. **文件组织矛盾**：项目代码放根目录还是 `.claude/skills/` 下？
2. **维护矛盾**：如果两边都有文件，改代码时怎么保证同步？
3. **分发矛盾**：GitHub 仓库是项目首页还是 Skill 首页？

## 方案：lib/ 模式

### 核心理念

**一套源文件，两个身份。** 所有可执行代码放在 `.claude/skills/<name>/lib/` 中，项目根目录只放"入口文件"（由 install script 生成）。服务端通过路由映射和路径 hack 让用户无感知。

### 目录结构

```
project-root/
│
├── .claude/
│   └── skills/
│       └── workflow-name/            ← Skill 文件夹
│           ├── SKILL.md              ← Skill 定义（YAML 前置元数据 + 提示词）
│           ├── lib/                   ← ★ 唯一源文件目录
│           │   ├── core.html          ←   核心 UI（单页编辑器等）
│           │   ├── serve.mjs          ←   后端服务
│           │   ├── templates/         ←   模板文件
│           │   └── utils/             ←   工具模块
│           ├── scripts/               ← 辅助脚本
│           │   └── install.mjs        ←   安装脚本
│           └── references/            ← 参考文档
│               └── hybrid-pattern.md  ←   本文档
│
├── assets/                            ← 用户素材（由 install 创建或用户自建）
├── configs/                           ← 运行时配置（由 install 创建）
├── output/                            ← 运行输出（由 install 创建）
│
├── 点我启动服务.command               ← ★ 由 install 生成的启动脚本
├── README.md                          ← ★ 由 install 复制（同时是 GitHub 首页）
│
├── .gitignore
└── package.json / 其他项目配置
```

## 关键技术细节

### 1. 路径上溯（Path Traversal）

代码运行在 `lib/` 深处，需要访问项目根目录的资源（assets、configs 等）。

```js
// .claude/skills/workflow-name/lib/serve.mjs
import { fileURLToPath } from "url";
import { resolve, dirname } from "path";

const LIB_DIR = dirname(fileURLToPath(import.meta.url));
const ROOT = resolve(LIB_DIR, "..", "..", "..", "..");
// 解析链：lib/ → skills/ → .claude/ → 项目根目录

const DATA_DIR = resolve(ROOT, "configs");      // 配置文件目录
const OUTPUT_DIR = resolve(ROOT, "output");      // 输出目录
```

上溯级数 = `.claude/skills/<name>/lib/` → 4 级。如果有更多嵌套子目录，相应增加。

### 2. 静态服务路由

当用户通过浏览器访问项目时，URL 应该展示为根目录路径，但实际服务 lib/ 中的文件。

```js
async function serveStatic(pathname, res) {
  let cleanPath = decodeURIComponent(pathname);

  // 路由映射：根路径请求 → lib/ 中的文件
  if (cleanPath === "/" || cleanPath === "/editor.html") {
    cleanPath = "/.claude/skills/workflow-name/lib/editor.html";
  }

  const filePath = resolve(ROOT, `.${cleanPath}`);

  // 安全检查：防止目录遍历攻击
  if (!filePath.startsWith(ROOT)) {
    res.writeHead(403);
    res.end("Forbidden");
    return;
  }

  // 读取并返回文件...
}
```

### 3. 导出/截图时的 URL 处理

如果服务端需要启动浏览器来截图/导出，URL 应使用短路径：

```js
// ❌ 错误：使用完整 lib/ 路径
const badUrl = `http://127.0.0.1:${port}/.claude/skills/workflow-name/lib/editor.html`;

// ✅ 正确：使用路由映射能处理的短路径
const goodUrl = `http://127.0.0.1:${port}/editor.html?export=1`;
```

### 4. Install Script 模式

```js
// scripts/install.mjs — 新用户安装时运行
// 核心职责：
//   1. 生成启动脚本（如 .command 文件）
//   2. 复制 README.md（同时也是 GitHub 首页文件）
//   3. 创建运行时目录（assets/、configs/、output/ 等）
//   4. 生成初始索引文件（如 _manifest.json）
//
// 设计原则：
//   - 生成的文件数量越少越好
//   - 简单文件直接内联生成（如 .command 文件用 writeFile 写几行脚本）
//   - README.md 从 skill 目录复制，同时也作为 GitHub 仓库首页

// 示例：生成 macOS 启动脚本
await writeFile(commandPath, `#!/bin/bash
cd "$(dirname "$0")"
echo "🚀 启动服务..."
node .claude/skills/workflow-name/lib/serve.mjs
`);
await chmod(commandPath, 0o755);

// 示例：复制 README.md（如果根目录还没有的话）
const readmeSrc = resolve(skillDir, "README.md");
const readmeDest = resolve(root, "README.md");
if (!(await pathExists(readmeDest))) {
  await copyFile(readmeSrc, readmeDest);
}
```

### 5. README 的双重身份

`README.md` 放在 `.claude/skills/<name>/` 下，同时承担两个角色：

- **GitHub 仓库首页**：推送到 GitHub 后，仓库主页展示的就是这个 README
- **新用户指引**：install script 把它复制到项目根目录，用户打开项目第一眼就能看到使用说明

内容应该精简，只包含：
- 一句话项目介绍
- 快速开始步骤（2-3 步）
- 指向 SKILL.md 的链接（"更多信息见 SKILL.md"）

## 维护工作流

### 日常开发

```
编辑 lib/ 下的文件 → 重启服务 → 测试 → git commit
```

**不需要**做任何"同步"操作。lib/ 是唯一源文件，修改即生效。

### 发布到 GitHub

```
git add .
git commit -m "feat: ..."
git push
```

整个仓库（包括 `.claude/skills/`）推送到 GitHub。项目代码和 skill 定义在一起，使用者 clone 后跑 install script 即可。

### 优化 skill

SKILL.md 是独立的提示词文件，与 lib/ 中的代码**松耦合**：
- 代码逻辑变 → 可能需要更新 SKILL.md 中的"How To Respond"
- SKILL.md 变 → 不影响代码运行
- 两者通过 skill 名称和目录结构关联

## 实例对照：海报工作流

| 组件 | poster-workflow 中的对应 |
|------|------------------------|
| lib/ | `.claude/skills/poster-workflow/lib/` |
| 核心 UI | `poster-editor.html` |
| 后端服务 | `serve-poster-editor.mjs` |
| 模板 | `lib/templates/` |
| install script | `scripts/install-poster-workflow.mjs` |
| 启动脚本 | `点我启动服务.command`（由 install 生成） |
| README 双重身份 | `.claude/skills/poster-workflow/README.md` |

## 新项目启动清单

- [ ] 创建 `.claude/skills/<name>/SKILL.md`（YAML 前置元数据 + 提示词）
- [ ] 创建 `.claude/skills/<name>/lib/` 放置所有可执行代码
- [ ] 实现路径上溯：lib/ 中的代码能定位到项目根目录
- [ ] 如果提供 Web 服务，实现静态路由映射
- [ ] 创建 `scripts/install.mjs` 处理新用户安装
- [ ] 创建 `README.md` 放在 skill 目录（双重身份）
- [ ] 根目录 .gitignore 忽略运行时产生的文件（output/ 等）
- [ ] 推送到 GitHub 验证（仓库首页显示 README，clone 后可安装）

## 适用场景

| 适合 | 不适合 |
|------|--------|
| 有 UI 或服务的工具（编辑器、生成器、仪表盘） | 纯提示词 skill（不需要代码） |
| 需要长期维护并复用的工作流 | 一次性脚本 |
| 希望被他人安装使用的工具 | 项目本身不需要 Claude 协作 |

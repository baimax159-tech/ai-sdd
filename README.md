# ai-sdd

这是 ai-sdd 的宿主无关源码分发包，包含 1 个可复用插件。
仓库保留插件元数据、Skill、脚本和资源；安装到具体宿主时，再按目标宿主生成原生安装包。

## 内容概览

| 插件 | 版本 | 说明 |
| --- | --- | --- |
| `ai-sdd` | `1.1.2` | Spec-driven development toolkit with a six-phase contract workflow. |

## 安装

```bash
git clone https://github.com/baimax159-tech/ai-sdd
cd ai-sdd
```

前置条件：Git、Node.js 20+；以及你要使用的 AI 客户端。无需克隆主仓库。源码目录不能直接当作宿主原生插件安装，请先生成适配包。

### 指定 AI 终端 / 宿主

`--host` 指定 AI 客户端，不是 PowerShell/Bash。以下单行命令均可在 PowerShell、Bash 或 zsh 执行，插件清单只在本机安装准备时生成：

| AI 终端 / 宿主 | 参数 | 本地安装包 |
| --- | --- | --- |
| codex | `--host codex` | `dist/codex/ai-sdd` |
| claude | `--host claude` | `dist/claude/ai-sdd` |
| cursor | `--host cursor` | `dist/cursor/ai-sdd` |
| antigravity | `--host antigravity` | `dist/antigravity/ai-sdd` |

从本仓库根目录选择以下一种方式，不需要全部执行：

### codex

```bash
node scripts/prepare-install.js --host codex
cd dist/codex/ai-sdd
codex plugin marketplace add .
codex plugin add ai-sdd@ai-sdd
```

### claude

```bash
node scripts/prepare-install.js --host claude
cd dist/claude/ai-sdd
claude plugin marketplace add .
claude plugin install ai-sdd@ai-sdd
```

### cursor

```bash
node scripts/prepare-install.js --host cursor
cd dist/cursor/ai-sdd
```

在 Cursor 的 Customize 中选择 Import from Disk，逐个选中下列插件目录（需允许本地导入）。

- `plugins/ai-sdd`（适配包中的目录，不是仓库根目录下的源码）

### antigravity

```bash
node scripts/prepare-install.js --host antigravity
cd dist/antigravity/ai-sdd
agy plugin install ./plugins/ai-sdd
```

准备脚本只生成本地文件，不会运行宿主安装命令、自动安装依赖或修改你的宿主配置。原生安装需要对应客户端及其插件能力；如命令不可用，请先检查该客户端版本。安装后按宿主提示刷新插件或新开会话。

## 使用

下表为宿主无关的 Skill 标识；具体调用前缀请以生成安装包的 README.md 为准。安装后也可以直接描述目标。

## ai-sdd

Spec-driven development toolkit with a six-phase contract workflow.

详细文档：plugins/ai-sdd/README.md

| Skill | 调用 | 说明 |
| --- | --- | --- |
| `sdd-p0` | `ai-sdd:sdd-p0` | P0 开发能力就绪检查：识别项目技术栈，从 Skill、MCP Server、Agent、Hook 四个维度检查当前宿主的扩展能力覆盖度，分通用/专项两层推荐，并输出经用户批准后可执行的安装或手动清单。 当用户说"检查技能"、"准备开发环境"、"进入 P0"、"能力检查"或使用 /ai-sdd:sdd-p0 时触发。 |
| `sdd-p1` | `ai-sdd:sdd-p1` | P1 需求获取引擎：通过结构化多轮追问获取完整需求，自动识别新功能/迁移意图，生成 P1-req 或 P1p-diff 契约。 当用户说"做 XXX"、"新增功能"、"迁移"、"重构"、"开始 SDD"或使用 /ai-sdd:sdd-p1 时触发。 |
| `sdd-p2` | `ai-sdd:sdd-p2` | P2 架构决策引擎：消费 P1 需求契约，产出覆盖映射、数据模型、接口定义、实现单元清单和 ADR。 当用户说"开始架构设计"、"进入 P2"或使用 /ai-sdd:sdd-p2 时触发。 |
| `sdd-p3` | `ai-sdd:sdd-p3` | P3 实现派发引擎：读取 P2 实现单元，生成可执行 Task 协议，派发 subagent 编码，运行集成验证三闸。 当用户说"开始实现"、"进入 P3"或使用 /ai-sdd:sdd-p3 时触发。 |
| `sdd-p4` | `ai-sdd:sdd-p4` | P4 验证执行引擎：从 P1 构建验证覆盖矩阵，执行验证场景，判定通过/失败，产出 P4 验证契约。 当用户说"开始验证"、"进入 P4"或使用 /ai-sdd:sdd-p4 时触发。 |
| `sdd-p5` | `ai-sdd:sdd-p5` | P5 开发规则沉淀引擎：全链路完成后，从本次实现中提炼框架级编码规则、架构模式和最佳实践，写入项目规则文件供后续开发复用。 当用户说"沉淀规则"、"总结开发规范"、"进入 P5"或使用 /ai-sdd:sdd-p5 时触发。 |

## 更新与维护

更新时回到本仓库根目录执行 `git pull --ff-only`，再运行相同的 `node scripts/prepare-install.js --host <宿主>`，并按新安装包 README 更新或重新导入插件。只拉取源码不等于宿主安装副本已更新。`dist/` 是可重新生成的本机产物，不提交到仓库；准备失败不会替换上一次可用安装包。

仓库地址：https://github.com/baimax159-tech/ai-sdd

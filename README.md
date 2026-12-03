# ai-sdd

这是 ai-sdd 的共享源码与原生 Marketplace 分发包，包含 1 个可复用插件。
Claude Code 与 Codex 通过各自的插件管理器安装和更新同一仓库；Skill、脚本及资源只维护一份，原生入口由上游自动生成。

## 内容概览

| 插件 | 版本 | 说明 |
| --- | --- | --- |
| `ai-sdd` | `1.1.2` | Spec-driven development toolkit with a six-phase contract workflow. |

## 安装

前置条件：支持插件的 AI 客户端及 Git；执行脚本/MCP 时需要 Node.js 20+。私有仓库需先具备 Git 读取权限。以下单行命令可在 PowerShell、Bash 或 zsh 执行。

### Codex：按仓库安装

```bash
codex plugin marketplace add https://github.com/baimax159-tech/ai-sdd
codex plugin add ai-sdd@ai-sdd
```

### Claude Code：按仓库安装

```bash
claude plugin marketplace add https://github.com/baimax159-tech/ai-sdd
claude plugin install ai-sdd@ai-sdd
```

上述两端不需要手动克隆、执行 prepare-install 或修改宿主清单；仓库获取、插件缓存及启停由对应客户端管理。安装后按客户端提示刷新插件或新开会话。

### Cursor / Antigravity 或离线准备

其他宿主或需要本地适配包时再克隆仓库：

```bash
git clone https://github.com/baimax159-tech/ai-sdd
cd ai-sdd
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

`--host` 选择 AI 客户端，与 Shell 无关；也支持 codex/claude 供离线准备，但不是日常安装更新的必经步骤。准备脚本只生成本地文件，不自动安装依赖或修改宿主配置；命令不可用时先检查客户端版本。

## 使用

安装完成后，可以直接描述目标，也可以使用下表中的 Skill 调用方式。

## ai-sdd

Spec-driven development toolkit with a six-phase contract workflow.

详细文档：plugins/ai-sdd/README.md

| Skill | Codex | Claude Code | 说明 |
| --- | --- | --- | --- |
| `sdd-p0` | `$ai-sdd:sdd-p0` | `/ai-sdd:sdd-p0` | P0 开发能力就绪检查：识别项目技术栈，从 Skill、MCP Server、Agent、Hook 四个维度检查当前宿主的扩展能力覆盖度，分通用/专项两层推荐，并输出经用户批准后可执行的安装或手动清单。 当用户说"检查技能"、"准备开发环境"、"进入 P0"、"能力检查"或使用 /ai-sdd:sdd-p0 时触发。 |
| `sdd-p1` | `$ai-sdd:sdd-p1` | `/ai-sdd:sdd-p1` | P1 需求获取引擎：通过结构化多轮追问获取完整需求，自动识别新功能/迁移意图，生成 P1-req 或 P1p-diff 契约。 当用户说"做 XXX"、"新增功能"、"迁移"、"重构"、"开始 SDD"或使用 /ai-sdd:sdd-p1 时触发。 |
| `sdd-p2` | `$ai-sdd:sdd-p2` | `/ai-sdd:sdd-p2` | P2 架构决策引擎：消费 P1 需求契约，产出覆盖映射、数据模型、接口定义、实现单元清单和 ADR。 当用户说"开始架构设计"、"进入 P2"或使用 /ai-sdd:sdd-p2 时触发。 |
| `sdd-p3` | `$ai-sdd:sdd-p3` | `/ai-sdd:sdd-p3` | P3 实现派发引擎：读取 P2 实现单元，生成可执行 Task 协议，派发 subagent 编码，运行集成验证三闸。 当用户说"开始实现"、"进入 P3"或使用 /ai-sdd:sdd-p3 时触发。 |
| `sdd-p4` | `$ai-sdd:sdd-p4` | `/ai-sdd:sdd-p4` | P4 验证执行引擎：从 P1 构建验证覆盖矩阵，执行验证场景，判定通过/失败，产出 P4 验证契约。 当用户说"开始验证"、"进入 P4"或使用 /ai-sdd:sdd-p4 时触发。 |
| `sdd-p5` | `$ai-sdd:sdd-p5` | `/ai-sdd:sdd-p5` | P5 开发规则沉淀引擎：全链路完成后，从本次实现中提炼框架级编码规则、架构模式和最佳实践，写入项目规则文件供后续开发复用。 当用户说"沉淀规则"、"总结开发规范"、"进入 P5"或使用 /ai-sdd:sdd-p5 时触发。 |

## 更新与维护

Codex：刷新 Git Marketplace，再用插件 add 命令应用更新的插件快照；两步不可只做第一步。

```bash
codex plugin marketplace upgrade ai-sdd
codex plugin add ai-sdd@ai-sdd
```

Claude Code：更新 Marketplace 后更新已安装插件。

```bash
claude plugin marketplace update ai-sdd
claude plugin update ai-sdd@ai-sdd
```

按客户端提示重启或新开会话。通过客户端插件管理界面执行同类操作也可以；不要手工覆盖客户端缓存。首次迁移从本地目录安装的旧 Marketplace 时，先记录已安装插件，再用客户端移除旧 Marketplace 登记、按上面的 Git URL 重新添加并安装，不直接删除本机配置或凭据。

仅本地适配包用户需要回到克隆目录 `git pull --ff-only`，重新执行同一 `--host` 的准备命令并更新/导入。`dist/` 是可重新生成的本机产物，不提交到仓库；准备失败不会替换上一次可用安装包。

仓库地址：https://github.com/baimax159-tech/ai-sdd

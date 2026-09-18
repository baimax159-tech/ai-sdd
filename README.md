# ai-sdd

> agent-forge Codex plugin mirror: ai-sdd

> 本仓库由上游 agent-forge 自动生成并同步的只读镜像，请勿直接修改；如需变更请在上游仓库改动后重新发布。

## 安装

以下命令针对当前发布镜像；先将仓库克隆到本地，或在已下载的发布目录中执行。

```bash
git clone https://github.com/baimax159-tech/ai-sdd
cd ai-sdd
```

在 Codex 中执行：

```bash
codex plugin marketplace add https://github.com/baimax159-tech/ai-sdd --sparse .agents/plugins --sparse plugins/ai-sdd
codex plugin add ai-sdd@ai-sdd
```

## 插件、技能与 MCP 能力

### ai-sdd

Spec-driven development toolkit with a six-phase contract workflow.

详细文档：plugins/ai-sdd/README.md

#### 技能

| Skill | 显式调用 | 说明 |
| --- | --- | --- |
| `sdd-p0` | `$ai-sdd:sdd-p0` | P0 开发能力就绪检查：识别项目技术栈，从 Skill、MCP Server、Agent、Hook 四个维度检查当前宿主的扩展能力覆盖度，分通用/专项两层推荐，并输出经用户批准后可执行的安装或手动清单。 当用户说"检查技能"、"准备开发环境"、"进入 P0"、"能力检查"或使用 $ai-sdd:sdd-p0 时触发。 |
| `sdd-p1` | `$ai-sdd:sdd-p1` | P1 需求获取引擎：通过结构化多轮追问获取完整需求，自动识别新功能/迁移意图，生成 P1-req 或 P1p-diff 契约。 当用户说"做 XXX"、"新增功能"、"迁移"、"重构"、"开始 SDD"或使用 $ai-sdd:sdd-p1 时触发。 |
| `sdd-p2` | `$ai-sdd:sdd-p2` | P2 架构决策引擎：消费 P1 需求契约，产出覆盖映射、数据模型、接口定义、实现单元清单和 ADR。 当用户说"开始架构设计"、"进入 P2"或使用 $ai-sdd:sdd-p2 时触发。 |
| `sdd-p3` | `$ai-sdd:sdd-p3` | P3 实现派发引擎：读取 P2 实现单元，生成可执行 Task 协议，派发 subagent 编码，运行集成验证三闸。 当用户说"开始实现"、"进入 P3"或使用 $ai-sdd:sdd-p3 时触发。 |
| `sdd-p4` | `$ai-sdd:sdd-p4` | P4 验证执行引擎：从 P1 构建验证覆盖矩阵，执行验证场景，判定通过/失败，产出 P4 验证契约。 当用户说"开始验证"、"进入 P4"或使用 $ai-sdd:sdd-p4 时触发。 |
| `sdd-p5` | `$ai-sdd:sdd-p5` | P5 开发规则沉淀引擎：全链路完成后，从本次实现中提炼框架级编码规则、架构模式和最佳实践，写入项目规则文件供后续开发复用。 当用户说"沉淀规则"、"总结开发规范"、"进入 P5"或使用 $ai-sdd:sdd-p5 时触发。 |

## License

MIT


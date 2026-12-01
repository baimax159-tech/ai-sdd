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

本仓库不绑定具体宿主，也不包含宿主专用 marketplace 或 manifest。需要安装到具体宿主时，请回到 agent-forge 主仓库生成对应 adapter 的安装包，或按目标宿主的本地插件导入方式选择下列目录：

- `plugins/ai-sdd`

## 使用

安装完成后，可以直接描述目标，也可以使用下表中的 Skill 调用方式。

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

本仓库用于保存可复用的插件源码。上游版本更新后，重新拉取或同步本仓库即可；宿主适配在实际安装时完成。

仓库地址：https://github.com/baimax159-tech/ai-sdd

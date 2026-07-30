# Xiaojin PMFrame

面向 Codex 的中文 PRD 编排 skill，帮助产品经理、独立开发者和 AI 协作团队，把模糊想法逐步收敛为可评审、可迭代、可交付的产品文档。

它不是框架百科，也不是通用任务路由器。它专注于一条完整的产品需求链路：

> 需求澄清 → 问题定义 → 概念版 PRD → 落地版 PRD → 评审与增量更新

## 适合谁

- 只有一个产品想法，需要先判断是否值得继续
- 需要从零整理概念版或落地版 PRD
- 已有方案，希望系统检查阻塞问题和重要缺口
- 需要给现有 PRD 增加功能、流程、字段或规则
- 希望把产品讨论整理成开发或 AI 可以继续执行的文档

## 核心工作流

| 阶段 | 目标 | 典型产出 |
| --- | --- | --- |
| Stage 0 | 澄清需求与关键假设 | 问题边界、最小切入点、继续条件 |
| Stage 1 | 对齐产品方向 | 概念版 PRD |
| Stage 2 | 补齐执行细节 | 落地版 PRD |
| Stage 3 | 检查或融合更新 | 评审报告、增量修订稿 |

Skill 会根据任务状态选择三种模式：

- **模式 A：从零生成**——先对齐方向，再展开细节
- **模式 B：评估改进**——先找阻塞问题，再给修订建议
- **模式 C：增量融合**——保留原结构，只更新受影响区域

执行过程中会在五个角色之间切换：需求侦探、问题定义官、方案架构师、规格补完师和评审裁判。

## 快速安装

### 个人使用

安装到用户级 skills 目录：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/chenjinsasasa/Xiaojin_Pmframe.git "$HOME/.agents/skills/pmframe-xiaojin"
```

### 仓库内共享

让同一仓库中的协作者共同使用：

```bash
mkdir -p .agents/skills
git clone https://github.com/chenjinsasasa/Xiaojin_Pmframe.git .agents/skills/pmframe-xiaojin
```

Codex 通常会自动发现 skill；如果更新后没有出现，请重启 Codex。

## 如何使用

可以显式调用：

```text
$pmframe-xiaojin 帮我把这个产品想法整理成概念版 PRD
```

也可以直接描述任务，让 Codex 根据 skill 的适用范围自动选择：

```text
拷打一下这个方案，看看还有哪些关键问题没想清楚。
```

```text
评审这份 PRD，判断现在是否可以交给开发，并列出阻塞项。
```

```text
在不重写整份文档的前提下，加入会员订阅功能并完成联动检查。
```

## 工作原则

- 先判断阶段，再选择框架
- 每轮只使用 1 个主框架和 1～2 个辅助框架
- 用 `[已知]`、`[推断]`、`[待确认]` 区分信息来源
- 概念方向确认后，再进入落地版细化
- 增量更新必须检查动线、功能、字段、验证和优先级的联动影响

## 文件结构

```text
.
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── framework-cards.md
    ├── output-checklists.md
    ├── playbooks.md
    ├── prd-templates.md
    ├── review-scorecard.md
    ├── role-modes.md
    └── stage-map.md
```

- `SKILL.md`：主工作流、阶段判断和模式路由
- `agents/openai.yaml`：Codex 展示名称与默认调用提示
- `references/prd-templates.md`：概念版、落地版和增量更新模板
- `references/review-scorecard.md`：PRD 六维评分与阻塞票决规则
- `references/playbooks.md`：常见任务的框架组合
- 其余 references：角色、阶段、框架和交付质量参考

## 更新

如果通过 Git 克隆安装：

```bash
git -C "$HOME/.agents/skills/pmframe-xiaojin" pull --ff-only
```

更新后如未生效，请重启 Codex。

## License

本项目采用 [MIT License](LICENSE)。

## 反馈

遇到问题或希望补充新的产品工作流，请在仓库中提交 Issue。

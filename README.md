# Xiaojin PMFrame

小锦个人 Codex 工作流编排 skill，用来把模糊请求快速路由到合适的产品、代码、设计、文档、数据或运营处理方式。

## 适合什么时候用

- 整理想法、方案、需求或 PRD
- 优化已有文档、流程或执行清单
- 处理代码实现、Bug 排查、仓库整理
- 做前端 UI/UX 升级或视觉重构
- 汇总调研、运营复盘、指标口径和下一步动作
- 当一个任务混合了多个工作模式，需要先分类再执行

## 文件结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── output-shapes.md
    └── routes.md
```

## 核心思路

`xiaojinskill` 不是替代所有专业 skill，而是作为入口判断器：

1. 先判断任务类型和当前阶段
2. 再选择合适的工作流或专业 skill
3. 执行时保留事实、推断、待确认的区分
4. 最后用可验证结果收口

## 安装方式

把本仓库放到 Codex skills 目录下，例如：

```bash
git clone https://github.com/chenjinsasasa/Xiaojin_Pmframe.git ~/.codex/skills/xiaojinskill
```

安装后重启 Codex，确保运行时重新加载 skill 列表。

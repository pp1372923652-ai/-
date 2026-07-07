# 点格棋参赛项目

本项目用于第二届浙江省大学生人工智能竞赛机器博弈专项赛点格棋项目。

## 当前路线

- 主底座：`zhaouv/pencil`
- 稳定基线：`RolloutAI`
- 增强方向：限时 `TreeSearchAI`
- 棋谱参考：`wyh163/Dots-and-Boxes`

## 常用命令

```bash
pnpm test
pnpm run selfplay:baseline
```

也可以直接运行：

```bash
node tools/aivsai.js -1 ro -2 ok -n 1 -s --seed 123
node tests/ts_cases.js
```

## 目录说明

- `src/`：点格棋规则、局面分析和 AI 核心。
- `tools/`：本地自战、批量测试和分析工具。
- `tests/`：回归测试和结构局面测试。
- `docs/`：规则、接口、答辩和来源说明。
- `vendor/`：开源来源记录。
- `.research/repos/`：调研缓存，不作为正式工程源码。

## 项目规则

项目级规则见 `AGENTS.md`。修改前先看计划文件：

- `.omx/plans/dots-and-boxes-competition-plan.md`
- `.omx/plans/github-project-research.md`

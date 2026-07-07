# 点格棋参赛执行计划

更新时间：2026-07-07

## 1. 目标与边界

目标：基于成熟开源点格棋项目改造出一套可离线运行、可提交、可现场对抗的点格棋博弈程序，并配套完成棋谱记录、程序设计说明文档、赛前测试和现场操作流程。

当前工作区状态：
- 已有赛题细则：`E:/点格棋/附件2：第二届浙江省大学生人工智能竞赛赛题细则-专项赛(机器博弈专项赛).docx`
- 已完成 GitHub 候选项目调研：`E:/点格棋/.omx/plans/github-project-research.md`
- 已浅克隆候选仓库到：`E:/点格棋/.research/repos/`
- 主候选底座：`E:/点格棋/.research/repos/zhaouv_pencil`

赛题关键约束：
- 项目名称：点格棋，题号 `ZX-2026-0202`。
- 机-机自动对弈。
- 提交完整可执行文件和程序设计说明文档 PDF。
- 比赛过程必须保存完整棋谱，格式按组委会标准。
- 比赛过程不得联网，不得借助其他计算设备。
- 同场博弈的先手、后手必须使用同一个程序。
- 两场比赛间最多 10 分钟可调整程序或参数，但不能更换计算机。
- 成绩按现场对抗结果排名，胜 2 分，负 0 分，和棋 1 分。

## 2. 选型决策

主路线：基于 `zhaouv/pencil` 改造，而不是从零写 C++。

选择理由：
- 已有完整点格棋规则、局面分析、AI 和批量自战脚本。
- 已有 `GreedyRandomAI`、`OffensiveKeeperAI`、`RolloutAI`、`TreeSearchAI`。
- `RolloutAI` 已可稳定完成自战，可作为第一版参赛 baseline。
- `TreeSearchAI` 已包含 alpha-beta、迭代加深、置换表、结构评估、精确收官相关逻辑，适合作为增强方向。
- 本地已验证 `node aivsai.js -1 ro -2 ok -n 2 -s --seed 123` 可运行。
- 本地已验证 `node ts_cases.js` 通过，说明链、环、残局测试集可用。

辅助参考：
- `wyh163/Dots-and-Boxes`：参考大学生计算机博弈大赛标准棋谱、坐标格式、打谱工具，MIT 许可证。
- `DoctorBracewell/dots-and-boxes`：参考 looney/quasi-looney、链结构和残局控制思想，Apache-2.0。
- `HuXin0817/Dots-and-Boxes`：参考现代 C++ 棋盘表示、哈希、Monte Carlo 和并行搜索结构，MIT 许可证。
- `yimmon/dots-and-boxes`：只参考思路，不直接使用代码，因为依赖过旧且未见许可证文件。

许可证与原创性要求：
- `zhaouv/pencil` 的 `package.json` 标注许可证为 `WTFPL`，但仓库没有单独 `LICENSE` 文件。正式文档中必须写明来源、改造范围和我们的新增实现。
- 所有直接引入的开源代码保留来源说明。
- 答辩材料要强调我们做了协议适配、限时搜索、棋谱保存、测试回归、参数调优和现场打包。

## 3. 技术路线

第一阶段主语言：`JavaScript / Node.js`。

交付策略：
- 开发期直接运行 Node 程序，便于快速调试。
- 提交期优先打包成 Windows 可执行文件，附配置和说明。
- 如果组委会明确禁止 Node 打包或要求特定语言，再评估迁移核心算法到 C++。

核心算法路线：
- 稳定 baseline：`RolloutAI`。
- 增强版本：限时 `TreeSearchAI`。
- 兜底策略：任何搜索超时、异常或无合法结果时，回退到 `RolloutAI` 或 `OffensiveKeeperAI`。
- 后续强化：链/环识别、looney/quasi-looney 处理、残局精确搜索、参数调优。

核心工程原则：
- 先把可运行、可测、可记录棋谱做好，再追求更强。
- AI 核心与比赛输入输出协议解耦。
- 每次策略修改必须跑固定自战回归。
- 正式比赛版本必须可无网络运行。

## 4. 工程结构

建议正式目录：

```text
E:/点格棋/
  src/
    game.js
    gamedata.js
    player.js
    treeSearch.js
    bot/
      cli.js
      adapter-botzone.js
      adapter-offline.js
      config.js
    record/
      record-writer.js
      record-format.md
  tests/
    ts_cases.js
    protocol_cases.js
    record_cases.js
  tools/
    aivsai.js
    tournament.js
    analyze-records.js
    replay-export.js
  docs/
    规则与接口确认.md
    程序设计说明.md
    现场操作手册.md
    调参记录.md
    答辩问答.md
    开源来源说明.md
  records/
  config/
    default.json
    safe-release.json
    search-release.json
  dist/
    release/
    backup/
  vendor/
    UPSTREAMS.md
```

说明：
- `src/game.js`、`src/gamedata.js`、`src/player.js`、`src/treeSearch.js` 从 `zhaouv/pencil` 引入后再改造。
- `tools/aivsai.js` 从 `zhaouv/pencil` 引入后保留为自战工具。
- `vendor/UPSTREAMS.md` 记录所有开源来源、许可证、复制时间和改动摘要。
- `.research/repos/` 只作为调研缓存，不作为正式参赛工程。

## 5. 阶段计划

### 阶段 0：规则、接口与开源来源确认

任务：
- 确认省赛最终棋盘规格、输入输出协议、棋谱标准格式、时间限制。
- 注册并熟悉 BotZone 点格棋练习环境。
- 查清 `zhaouv/pencil` 的来源、许可证标注和可复用范围。
- 查清 `wyh163/Dots-and-Boxes` 棋谱格式说明。

产出：
- `docs/规则与接口确认.md`
- `docs/开源来源说明.md`
- `vendor/UPSTREAMS.md`

验收：
- 能明确回答棋盘尺寸、一步如何表示、程序如何接收局面、如何输出走子、超时规则、棋谱格式。
- 开源来源说明包含仓库链接、许可证、引入文件、改造范围。

### 阶段 1：引入并整理 `zhaouv/pencil`

任务：
- 将 `zhaouv/pencil` 的核心文件复制到正式工程目录。
- 保留 `game.js`、`gamedata.js`、`player.js`、`treeSearch.js`、`aivsai.js`、`ts_cases.js`。
- 调整路径和命令，使其在 `E:/点格棋/` 下直接运行。
- 固定 Node 版本和启动命令。

产出：
- 正式 `src/` 和 `tools/` 初版。
- `package.json`
- `README.md`

验收：
- `node tools/aivsai.js -1 ro -2 ok -n 2 -s --seed 123` 可运行。
- `node tests/ts_cases.js` 可运行并通过。
- 无需联网即可运行上述命令。

### 阶段 2：稳定 baseline 版本

任务：
- 以 `RolloutAI` 作为第一版正式 AI。
- 增加统一 CLI：给定局面输入，输出一步合法走子。
- 增加配置文件，支持切换 `ro`、`ok`、`ts`。
- 增加异常兜底，避免现场崩盘。

产出：
- `src/bot/cli.js`
- `config/default.json`
- `config/safe-release.json`

验收：
- 能从空盘自动完成整局自战。
- `RolloutAI` 对 `OffensiveKeeperAI` 固定种子回归不低于调研基准。
- 连续 200 局无非法走子、无崩溃、无死循环。

### 阶段 3：限时 `TreeSearchAI` 改造

任务：
- 为 `TreeSearchAI` 暴露 `timeBudgetMs`、`nodeBudget`、`searchDepth`。
- 给 `aivsai.js` 增加命令行参数：`--time-budget-ms`、`--node-budget`、`--search-depth`。
- 搜索超时必须返回已完成深度的最佳路线。
- 搜索异常必须回退到 `RolloutAI`。
- 记录搜索统计：耗时、深度、节点、TT 命中、剪枝、回退原因。

产出：
- 限时搜索配置：`config/search-release.json`
- 搜索统计日志。
- 新增回归用例。

验收：
- 每步决策不超过配置预算加 100ms 容忍。
- `TreeSearchAI` 限时版对 `RolloutAI` 至少不明显退化。
- 在固定种子下结果可复现。
- 超时、异常和无合法走子都有兜底。

### 阶段 4：比赛协议适配

任务：
- 根据 BotZone 或省赛最终协议实现输入解析。
- 将历史请求转换为 `GameData`。
- 将 AI 输出转换为平台要求的走子格式。
- 保持核心 AI 不依赖平台协议。

产出：
- `src/bot/adapter-botzone.js`
- `src/bot/adapter-offline.js`
- `tests/protocol_cases.js`

验收：
- 样例输入能稳定输出合法走子。
- 非法输入能给出可诊断日志，不导致程序崩溃。
- 同一程序可作为先手或后手运行。

### 阶段 5：棋谱记录

任务：
- 参考 `wyh163/Dots-and-Boxes` 的标准棋谱说明和示例棋谱。
- 实现棋谱导出。
- 每局自动保存棋谱、配置、版本、先后手、时间。
- 支持赛后备份。

产出：
- `src/record/record-writer.js`
- `src/record/record-format.md`
- `tests/record_cases.js`
- `records/` 示例棋谱。

验收：
- 每局结束后自动生成棋谱。
- 棋谱能被标准打谱工具或我们自己的解析器读取。
- 棋谱内容能还原整局走子、分数和胜负。

### 阶段 6：策略增强

任务：
- 分析 `TreeSearchAI` 慢点和败局。
- 引入更严格的时间窗口和节点预算。
- 参考 `DoctorBracewell` 强化 looney/quasi-looney、长链、环、双交叉/四交叉策略。
- 增加参数化策略开关，方便两场之间 10 分钟内调整。

产出：
- `docs/失败案例库.md`
- `docs/调参记录.md`
- 策略参数版本。

验收：
- 新版本对上一版固定对手池胜率不退化。
- 典型长链、长环、让分控制局面选择合理。
- 连续 500 局无超时、无崩溃、无非法走子。

### 阶段 7：批量自战与回归体系

任务：
- 建立固定对手池：`gr`、`ok`、`ro`、上一正式版本。
- 建立固定种子集。
- 统计胜率、平均分差、平均耗时、超时次数、异常次数。
- 自动导出失败棋谱。

产出：
- `tools/tournament.js`
- `tools/analyze-records.js`
- `docs/调参记录.md`

验收：
- 每次修改后能一条命令跑完整回归。
- 正式候选版本连续 1000 局无崩溃、无非法走子、无超时。
- 版本升级必须有数据支撑。

### 阶段 8：离线打包与现场交付

任务：
- 打包 Windows 可执行文件或免安装运行包。
- 固定 Node 运行时或将其封装进可执行文件。
- 准备 release 与 backup 两套版本。
- 在无网络环境验证。

产出：
- `dist/release/`
- `dist/backup/`
- `docs/现场操作手册.md`
- `docs/提交清单.md`

验收：
- 干净 Windows 机器断网也能运行。
- 操作员 1 分钟内能启动程序并开始比赛。
- 配置切换、棋谱保存、日志查看流程清楚。

### 阶段 9：文档与答辩材料

任务：
- 撰写程序设计说明文档。
- 内容包括系统架构、开源基础、改造内容、核心策略、搜索算法、时间管理、棋谱保存、运行依赖。
- 准备答辩问答。
- 必要时准备 PPT。

产出：
- `docs/程序设计说明.md`
- `docs/程序设计说明.pdf`
- `docs/答辩问答.md`

验收：
- 文档能独立说明程序如何运行、算法如何决策。
- 能解释开源项目来源和我们的改进点。
- 能解释为什么比赛时不联网、同一程序如何支持先后手、棋谱如何保存。

### 阶段 10：赛前演练

任务：
- 按正式流程完整演练：启动、对局、保存棋谱、换先后手、赛后备份。
- 模拟断电、程序重启、参数切换、非法输入。
- 锁定正式版本，避免赛前最后一刻大改。

产出：
- `docs/赛前检查表.md`
- 最终 `dist/release/`
- 备用 `dist/backup/`

验收：
- 不联网也能完成全流程。
- 两场之间 10 分钟内能完成参数切换和验证。
- 正式版和备份版都能独立运行。

## 6. 建议时间表

如果时间充足，按 6 周推进：

- 第 1 周：阶段 0-1，确认规则接口和开源来源，正式引入 `pencil`。
- 第 2 周：阶段 2，完成 `RolloutAI` 稳定 baseline、统一 CLI、基础日志。
- 第 3 周：阶段 3，完成限时 `TreeSearchAI` 和搜索统计。
- 第 4 周：阶段 4-5，完成平台协议适配和标准棋谱导出。
- 第 5 周：阶段 6-7，策略增强、批量自战、调参和失败案例分析。
- 第 6 周：阶段 8-10，离线打包、文档、答辩、赛前演练。

如果只剩 2 周：

- 第 1-2 天：规则、协议、棋谱格式确认。
- 第 3-4 天：引入 `pencil`，跑通 `RolloutAI` baseline。
- 第 5-6 天：实现比赛协议适配和棋谱保存。
- 第 7-9 天：加入限时 `TreeSearchAI`，不稳定则只保留 `RolloutAI` 正式版。
- 第 10-11 天：批量自战、修复非法走子和超时问题。
- 第 12 天：离线打包。
- 第 13 天：程序设计说明和答辩问答。
- 第 14 天：完整赛前演练，锁定版本。

## 7. 风险与应对

风险：`TreeSearchAI` 默认过慢。
应对：必须加入时间预算和节点预算；正式版可选择 `RolloutAI` 稳定模式，搜索增强只在验证通过后启用。

风险：比赛协议或棋谱格式不明确。
应对：优先进入钉钉群和 BotZone 确认；协议适配层独立于 AI 核心。

风险：Node 现场运行或打包失败。
应对：准备免安装 Node 运行包和打包 exe 两种方案；提前在断网 Windows 机器验证。

风险：开源来源被质疑。
应对：保留 `vendor/UPSTREAMS.md`，文档中明确引用来源、许可证和我们的改造内容。

风险：真实比赛对手强于本地 baseline。
应对：固定自战回归之外，尽早上 BotZone 练习，对失败棋谱做针对性改进。

风险：现场不能联网。
应对：所有依赖随 release 一起打包，比赛前断网演练。

风险：参数调整引入退化。
应对：保留 `safe-release.json` 稳定参数，任何搜索增强参数必须通过回归后才进入正式配置。

## 8. 后续执行顺序

下一步从阶段 0 和阶段 1 开始：

1. 新建正式工程目录结构。
2. 将 `zhaouv/pencil` 核心文件引入 `src/`、`tools/`、`tests/`。
3. 写 `vendor/UPSTREAMS.md` 和 `docs/开源来源说明.md`。
4. 跑通 `RolloutAI` 自战和 `ts_cases.js`。
5. 增加 `TreeSearchAI` 的限时参数。
6. 开始确认 BotZone/省赛协议和棋谱格式。

## 9. 参考资料

- 本地赛题细则：`E:/点格棋/附件2：第二届浙江省大学生人工智能竞赛赛题细则-专项赛(机器博弈专项赛).docx`
- GitHub 调研记录：`E:/点格棋/.omx/plans/github-project-research.md`
- 主底座 `zhaouv/pencil`：https://github.com/zhaouv/pencil
- 棋谱参考 `wyh163/Dots-and-Boxes`：https://github.com/wyh163/Dots-and-Boxes
- 残局思想参考 `DoctorBracewell/dots-and-boxes`：https://github.com/DoctorBracewell/dots-and-boxes
- C++结构参考 `HuXin0817/Dots-and-Boxes`：https://github.com/HuXin0817/Dots-and-Boxes
- 全国计算机博弈大赛点格棋规则：https://computergames.caai.cn/jsgz02.html
- BotZone：https://www.botzone.org.cn

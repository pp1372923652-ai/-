# 点格棋 GitHub 项目调研与选型

调研目标：寻找可作为省赛点格棋项目基础的成熟开源项目，并评估能否在其基础上改造成离线比赛程序。

本地浅克隆目录：`E:/点格棋/.research/repos/`

## 结论

主推荐：基于 `zhaouv/pencil` 改造。

辅助参考：
- `wyh163/Dots-and-Boxes`：用于官方标准棋谱、打谱软件、坐标格式、比赛生态参考。
- `DoctorBracewell/dots-and-boxes`：用于链、looney/quasi-looney、optimal-play 残局思想参考。
- `HuXin0817/Dots-and-Boxes`：用于现代 C++ 棋盘表示、Monte Carlo/并行搜索结构参考。

不建议直接作为主工程：
- `yimmon/dots-and-boxes`：思路强，但 Go1.2/Python2/FANN 依赖过旧，且未见许可证文件。
- `benjamingorman/DeepBox`：有比赛胜利背景，但年代久、依赖旧、未见许可证文件。
- `Second-Of-Time/Dot_Box_Killer_Example`：C++平台示例价值有，但核心搜索基本是随机骨架。
- 多数教学仓库：规模小、无许可证、算法较浅。

## 候选项目对比

### 1. zhaouv/pencil

链接：https://github.com/zhaouv/pencil

本地路径：`E:/点格棋/.research/repos/zhaouv_pencil`

基本情况：
- 语言：JavaScript / Node.js，少量 Python API。
- 最近提交：`2026-04-18 155d832`
- `package.json` 标注许可证：`WTFPL`
- 有 AI 自战脚本：`aivsai.js`
- 有回归用例：`ts_cases.js`

已验证：
- `node aivsai.js -1 ro -2 ok -n 2 -s --seed 123` 跑通，RolloutAI 双边 4 局全胜 OffensiveKeeperAI。
- `node ts_cases.js` 跑通，输出 `ts cases ok`。
- `TreeSearchAI` 默认无时间限制，`ts vs ro` 单局超过 45 秒，需要接入时间/节点预算后再用于比赛。

优点：
- 已有 `GreedyRandomAI`、`OffensiveKeeperAI`、`RolloutAI`、`TreeSearchAI`。
- 已支持固定随机种子、批量自战、交换先后手、录像导出、late trace。
- `TreeSearchAI` 已有 alpha-beta、迭代加深、TT、结构评估、精确收官相关代码。
- 对 6x6 点格棋贴合度高，和比赛常见尺寸一致。
- 工程轻，Node 环境即可运行，适合快速迭代。

问题：
- 没有单独 `LICENSE` 文件，只有 `package.json` 里的 `WTFPL` 标注；正式使用前应在文档中注明来源和许可证。
- 不是 BotZone/省赛提交格式，需要单独写协议适配层。
- `TreeSearchAI` 当前默认配置太慢，需要加入命令行时间预算、节点预算和兜底策略。
- 若比赛要求纯 `.exe`，需要用打包工具封装 Node 程序，或后期把核心策略迁移到 C++。

建议用途：
- 直接作为第一版代码底座。
- 先用 `RolloutAI` 做稳定参赛 baseline。
- 再把 `TreeSearchAI` 改造成限时搜索增强版。

### 2. wyh163/Dots-and-Boxes

链接：https://github.com/wyh163/Dots-and-Boxes

本地路径：`E:/点格棋/.research/repos/wyh163_Dots-and-Boxes`

基本情况：
- 语言：Python3 + PyQt5。
- 最近提交：`2018-07-31 28b0af7`
- 许可证：MIT。
- 包含官方标准棋谱说明 PDF、示例棋谱、打谱/对弈软件。

优点：
- 明确提到应中国大学生计算机博弈大赛组委会邀请定制官方打谱软件分支。
- 支持大学生计算机博弈大赛点格棋标准棋谱载入/导出。
- 有随机 AI、Socket AI、PLF AI 示例，利于理解接入方式。

问题：
- AI 强度不是重点，不能作为主力算法底座。
- PyQt GUI 不是比赛自动对弈程序的理想交付形态。

建议用途：
- 作为棋谱格式、坐标格式、打谱兼容性的权威参考。
- 复用或重写棋谱导出逻辑。

### 3. DoctorBracewell/dots-and-boxes

链接：https://github.com/DoctorBracewell/dots-and-boxes

本地路径：`E:/点格棋/.research/repos/DoctorBracewell_dots-and-boxes`

基本情况：
- 语言：Rust/WASM + TypeScript/Svelte。
- 最近提交：`2025-12-23 c35718e`
- 许可证：Apache-2.0。
- README 描述为带 optimal-play algorithm 的 Dots & Boxes 网页项目。

优点：
- 源码中有 `determine_optimal_move`、`count_chains`、`is_looney`、`is_quasi_looney`、`make_looney_move` 等残局结构逻辑。
- 对链、管道、双交叉/四交叉等点格棋专用概念很有参考价值。
- 许可证清晰。

问题：
- Web/WASM 工程形态离比赛程序较远。
- 更偏交互产品和理论残局规则，不是批量自战型比赛 bot。

建议用途：
- 参考残局结构识别和 looney 局面处理。
- 不作为主工程。

### 4. HuXin0817/Dots-and-Boxes

链接：https://github.com/HuXin0817/Dots-and-Boxes

本地路径：`E:/点格棋/.research/repos/HuXin0817_Dots-and-Boxes`

基本情况：
- 语言：C++23。
- 最近提交：`2026-06-28 a806194`
- 许可证：MIT。
- CMake + Qt6 + TBB。
- AI 包括 GreedyRobot、ImproveGreedyRobot、SimulationRobot、MonteCarloRobot、ParallelSearchRobot。

优点：
- 现代 C++ 结构清楚，棋盘状态、哈希、相对分、owner、缓存等设计值得参考。
- MIT 许可证清晰。
- 有 Monte Carlo 和并行搜索。

问题：
- 依赖 Qt6、TBB、C++23，打包和现场运行负担较重。
- 偏 GUI 应用，不是轻量命令行 bot。
- 策略看起来以模拟/Monte Carlo 为主，点格棋链/环残局策略未必比 `pencil` 深。

建议用途：
- 若后期决定迁移到 C++，可参考其棋盘模型。
- 近期不作为主工程。

### 5. yimmon/dots-and-boxes

链接：https://github.com/yimmon/dots-and-boxes

本地路径：`E:/点格棋/.research/repos/yimmon_dots-and-boxes`

基本情况：
- 语言：Go + Python2.7。
- 最近提交：`2014-08-21 57c6a5f`
- 未见许可证文件。
- README 称 Qdab 基本思路是 UCT + ANN，并曾多数战胜 Dabble/PRsBoxes。

优点：
- 算法方向强，有 AlphaBeta、UCT、UCT+ANN、hash、训练数据等模块。
- 被 `wyh163/Dots-and-Boxes` README 特别感谢，说明在国内点格棋圈有参考地位。

问题：
- 依赖 Go1.2、Python2.7、FANN，年代太久。
- 未见许可证文件，不能直接复制代码进参赛工程。
- 编译环境复现成本高。

建议用途：
- 只看思路，不直接使用代码。

## 推荐改造路线

1. 以 `zhaouv/pencil` 为基础创建我们的工作工程。
2. 保留并扩展 `aivsai.js`，作为本地锦标赛和回归测试工具。
3. 先把 `RolloutAI` 作为稳定提交 baseline。
4. 给 `TreeSearchAI` 暴露参数：`--time-budget-ms`、`--node-budget`、`--search-depth`。
5. 实测限时 `TreeSearchAI` 对 `RolloutAI`、`OffensiveKeeperAI` 的胜率和超时率。
6. 引入 `wyh163/Dots-and-Boxes` 的棋谱格式参考，实现标准棋谱导出。
7. 写 BotZone/省赛协议适配层，核心 AI 与输入输出协议解耦。
8. 参考 `DoctorBracewell` 强化链/looney/quasi-looney 处理。
9. 如果正式要求 `.exe`，优先尝试 Node 打包；若现场限制严格，再评估 C++ 迁移。

## 立即下一步

开始执行：
- 建立我们的正式工程目录。
- 从 `zhaouv/pencil` 引入基础代码。
- 补许可证和来源说明。
- 增加可配置限时搜索参数。
- 建立第一组自战回归命令。

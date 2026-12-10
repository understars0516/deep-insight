# Deep Insight · 洞见 🔭

> [English](README.md) | **中文**
>
> 中文翻译，若与英文版不一致，以 [英文版](README.md) 为准。

**研究级的表格数据分析**——从"这个文件里有什么"，一路走到每个数字都能追到产物文件的结论。

**A–F** 分析数据，产出 APA 表格与经过审计的出版级图表；**G–K** 把发现变成有证据锚定的研究
想法 → 可批准的计划 → 带台账的执行 → 通过证据关卡的结论 → QA 签署交付。

名字的由来：交付的不是一张图或一个 p 值，而是数据不再晦涩的那个时刻。（仓库最初叫
*Ariadne*——走出迷宫的那根线；线还在。）

## ✨ 它能做什么

| 你问 | 它给出 |
|---|---|
| 这个文件里有什么？ | 画像：粒度、测量尺度、缺失机制、哨兵值、就绪判定 |
| 什么和什么相关？ | 完整关联扫描 + FDR 校正，未确认的结果依然可见 |
| 调整之后什么在预测它？ | 诊断把关的建模；该用稳健标准误时就换 |
| 能发表吗？ | APA 表格 + 按期刊印刷尺寸绘制并审计过的图 |
| 接下来该问什么？ | 13 个生成器 → 3–7 个有锚点、可行性已计算的想法 |
| 结论可信吗？ | 想法/计划批准 + 台账 + 已知答案校验 + 机器证据关卡 |

🚦 **五道关卡**——环境 · 想法 · 计划 · 证据 · 图表审计。想法没批准不写代码；计划的关卡没过
不下结论。

## 📦 安装

```bash
# 用户级：所有会话可用
git clone https://github.com/understars0516/deep-insight.git "$DSH_HOME/skills/deep-insight"

# 项目级：该项目的会话可用
git clone https://github.com/understars0516/deep-insight.git .dsh/skills/deep-insight

# 没有 git？直接复制文件夹
cp -r deep-insight "$DSH_HOME/skills/"

python -m venv .venv && . .venv/Scripts/activate   # Windows:  .venv\Scripts\activate
python -m pip install -r requirements.txt          # pandas + numpy：分析所需的全部
python -m pip install -r requirements-optional.txt # 图表、.xlsx 与交叉校验
python scripts/check_env.py                        # READY / DEGRADED / BLOCKED
```

纯 Markdown + Python，无构建步骤。需要 Python 3.9+ 与 `pandas`、`numpy`；其余只影响渲染或交叉
校验。`check_env.py --fix` 会打印缺什么。**BLOCKED 就是停下修环境——绝不绕过。**

## ⚡ 快速开始

```bash
# 0. 环境关卡
python scripts/check_env.py --json out/env.json --report out/env.md

# --- 分析这一半 ---
# 1. 这是什么数据？
python scripts/profile_data.py --input data.csv --out out/run --mechanism

# 2. 里面有什么？（完整扫描，FDR 受控）
python scripts/info_scan.py --input data.csv --outcome post_score --group arm \
    --id-columns participant_id --out out/run

# 3. 在诊断把关下，什么在预测结果？
python scripts/model_fit.py --input data.csv --outcome post_score \
    --predictors adherence --covariates age,baseline_score --out out/run

# 4. 表格与正文
python scripts/apa_tables.py --input data.csv --from-json out/run_model.json --out out/report
python scripts/report_builder.py --artifacts out --outcome post_score \
    --research-question "..." --hypothesis "..." --out out/final

# 5. 出版级图表，然后审计
python scripts/figures.py --input data.csv --group arm --outcome post_score \
    --model-json out/run_model.json --journal nature --out out/figs
python scripts/check_figure.py out/figs --journal nature \
    --spec out/figs/figures.json --strict      # PASS / WARN / FAIL

# --- 研究闭环 ---
# 6. 接下来该问什么？
python scripts/get_ideas.py --input data.csv --artifacts out --outcome post_score \
    --goal explain --out out/ideas

# 7. 把选定的想法变成可判断的计划
python scripts/plan_analysis.py new --ideas out/ideas.json --select I1 \
    --data data.csv --out analyses/equivalence/plan.md

# 8. 执行（分析代码、已知答案校验、台账）

# 9. 证明跑过了，再下结论
python scripts/plan_analysis.py gate --plan analyses/equivalence/plan.md \
    --artifacts analyses/equivalence/outputs
python scripts/plan_analysis.py conclude --plan analyses/equivalence/plan.md \
    --artifacts analyses/equivalence/outputs --out analyses/equivalence/conclusion.md
```

每个脚本都能独立运行并打印 Markdown 报告（`--help` 看选项）。输入支持 CSV、TSV、Parquet、
Excel、JSON、Stata、SPSS。

## 📊 出版级图表

图表的问题很少出在绘图调用上——而是藏住五个点的均值柱、凭空造出关系的双 y 轴、存成 JPEG 的
线稿、按 7 in 画好再塞进 3.5 in 栏宽直到 8 pt 标签变 4 pt 的图。所以这一步是关卡：

- **精确印刷尺寸**——`figure_size(journal, span)`：Nature 单栏 3.50 / 1.5 栏 4.72 / 双栏 7.20 in
- **矢量优先**——PDF + SVG + PNG；JPEG 直接拒绝并说明；`pdf.fonttype = 42`
- **色盲安全**——Okabe-Ito 调色板**外加**线型/标记冗余，并导出灰度副本
- **分布可见**——雨云图并印上 n；图注必须写明 n 与误差类型
- **可审计**——`check_figure.py` 在 Type 3 字体、缺 DPI、宽度不符、图注缺失上判 FAIL

期刊预设：nature · science · ieee · elsevier · pnas · chinese · general；中文排版
`--lang zh --serif-zh`。没有 matplotlib 时这一步照跑，写出一份精确的图表规格。

## 🗂 项目结构

| 路径 | 是什么 |
|---|---|
| `SKILL.md` | 路由器：原则、入口、阶段 A–K、方法选择表 |
| `references/` | 18 篇深度参考，按需加载 |
| `scripts/` | 13 个可运行工具 + 自包含的 numpy 统计引擎 |
| `assets/` | 12 个模板：想法、计划、台账、结论、报告、数据字典、QA、稿件 |
| `tests/` | scipy/statsmodels 交叉校验、17 段冒烟测试、演示数据生成器 |
| `examples/` | 演示数据集上的真实输出 |
| `evals/` | 14 条带断言的提示词，用于"有 skill / 无 skill"对照 |

## 📚 参考文档

- **分析之前：** `environment-setup.md` · `profiling-and-quality.md` ·
  `information-extraction-ladder.md`（九级阶梯）
- **选方法与拟合：** `methods-index.md` · `modeling-and-diagnostics.md` ·
  `study-design-and-power.md`
- **因为设计决定能说什么：** `causal-inference.md` · `longitudinal-multilevel-survival.md` ·
  `psychometrics.md` · `multivariate-and-segmentation.md`
- **业务问题：** `business-analytics.md`（指标、队列、漏斗、A/B、根因）
- **报告：** `statistical-reporting-apa.md` · `publication-figures.md`（18 个陷阱、图注契约）·
  `visualization-and-narrative.md` · `documentation-and-qa.md`
- **闭环：** `ideation-get-ideas.md`（13 个生成器）· `plan-and-execute.md`（计划、台账、裁定、
  结论）· `software-recipes.md`（Python + R）

## 🧪 验证

```bash
python tests/validate_against_scipy.py   # 约 120 项检查，需 scipy + statsmodels
python tests/smoke_test.py               # 17 段，只需 pandas + numpy
```

`check_env.py` 会先用 **12 个解析解已知值**证明引擎是对的（`norm_cdf(0) = .5`、OLS 复原
`y = 2 + 3x`、d = .5 时 G*Power 的 64/组），所以一个算错数的引擎过不了预检。

冒烟测试会埋进哨兵值、MCAR/MAR 缺失、重复行、常数列、大小写不一致的类别、派生变量、嵌套聚类
和重偏态结局，然后断言：画像器全都找得到、干净列*不*被误报、FDR 存活项不超过原始显著项、模型
切换到稳健标准误、样本量对上 G*Power、派生得分绝不被当作自身结局的预测变量、关卡拦住未执行的
计划、结论每条主张都引用产物。它还检查图宽、JPEG/缺 DPI 被拒、图注告警、无 matplotlib 时的
降级，以及坏解释器给出 `BLOCKED`。

## 🧠 设计原则

- **方法跟着数据走，不跟着偏好走**——请求决定要回答什么，从不决定怎么回答。
- **搜索必须声明并校正**——每个测过的配对都报告；原始显著与 FDR 的落差就是搜索的代价，
  所以也报告。
- **诊断会改变输出**——Breusch-Pagan 或 RESET 没过，报告的标准误就得变。
- **零结果自带信息**——永远带区间与最小可检测效应。
- **不越过已验证的东西主张**——批准的想法、批准的计划、通过的关卡，三者缺一不可。

## 🎨 标签

`insight` `data-analysis` `statistical-analysis` `statistics` `research` `research-tools` `skill`
`agent-skill` · `deepseek` `deepseek-harness` `python` · `causal-inference` `data-science`
`data-visualization` `reproducibility` `reproducible-research` · `apa` `psychometrics`
`multilevel-models` `survival-analysis`

## ⚖️ 许可证

MIT——见 [LICENSE](LICENSE)。正文、脚本、模板与示例均为本 skill 编写；有经典出处的技术只点出
方法名称，不复制原文。
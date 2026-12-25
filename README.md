# quant-hk-equity

## 第一次运行和复用快照

安装后如只检查离线逻辑，运行 `python -m pytest -q tests/test_research.py`（需安装开发测试依赖）。有现成行情时，跳过下方 fetch，从 preflight 开始。看到 software_preflight 为 pass 后，再用新的输出目录运行 run，并核对 report.html 和留出期净值。

**Quant Studio**　为 quant-hk-equity 选择安装了 quant-hk 命令的独立环境。hk-equity-daily 模板读取 QUANT_HK_SNAPSHOT 指向的目录，目录内需有 manifest.json。模板处理日频基线，独立分红场景另按下文安装。

|研究问题|输入要求|
|---|---|
|核对日线行情|按[快照契约](docs/DATA_CONTRACT.md)核查五位代码、币种、交易日和单位|
|v2 研究配置|financial 下显式给出 calendars、settlement_calendar_id、status、lifecycle、actions，无公司行动也提供空列表|
|复核分红到账|另备含时点和权益依据的场景文件，并使用 stack.dividend-scenario.lock|

香港证券市场日频研究仓：显式港股数据源、滞后一日信号、整手交易、双边费用、现金交收约束、训练/留出期划分和可核验账本。

本地笔记和未提交源码修改不会阻止研究或标准结果导出。记录中的Git提交号表示基础版本；实际Python源码哈希保存在`study.json`和标准结果配置的`source_hashes`中。

首版及现有真实样本是**探索性价格收益研究**。真实行情已接入，完整公司行动与历史业务规则尚未完成真实验收，不构成可投资回测认证。研究范围是当前观察名单，不是历史全市场股票池。`quant-hk-study/v2`配置另外支持输入驱动的分红、拆股、生命周期、交易状态和分用途交收日历；代码支持不代表现有真实样本已经补齐这些证据。

[首次真实研究与验收证据](evidence/20260926/README.md)：5只证券、307个交易日，独立安装与双版本CI通过，训练/留出期、基准和成本情景已运行。

## 安装与运行

Python3.11+，在虚拟环境内运行。`requirements.lock`固定外部依赖，`stack.lock`固定共享仓库提交。内部仓库使用经过本项目测试的提交组合，显式覆盖它们各自旧发布版的Git依赖固定值。

```sh
python -m pip install -r requirements.lock
python -m pip install --no-deps -r stack.lock
python -m pip install -e . --no-deps
quant-hk fetch --config configs/baseline.json --snapshot data/hk-snapshot
quant-hk preflight --config configs/baseline.json --snapshot data/hk-snapshot
quant-hk run --config configs/baseline.json --snapshot data/hk-snapshot --output outputs/baseline
```

fetch 的目标快照目录和 run 的结果目录必须不存在。preflight 与 run 读取已有快照，重复研究只需更换结果目录。供应商失败会留下失败清单，不能自动改源或填充价格。原始供应商返回、标准行情、日历和哈希保存在本地`data/`，不发布到GitHub。

### 软件分红场景

分红场景使用独立的`stack.dividend-scenario.lock`，默认研究环境及`stack.lock`保持冻结。必须在新虚拟环境安装场景栈；运行时会把实际导入的关键API绑定到对应分发的RECORD文件、可用文件摘要和Git提交；editable安装还要求导入文件属于干净HEAD中的跟踪文件，并把实际源码字节直接与HEAD blob比较，仅将Python源码的LF与CRLF换行视为等价。无法证明依赖身份时失败关闭。

```sh
python -m pip install -r requirements.lock
python -m pip install --no-deps -r stack.dividend-scenario.lock
python -m pip install --no-deps -e .
quant-hk dividend-scenario \
  --config configs/baseline.json \
  --snapshot data/hk-snapshot \
  --scenario inputs/dividend-scenario.json \
  --output outputs/dividend-scenario
```

`quant-hk-dividend-scenario/v1`输入绑定研究配置和快照清单SHA-256，并显式提供`as_of`、QDK`DividendLifecycle`、权益日持仓依据、PIT汇率、到期未到账证据及同刻事件顺序。`source_record_sha256`必须等于该生命周期规范化QDK记录的`fingerprint()`，用于发现输入记录改变；`source_reference`只归档调用方提供的外部定位，不验证公告真实性或发布时间。权益证据必须在除权时点可得；账户在首个留出期开盘建立，因此更早的权益不作历史回填。支付已到期但没有实际付款记录时，必须提供精确绑定账户、分红和`as_of`的`not_received`证据；它不能与同一账户和分红的实际到账事实并存。

候选选择只读取原始价格训练期，按训练期Sharpe最高且名称字典序打破平局。分红与留出期价格不能改变选择。随后以全局UTC时间线交织开收盘估值、调仓、T+2交收、分红三阶段和PIT汇率；外币分红进入对应币种资产，不自动成为可交易HKD。

场景栈保留 UTC 纳秒时间，覆盖 JSON 输入、事实可得性、PIT 汇率、三阶段入账和执行回放；晚于观察时点 1 纳秒的数据也会被拒绝。细于纳秒的输入明确报错，不截断。默认日频研究的 `stack.lock` 不随场景栈升级。

输出先发布可独立回放的QExec子产物，再写港股订单、成本、持仓、信号、日收益、时间线和执行状态，最后原子发布`scenario-manifest.json`。`validate_dividend_scenario_output(...)`从磁盘原始输入、配置、快照和QExec子产物重新执行，能拒绝连同旁车哈希一起篡改的结果。场景输出始终为`investable=false`、`rankable=false`、`market_admission_certified=false`；软件测试不代表真实公司行动数据认证。

## 实现与边界

|组件|责任|
|---|---|
|quant-data-kit.hong_kong|独立港股代码、原始日线、单位验证、XHKG日历、不可变快照|
|quant-factors|复用20日动量和波动率|
|quant-execution.hong_kong|FixedPoint成交和费用、ExactAccountLedger平衡账本、整手与现金约束|
|quant-hk-equity|观察名单、因果信号、候选研究、留出期比较与HTML报告|
|quant-lab|各子运行保留 `standard/v1`，同时导出 `standard/v2` 研究视图供校验与索引|

- 候选固定为20日动量、20日低波动；5个交易日调仓一次，上一交易日信号在次日开盘参考价执行。
- 训练期只按Sharpe选择候选，并先写入`selection.json`；留出期独立从现金开始，不用于调参。另有同池等权基准和双倍成本情景。
- 费用使用按日期限定的政策；印花税双向收取并向上取整至港元，其他费用分别舍入至港仙。佣金和滑点是显式研究假设，不代表券商报价。
- 当日买入允许当日卖出；卖出款在第二个交收日收盘释放。当前例子明确使用XHKG交易日代理交收日历，不能替代CCASS历史认证。
- 固定整手数来自核查日的港交所资料，历史运行中属于情景参数，不能冒充历史有效主表。数据缺口会终止研究。
- 日频参考价模型不实现竞价撮合、分价档、碎股、卖空或真实交易。通用QExec入口会拒绝将XHKG证券套入A股规则。
- 默认v1配置及已有真实案例输出价格收益；v2配置按所给分红/拆股权益构造信号总收益，现金到账单独记账，复杂行动仍受限制。两种配置的报告均为`investable=false`。

## 标准产物消费

在港股仓根目录运行以下命令，核验留出期结果并将它加入实验索引。

```sh
quant-lab validate --run-dir outputs/baseline/holdout
quant-lab scan --root outputs/baseline/holdout
quant-lab list
```

本仓 `stack.lock` 固定的 quant-lab 按子目录扫描。比较其他账户时，将 `holdout` 换成 `benchmark`、`double-cost` 或对应的训练目录。使用支持跳过汇总页的新版扫描器时，可直接运行 `quant-lab scan --root outputs/baseline`，再核对两组训练结果、留出期、基准和双倍成本共五条记录。

`standard/v2` 的 `profile=research` 包含净值、持仓、账户快照与暴露，标记为 `investable=false`、`rankable=false`。Report Hub 从索引定位产物后复核标准清单与哈希。逐笔成交、交收与现金明细见各子运行的原始账本。

v2保留全部原始绩效，并通过`backtest_stats`提供累计收益、252期年化收益、零无风险利率Sharpe和回撤；`measurement_basis`保留实际区间、HKD、来源及价格/公司行动收益口径。训练、留出、基准与双倍成本各自发布，不能跨区间直接排名。原配置随`study_config`保存，不重新计算或替换原研究结果。

## 验证

```sh
python -m ruff check src tests
python -m pytest -q

# 独立场景环境
python -m ruff check src tests scenario_tests
python -m pytest -q tests
python -m pytest -q scenario_tests --cov=quant_hk_equity.dividend_scenario --cov-branch
```

验证覆盖未来数据扰动不改变此前信号、交易日缺口、成本与现金约束、费用舍入、同日卖出、交收、幂等、账本平衡、冻结输入和训练/测试隔离。

见[研究记录](docs/RESEARCH.md)、[实施验收](docs/IMPLEMENTATION.md)及[数据契约](docs/DATA_CONTRACT.md)。

# quant-hk-equity

只做研究，不发送真实订单。数据读取不使用临时脚本。

- 港股代码、HKD单位、日历和费用从quant-data-kit/quant-execution复用。
- 策略信号只能使用上一交易日及以前的数据，禁止同日收盘信号按同日开盘成交。
- 当前观察名单不是历史全市场股票池；价格收益不是含分红总收益。
- 缺少公司行动、PIT主表、历史停牌/退市证据时，禁止标记为可投资或认证回测。
- 不修改已冻结的输入/输出；失败保留证据，供应商选择必须显式。
- 验证：python -m ruff check src tests；python -m pytest -q。

## 复用现有证据

- 使用 README 的 requirements.lock 和 stack.lock 安装日频基线。分红场景使用新环境与 stack.dividend-scenario.lock。
- 现有快照先运行 quant-hk preflight，查看软件预检和数据边界。只有首次采集执行 fetch，输出另用新目录。
- 变更配置时核对 research.py 的 validate_config 以及 tests/test_research.py 中时间、停牌和权益测试。Studio 模板 hk-equity-daily 调用控制台命令，应检查解释器旁的 quant-hk。

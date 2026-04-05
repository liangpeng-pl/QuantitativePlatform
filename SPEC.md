# 量化交易平台 - 技术规格文档

## 1. 项目目标

- 项目名称: Quantitative Trading Platform
- 项目类型: A 股主板量化研究、信号生成、历史回测、参数优化与后续实盘扩展平台
- 核心目标: 建立一套可配置、可回测、可前端调参、可逐步接入强化学习的量化交易系统

## 2. 架构原则

- 高内聚、低耦合
- 规则策略与强化学习策略并存
- 回测与实时运行共用核心策略接口
- 参数配置化，避免策略逻辑硬编码
- 通过规格文档约束模块边界、输入输出与演进方式

## 3. 核心业务链路

系统主链路分为以下阶段:

1. 数据采集: 拉取股票列表、历史日线、实时行情、市值与资金流等数据
2. 特征计算: 计算均线、月线特征、局部低点、区间整理、资金流、协方差等特征
3. 股票池构建: 根据市场范围、板块与市值过滤生成可交易股票池
4. 策略决策: 分离执行选股、买入、卖出、持仓与仓位管理逻辑
5. 风控过滤: 对订单或信号进行市场环境、仓位、止损等约束
6. 回测仿真: 在历史数据上执行策略、计算成交与持仓演化
7. 评估分析: 输出收益、风险、回撤、交易统计与基准对比
8. 服务输出: 通过 CLI、API 与前端提供配置、运行与结果展示能力

## 4. 分层架构

### 4.1 app 层

- 职责: CLI 入口、依赖组装、应用服务编排
- 约束: 不实现选股规则、交易规则和特征计算

### 4.2 core 层

- 职责: 核心领域模型、抽象接口、配置契约
- 约束: 不直接依赖 AkShare、SQLite、企业微信等具体实现

### 4.3 infra 层

- 职责: 数据库、配置加载、通知、仓储适配
- 约束: 不承载策略逻辑

### 4.4 data 层

- 职责: 数据接入、股票池候选范围、特征工程、状态构建
- 约束: 只负责数据与特征，不直接做买卖决策

### 4.5 strategy 层

- 职责: 规则量化主链路
- 组成:
  - selector: 决定选什么股票
  - entry_rule: 决定什么时候买
  - exit_rule: 决定什么时候卖
  - holding_rule: 决定持仓时间约束
  - position_sizer: 决定买多少
  - risk_control: 决定信号或订单是否允许执行

### 4.6 backtest 层

- 职责: 历史仿真、撮合、参数优化、基准比较
- 约束: 使用统一策略接口，不能内嵌独立的一套策略判定实现

### 4.7 evaluation 层

- 职责: 收益风险分析、图表与报告输出

### 4.8 execution 层

- 职责: 模拟盘与实盘执行接口
- 约束: 与回测共用订单模型与策略输出

### 4.9 env / agents 层

- 职责: 强化学习环境、奖励函数、动作空间和智能体实现
- 说明: 该层作为扩展子系统接入，不替代现有规则策略主链路

### 4.10 api / ui 层

- 职责: 参数配置、任务提交、结果展示与策略模板管理
- 最小 API 能力应包括:
  - 组件目录查询
  - 默认策略模板查询
  - 策略模板校验
- 最小 UI 页面应包括:
  - dashboard 概览页
  - 策略模板编辑区
  - 信号与持仓视图
  - 快速回测表单与结果区
  - runtime 触发区
  - 全局错误与系统状态提示区

## 5. 推荐目录结构

```text
QuantitativePlatform/
├── src/
│   ├── app/
│   ├── core/
│   ├── infra/
│   ├── data/
│   ├── strategy/
│   ├── backtest/
│   ├── evaluation/
│   ├── execution/
│   ├── env/
│   ├── agents/
│   ├── api/
│   └── main.py
├── config/
├── data/
├── logs/
├── spec/
├── ui/
└── SPEC.md
```

## 6. 核心组件模型

### 6.1 股票池与信号组件拆分

策略必须拆分为以下可组合模块:

1. StockSelector: 生成候选股票集合
2. EntryRule: 基于候选股票生成买入信号
3. ExitRule: 基于当前持仓生成卖出信号
4. HoldingRule: 基于持仓天数或持仓状态决定继续持有或退出
5. PositionSizer: 根据资金、持仓数量和风险预算分配目标仓位
6. RiskControl: 对订单或信号进行约束过滤

### 6.2 StrategyPipeline

- 职责: 将 selector、entry_rule、exit_rule、holding_rule、position_sizer、risk_controls 串联起来
- 输出: 标准化订单或动作列表
- 要求: 回测、实时扫描和前端调参都必须复用该管线

### 6.3 RL 扩展组件

- StateBuilder: 负责将行情、技术指标、协方差矩阵、持仓向量拼接为状态向量
- ActionStrategy: 负责将智能体输出映射为权重或离散股数
- PortfolioEnv: 负责状态转移、奖励计算、交易成本与持仓更新
- BaseAgent: 统一 `train`、`predict`、`save_model` 接口

## 7. 当前基线策略映射

当前仓库中的规则策略属于 `selector + exit_rule + risk_control` 的混合实现，后续需逐步拆分。

当前基线规则:

1. 空头衰竭
2. 多头出现
3. 区间整理
4. 3 日内不创新低
5. 月 K 低位
6. 年线上方
7. 月线 10 日线上方
8. 近 20 日大单净流出
9. 近 3 年低点涨幅限制（可选）

当前基线退出条件:

1. 固定止盈
2. 固定止损
3. 动态止损
4. 持仓到期卖出
5. 分时增强卖出逻辑预留

## 8. 配置契约

### 8.1 全局运行配置

当前保留 `config/params.json` 作为全局默认参数来源。

### 8.2 策略模板配置

后续前端与后台统一使用策略模板配置，结构如下:

- 规范来源: `spec/contracts/strategy_config.md`
- 参数优化路径规范: `spec/contracts/parameter_paths.md`
- 组件可选项与参数元数据应从 `StrategyRegistry.get_component_catalog()` 读取
- API 层应至少暴露:
  - `GET /health`
  - `GET /health/details`
  - `GET /system/dashboard`
  - `GET /strategies/catalog`
  - `GET /strategies/default`
  - `POST /strategies/validate`
  - `POST /backtests/run`
  - `GET /signals`
  - `POST /signals/buy`
  - `POST /signals/sell`
  - `GET /positions`
  - `POST /runtime/scan`
  - `POST /runtime/daily-trade`

`POST /backtests/run` 的响应结果应优先输出以下结构:

- `summary`: 回测摘要指标
- `equity_curve`: 净值曲线数组
- `trades`: 交易记录数组
- `meta`: 原始结果元信息

API 的统一响应 envelope 应为:

- `success`: 布尔值
- `message`: 状态描述
- `errors`: 错误列表
- `data`: 业务数据
- `timestamp`: 响应时间

`GET /system/dashboard` 应至少聚合以下字段:

- `health`
- `catalog`
- `default_strategy`
- `summary_counts`

```json
{
  "name": "baseline_v1",
  "universe": {
    "main_board_only": true,
    "exclude_st": true,
    "exclude_kcb": true,
    "exclude_bj": true,
    "min_market_cap": 30,
    "max_market_cap": 500
  },
  "selector": {
    "type": "baseline_selector",
    "params": {
      "min_rule_count": 5,
      "require_above_ma250": true,
      "require_monthly_ma10": true,
      "require_big_order_outflow": false,
      "enable_3y_low_rise_limit": false
    }
  },
  "entry_rule": {
    "type": "signal_entry",
    "params": {}
  },
  "exit_rule": {
    "type": "fixed_exit",
    "params": {
      "stop_loss_pct": 10.0,
      "take_profit_pct": 25.0,
      "enable_trailing_stop": true
    }
  },
  "holding_rule": {
    "type": "max_holding_days",
    "params": {
      "holding_days": 30
    }
  },
  "position_sizer": {
    "type": "fixed_slots",
    "params": {
      "max_positions": 10,
      "position_ratio": 0.1
    }
  },
  "risk_controls": [
    {
      "type": "market_breadth_filter",
      "params": {
        "enabled": true,
        "rise_fall_ratio_threshold": 1.5
      }
    }
  ],
  "backtest": {
    "initial_capital": 1000000,
    "commission_rate": 0.001,
    "slippage_rate": 0.0
  }
}
```

## 9. 数据契约

### 9.1 现有数据库表

#### stocks

- `code`
- `name`
- `market`
- `list_date`
- `total_shares`
- `dividend_yield`

#### daily_data

- `code`
- `date`
- `open`
- `high`
- `low`
- `close`
- `volume`
- `amount`

#### stock_pool

- `code`
- `name`
- `enter_date`
- `reason`

#### positions

- `code`
- `buy_date`
- `buy_price`
- `quantity`
- `stop_loss_price`

#### signals

- `code`
- `signal_date`
- `signal_type`
- `price`
- `reason`

#### backtest_results

- `test_name`
- `start_date`
- `end_date`
- `total_trades`
- `win_rate`
- `total_return`
- `params`

## 10. 回测与评估约束

- 回测必须与实时策略使用同一套策略接口
- 回测必须支持股票池输入、持仓演化、成交成本和基准比较
- 评估结果至少包括:
  - 累计收益
  - 年化收益
  - 年化波动
  - 最大回撤
  - 夏普比率
  - 胜率
  - 盈亏比
  - 交易笔数

## 11. 当前已知限制

- 近 20 日大单净流出依赖 AkShare 资金流接口
- 历史市值过滤使用“总股本 x 历史收盘价”近似，不等同真实逐日股本
- 当前回测引擎内部仍有部分策略逻辑重复实现，后续需迁移到统一策略管线
- 当前尚未提供前端控制台与 API 服务层
- 当前尚未接入论文中的完整 RL 环境与智能体

## 12. 重构路线

### 第一阶段: 接口定型

- 新增 `core/interfaces`
- 新增 `core/config/strategy_schema`
- 新增 `strategy/pipeline`
- 保持现有功能可运行

### 第二阶段: 策略拆分

- 将 `selection.py` 拆分为 `feature_engineer`、`selectors`、`entry_rules`、`exit_rules`
- 将 `market_env.py` 拆分为 `risk_controls` 与退出增强模块

### 第三阶段: 回测对齐

- 让 `backtest/engine.py` 改为依赖 `StrategyPipeline`
- 将绩效统计迁移至 `evaluation/evaluator.py`

### 第四阶段: 服务化

- 新增 API 层
- 新增前端调参界面
- 支持策略模板管理、异步回测任务和结果展示

### 第五阶段: RL 扩展

- 新增 `state_builder`
- 新增 `portfolio_env`
- 新增 `action_strategies`
- 新增 `agents`

## 13. 常用命令

下载股本数据:

```bash
python download_shares.py
```

运行回测:

```bash
python src/main.py backtest --start 2016-01-01 --end 2026-03-28
```

参数优化:

```bash
python src/main.py optimize --start 2016-01-01 --end 2026-03-28 --workers 4
```

恢复损坏数据库:

```bash
python recover_db.py
```

校验恢复后的数据库:

```bash
python verify_db.py --db data/quant_recovered.db
```

重建选股池:

```bash
python rebuild_pool.py --db data/quant_recovered.db --start 2016-01-01 --end 2026-03-28
```

一键恢复系统:

```bash
python repair_system.py --start 2016-01-01 --end 2026-03-28
```

重建 stocks 表:

```bash
python rebuild_stocks.py --db data/quant_recovered.db
```

启动 API 服务:

```bash
python run_api.py --host 127.0.0.1 --port 8000
```

安装最小运行依赖:

```bash
pip install -r requirements.txt
```

## 14. 规格管理要求

- 稳定的领域边界、配置结构和结果结构必须先写入规格，再实施代码变更
- 任何新增策略组件都应实现 `core/interfaces` 中的标准接口
- 任何回测输出格式变更都应同步更新规格文档
- 任何前端可配置参数都应来自可序列化的配置结构，而不是散落的代码常量
- 任何参数优化键都必须遵循参数路径契约，优先使用组件路径而不是新增裸配置键

# 掘金量化(GoldMiner) API 文档

> 来源：掘金量化 Python SDK (gm-3.0.183)
> 时间：2025-03-13

## 一、简介

掘金量化(GoldMiner)是一个专业的量化交易平台，提供完整的量化交易API，支持股票、期货、期权、基金、债券等多种金融产品的交易和数据获取。

### 主要特点
- 支持实盘交易和回测模式
- 提供丰富的行情数据订阅和查询接口
- 支持多种交易类型（普通交易、融资融券、IPO、基金、债券等）
- 提供期权定价和 Greeks 计算工具

---

## 二、安装与初始化

### 安装SDK
```bash
pip install gm
```

### 设置Token
```python
from gm.api import *

# 设置用户token进行身份认证
set_token('your_token_here')
```

### 运行策略
```python
run(strategy_id='strategy_id', 
    filename='strategy.py',
    mode=MODE_BACKTEST,  # 或 MODE_LIVE
    backtest_start_time='2024-01-01 09:30:00',
    backtest_end_time='2024-12-31 15:00:00')
```

---

## 三、行情数据API

### 3.1 订阅行情

#### subscribe - 订阅行情
```python
subscribe(symbols, frequency=None, count=0, wait_group=False, 
          wait_group_timeout='10s', unsubscribe_previous=False, 
          fields=None, format="df")
```
**参数说明：**
- `symbols`: 股票代码，支持字符串(逗号分隔)或列表
- `frequency`: 频率，如 'tick', '1d', '1m', '5m' 等
- `count`: 数据滑窗大小
- `wait_group`: 是否等待全部相同频度的symbol到齐再触发on_bar
- `format`: 数据格式，可选 'df'(DataFrame), 'row', 'col'

**示例：**
```python
# 订阅tick数据
subscribe(['SHSE.600000', 'SZSE.000001'], frequency='tick', count=100)

# 订阅分钟K线
subscribe('SHSE.600000', frequency='1m', count=50)
```

#### unsubscribe - 取消订阅
```python
unsubscribe(symbols, frequency='1d')
```

### 3.2 实时行情查询

#### current - 查询当前行情快照
```python
current(symbols, fields='', include_call_auction=False)
```
返回tick数据列表，包含字段：
- `symbol`: 代码
- `open`: 开盘价
- `high`: 最高价
- `low`: 最低价
- `price`: 最新价
- `cum_volume`: 累计成交量
- `cum_amount`: 累计成交额
- `quotes`: 买卖盘报价

#### current_price - 查询最新价格
```python
current_price(symbols)
```

#### last_tick - 查询最新tick
```python
last_tick(symbols, fields="", include_call_auction=False)
```

### 3.3 历史数据查询

#### history - 查询历史数据
```python
history(symbol, frequency, start_time, end_time, fields=None, 
        skip_suspended=True, fill_missing=None, adjust=ADJUST_NONE)
```

#### history_n - 查询最近N条历史数据
```python
history_n(symbol, frequency, count, end_time=None, fields=None)
```

**adjust参数说明：**
- `ADJUST_NONE`: 不复权
- `ADJUST_PREV`: 前复权
- `ADJUST_POST`: 后复权

### 3.4 财务数据查询

#### get_fundamentals - 查询基本面数据
```python
get_fundamentals(table, symbols, start_date, end_date, fields=None)
```

#### get_fundamentals_n - 查询最近N条基本面数据
```python
get_fundamentals_n(table, symbols, count, end_date=None, fields=None)
```

### 3.5 其他数据查询

```python
# 获取交易日历
get_trading_dates(exchange, start_date, end_date)
get_next_trading_date(date)
get_previous_trading_date(date)

# 获取行业/概念信息
get_industry(symbols)
get_concept(symbols)
get_constituents(index_symbol)

# 获取合约信息
get_instruments(symbols)
get_instrumentinfos(symbols)
get_history_instruments(symbols, start_date, end_date)

# 获取分红送股信息
get_dividend(symbols, start_date, end_date)

# 获取连续合约
get_continuous_contracts(symbol)
```

---

## 四、交易API

### 4.1 普通交易

#### 下单接口
```python
# 按数量下单
order_volume(symbol, volume, side, order_type, position_effect, price=0)

# 按金额下单
order_value(symbol, value, side, order_type, position_effect, price=0)

# 按百分比下单
order_percent(symbol, percent, side, order_type, position_effect, price=0)

# 批量下单
order_batch(orders)
```

**参数说明：**
- `side`: 买卖方向，`OrderSide_Buy` 或 `OrderSide_Sell`
- `order_type`: 订单类型
  - `OrderType_Limit`: 限价单
  - `OrderType_Market`: 市价单
  - `OrderType_Stop`: 止损单
- `position_effect`: 开平仓标志
  - `PositionEffect_Open`: 开仓
  - `PositionEffect_Close`: 平仓
  - `PositionEffect_CloseToday`: 平今
  - `PositionEffect_CloseYesterday`: 平昨

#### 目标持仓/市值
```python
# 目标持仓量
order_target_volume(symbol, target_volume, side, order_type, price=0)

# 目标持仓市值
order_target_value(symbol, target_value, side, order_type, price=0)

# 目标持仓比例
order_target_percent(symbol, target_percent, side, order_type, price=0)
```

#### 撤单
```python
order_cancel(order_id)           # 撤销指定订单
order_cancel_all()               # 撤销所有未完成订单
```

#### 平仓
```python
order_close_all()                # 平掉所有持仓
```

### 4.2 查询接口

```python
# 获取订单
get_orders(order_id=None)
get_unfinished_orders()

# 获取成交回报
get_execution_reports()

# 获取资金
get_cash()

# 获取持仓
get_position(symbol=None, side=None)
```

### 4.3 融资融券

```python
# 获取可融资标的
credit_get_borrowable_instruments()

# 获取可充抵保证金证券
credit_get_collateral_instruments()

# 融资买入
credit_buying_on_margin(symbol, volume, price=0)

# 融券卖出
credit_short_selling(symbol, volume, price=0)

# 买券还券
credit_repay_share_by_buying_share(symbol, volume, price=0)

# 直接还券
credit_repay_share_directly(symbol, volume)

# 现金还款
credit_repay_cash_directly(amount)

# 卖券还款
credit_repay_cash_by_selling_share(symbol, volume, price=0)

# 担保品转入/转出
credit_collateral_in(symbol, volume)
credit_collateral_out(symbol, volume)
```

### 4.4 基金交易

```python
# 基金申购
fund_buy(symbol, volume, price=0)

# 基金赎回
fund_redemption(symbol, volume)

# ETF申购
fund_etf_buy(symbol, volume)

# ETF赎回
fund_etf_redemption(symbol, volume)

# 基金认购
fund_subscribing(symbol, volume, price=0)
```

### 4.5 债券交易

```python
# 债券逆回购
bond_reverse_repurchase_agreement(symbol, volume, price=0)

# 可转债转股
bond_convertible_call(symbol, volume)

# 可转债回售
bond_convertible_put(symbol, volume)

# 可转债回售撤销
bond_convertible_put_cancel(symbol)
```

### 4.6 IPO新股

```python
# 申购新股
ipo_buy(symbol, volume)

# 获取申购额度
ipo_get_quota()

# 获取新股信息
ipo_get_instruments()

# 获取配号信息
ipo_get_match_number()
```

---

## 五、期权API

### 5.1 期权交易

```python
# 行权
option_exercise(symbol, volume)

# 备兑开仓
option_covered_open(symbol, volume)

# 备兑平仓
option_covered_close(symbol, volume)

# 组合策略
option_comb(symbol, volume, comb_info)
option_comb_by_comb_info(comb_info)
option_sep(symbol, volume)
option_sep_by_comb_pos(comb_pos)

# 获取组合信息
option_get_comb_info(comb_id)
option_get_comb_pos()

# 预计算可卖开保证金
option_preorder_sell_margin(symbols)

# 预计算可卖开数量
option_preorder_valid_volume(symbol, side, order_type, price=0)
```

### 5.2 期权数据查询

```python
# 获取期权合约
option_get_symbols_by_exchange(exchange, underlying_symbol=None)
option_get_symbols_by_in_at_out(underlying_symbol, in_at_out)
option_get_delisted_dates(symbol)
option_get_exercise_prices(underlying_symbol)

# 获取到期剩余天数
get_expire_rest_days(symbol)
```

### 5.3 期权计算

```python
# 计算期权理论价格
option_calculate_price(underlying_price, strike_price, time_to_maturity, 
                       risk_free_rate, volatility, option_type)

# 计算 Greeks
option_calculate_greeks(underlying_price, strike_price, time_to_maturity,
                        risk_free_rate, volatility, option_type)

# 计算隐含波动率
option_calculate_iv(underlying_price, strike_price, time_to_maturity,
                    risk_free_rate, option_price, option_type)

# 计算历史波动率
option_calculate_hv(symbol, start_date, end_date)

# 计算波动率曲面
option_calculate_ivsurface(underlying_symbol, trading_date)

# 单独计算 Greeks
option_calculate_delta(...)
option_calculate_gamma(...)
option_calculate_vega(...)
option_calculate_theta(...)
option_calculate_rho(...)
```

---

## 六、算法交易

```python
# 智能重排算法单
algo_smart_reorder(symbol, side, volume, algo_params)

# 撤销智能重排单
algo_smart_reorder_cancel(algo_order_id)

# 算法下单
algo_order(symbol, side, volume, algo_type, algo_params)

# 批量算法下单
algo_order_batch(orders)

# 撤销算法单
algo_order_cancel(algo_order_id)

# 暂停/恢复算法单
algo_order_pause(algo_order_id, pause=True)

# 查询算法单
get_algo_orders(algo_order_id=None)
get_algo_child_orders(algo_order_id)
```

---

## 七、定时任务与事件

### 7.1 定时任务
```python
# 设置定时任务
schedule(schedule_func, date_rule, time_rule)

# 示例：每天9:30执行
schedule(my_func, date_rule='1d', time_rule='09:30:00')
```

### 7.2 定时器
```python
# 设置定时器
timer(interval, timer_func)

# 停止定时器
timer_stop(timer_id)
```

---

## 八、回调函数

在策略中需要实现以下回调函数来处理各种事件：

```python
def on_init(context):
    """策略初始化，启动时执行一次"""
    pass

def on_tick(context, tick):
    """收到tick数据时触发"""
    pass

def on_bar(context, bars):
    """收到bar数据时触发"""
    pass

def on_order(context, order):
    """订单状态变化时触发"""
    pass

def on_execution_report(context, execrpt):
    """收到成交回报时触发"""
    pass

def on_trade(context, trade):
    """成交时触发"""
    pass

def on_account_status(context, account_status):
    """账户状态变化时触发"""
    pass

def on_error(context, error_code, error_msg):
    """发生错误时触发"""
    pass

def on_backtest_finished(context, indicator):
    """回测结束时触发"""
    pass
```

---

## 九、枚举常量

### 订单状态
```python
OrderStatus_Unknown
OrderStatus_New
OrderStatus_PartiallyFilled
OrderStatus_Filled
OrderStatus_Canceled
OrderStatus_Rejected
OrderStatus_Suspended
```

### 订单类型
```python
OrderType_Unknown
OrderType_Limit        # 限价单
OrderType_Market       # 市价单
OrderType_Stop         # 止损单
OrderType_Limit_FAK    # 限价FAK
OrderType_Limit_FOK    # 限价FOK
```

### 订单有效期
```python
OrderDuration_Unknown
OrderDuration_FAK      # 立即成交剩余撤销
OrderDuration_FOK      # 立即全部成交否则撤销
OrderDuration_GFD      # 当日有效
OrderDuration_GTC      # 撤销前有效
```

### 证券类型
```python
SEC_TYPE_STOCK         # 股票
SEC_TYPE_FUND          # 基金
SEC_TYPE_INDEX         # 指数
SEC_TYPE_FUTURE        # 期货
SEC_TYPE_OPTION        # 期权
SEC_TYPE_BOND          # 债券
SEC_TYPE_BOND_CONVERTIBLE  # 可转债
```

### 运行模式
```python
MODE_LIVE      # 实盘模式
MODE_BACKTEST  # 回测模式
```

---

## 十、错误处理

```python
from gm.api import get_strerror

# 获取错误码对应的错误信息
error_msg = get_strerror(error_code)
```

---

## 十一、示例策略

```python
from gm.api import *

def on_init(context):
    """初始化策略"""
    # 设置token
    set_token('your_token')
    
    # 订阅行情
    subscribe(['SHSE.600000', 'SZSE.000001'], frequency='1d')
    
    # 设置定时任务
    schedule(rebalance, date_rule='1d', time_rule='09:31:00')

def on_bar(context, bars):
    """收到bar数据"""
    for bar in bars:
        print(f"代码: {bar['symbol']}, 收盘价: {bar['close']}")

def rebalance(context):
    """调仓逻辑"""
    # 等权买入所有订阅的股票
    symbols = ['SHSE.600000', 'SZSE.000001']
    target_percent = 1.0 / len(symbols)
    
    for symbol in symbols:
        order_target_percent(symbol, target_percent, OrderSide_Buy, 
                            OrderType_Market)

def on_execution_report(context, execrpt):
    """成交回报"""
    print(f"成交: {execrpt['symbol']}, 数量: {execrpt['volume']}")

# 运行策略
if __name__ == '__main__':
    run(strategy_id='test_strategy',
        filename='strategy.py',
        mode=MODE_BACKTEST,
        backtest_start_time='2024-01-01 09:30:00',
        backtest_end_time='2024-12-31 15:00:00')
```

---

## 十二、注意事项

1. **Token安全**：不要在代码中硬编码token，建议使用环境变量或配置文件
2. **频率限制**：注意API调用频率限制，避免触发限流
3. **错误处理**：重要操作建议添加错误处理逻辑
4. **数据订阅**：订阅行情后记得在策略结束时取消订阅
5. **回测与实盘**：回测和实盘模式的API调用基本一致，但回测有历史数据限制

---

## 参考链接

- 掘金量化官网：https://www.myquant.cn
- Python SDK版本：3.0.183

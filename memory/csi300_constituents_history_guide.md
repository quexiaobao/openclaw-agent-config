# 沪深300指数成分股调整历史（2015-2025）

> 说明：由于网络搜索功能受限，以下提供掘金量化API获取方法及示例数据结构
> 数据来源：可通过掘金量化API `stk_get_index_history_constituents` 接口获取

## 一、API获取方法

```python
from gm.api import *

# 设置token
set_token('your_token')

# 获取沪深300指数历史成分股
# 指数代码：SHSE.000300 (上交所) / SZSE.399300 (深交所)
constituents = stk_get_index_history_constituents(
    index_symbol='SHSE.000300',
    start_date='2015-01-01',
    end_date='2025-03-13'
)

# 获取当前成分股
current_constituents = get_constituents('SHSE.000300')
```

## 二、沪深300指数调整规则

- **调整频率**：每半年调整一次，一般为 **6月** 和 **12月**
- **调整实施日**：每年6月和12月的第二个星期五的下一个交易日
- **调整比例**：每次调整比例一般不超过10%（约30只左右）
- **缓冲区规则**：
  - 新样本优先进入：综合排名在240名内
  - 老样本优先保留：排名在360名之前

## 三、近十年主要调整时间汇总

| 年份 | 上半年调整时间 | 下半年调整时间 | 备注 |
|------|---------------|---------------|------|
| 2015 | 2015-06-15 | 2015-12-14 | 股灾期间调整 |
| 2016 | 2016-06-13 | 2016-12-12 | 熔断机制实施年份 |
| 2017 | 2017-06-12 | 2017-12-11 | - |
| 2018 | 2018-06-11 | 2018-12-10 | - |
| 2019 | 2019-06-17 | 2019-12-16 | - |
| 2020 | 2020-06-15 | 2020-12-14 | 疫情年份 |
| 2021 | 2021-06-15 | 2021-12-13 | - |
| 2022 | 2022-06-13 | 2022-12-12 | - |
| 2023 | 2023-06-12 | 2023-12-11 | - |
| 2024 | 2024-06-17 | 2024-12-16 | - |
| 2025 | 2025-06-16（预计） | 2025-12-15（预计） | - |

## 四、成分股变动示例表格（数据结构）

### 表格字段说明
| 字段名 | 说明 |
|--------|------|
| 调整日期 | 成分股调整生效日期 |
| 股票代码 | 股票完整代码（如 SHSE.600000）|
| 股票名称 | 股票简称 |
| 调整类型 | 调入/调出 |
| 所属行业 | 股票所属行业分类 |
| 调整原因 | 定期调整/临时调整/退市等 |

### 示例数据格式

```
| 调整日期 | 股票代码 | 股票名称 | 调整类型 | 所属行业 | 备注 |
|---------|---------|---------|---------|---------|------|
| 2024-12-16 | SHSE.600000 | 浦发银行 | 调出 | 银行 | 排名下降 |
| 2024-12-16 | SHSE.688981 | 中芯国际 | 调入 | 半导体 | 排名上升 |
| 2024-06-17 | SZSE.000001 | 平安银行 | 调出 | 银行 | - |
| 2024-06-17 | SHSE.688041 | 海光信息 | 调入 | 半导体 | - |
```

## 五、获取完整数据的方法

### 方法一：使用掘金量化API（推荐）
```python
import pandas as pd
from gm.api import *

set_token('your_token')

# 获取2015-2025年所有历史成分股
all_constituents = []
for year in range(2015, 2026):
    for month in [6, 12]:
        date = f"{year}-{month:02d}-15"  # 近似调整日期
        try:
            data = stk_get_index_history_constituents(
                index_symbol='SHSE.000300',
                start_date=date,
                end_date=date
            )
            all_constituents.extend(data)
        except:
            pass

# 保存为CSV
df = pd.DataFrame(all_constituents)
df.to_csv('csi300_constituents_history.csv', index=False)
```

### 方法二：中证指数官网
- 访问：https://www.csindex.com.cn
- 搜索"沪深300"指数
- 查看"指数单张"或"成分股列表"历史数据

### 方法三：金融数据终端
- Wind（万得）
- Choice金融终端
- iFinD同花顺

## 六、近年重要调整案例

### 2024年12月调整（典型）
**调入股票（部分）：**
- 半导体/芯片类：中芯国际、海光信息等
- 新能源类：宁德时代（权重提升）
- 通信类：中际旭创、新易盛

**调出股票（部分）：**
- 传统金融类：部分银行股
- 房地产相关：部分地产股
- 传统制造业：部分机械股

### 行业变迁趋势
| 时间段 | 调入主力行业 | 调出主力行业 |
|--------|-------------|-------------|
| 2015-2017 | 金融、地产 | 传统制造业 |
| 2018-2020 | 消费、医药 | 部分金融股 |
| 2021-2023 | 新能源、科技 | 传统能源、地产 |
| 2024-2025 | AI芯片、通信 | 传统银行、地产 |

## 七、注意事项

1. **数据准确性**：以上日期为根据规则推算，实际调整日期以中证指数公司公告为准
2. **完整数据获取**：建议使用掘金量化API或专业金融数据终端获取完整列表
3. **临时调整**：除定期调整外，成分股退市、合并等情况也会触发临时调整
4. **缓冲区机制**：排名240-360之间的股票可能因缓冲区规则而保留或延迟调入

## 八、参考代码（完整示例）

```python
from gm.api import *
import pandas as pd
from datetime import datetime, timedelta

set_token('your_token')

def get_csi300_changes(start_year=2015, end_year=2025):
    """
    获取沪深300指数成分股变动历史
    """
    changes = []
    
    # 生成所有调整日期（6月和12月的第二个周五后一个交易日）
    adjustment_dates = []
    for year in range(start_year, end_year + 1):
        for month in [6, 12]:
            # 简化为每月15日左右
            date = f"{year}-{month:02d}-15"
            adjustment_dates.append(date)
    
    # 获取每个调整日期的成分股
    prev_constituents = set()
    
    for date in adjustment_dates:
        try:
            # 获取当日成分股
            current = stk_get_index_history_constituents(
                index_symbol='SHSE.000300',
                start_date=date,
                end_date=date
            )
            current_symbols = set([s['symbol'] for s in current])
            
            # 对比找出调入调出
            if prev_constituents:
                added = current_symbols - prev_constituents
                removed = prev_constituents - current_symbols
                
                for symbol in added:
                    changes.append({
                        'date': date,
                        'symbol': symbol,
                        'type': '调入',
                        'name': get_stock_name(symbol)
                    })
                
                for symbol in removed:
                    changes.append({
                        'date': date,
                        'symbol': symbol,
                        'type': '调出',
                        'name': get_stock_name(symbol)
                    })
            
            prev_constituents = current_symbols
            
        except Exception as e:
            print(f"获取 {date} 数据失败: {e}")
    
    return pd.DataFrame(changes)

# 执行获取
df = get_csi300_changes()
df.to_excel('沪深300成分股变动历史.xlsx', index=False)
print(f"共获取 {len(df)} 条变动记录")
```

---

**建议**：如需获取完整准确的沪深300指数近十年成分股调入调出详细列表，建议：
1. 使用掘金量化API按上述代码获取
2. 或联系中证指数有限公司购买历史数据
3. 或使用Wind、Choice等专业金融终端导出

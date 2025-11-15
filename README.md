# 📘 `stkSeries` — Stock Time-Series Analysis Toolkit

*A lightweight tool for market R² analysis, rolling R², residual plots, and diff comparison.*

一个用于股票时间序列分析的小型工具集（市场 R²、滚动 R²、残差分析、收益差分析）。

---

## 📁 Project Structure

```
.
├── stk.py          # Core class: stkSeries
├── main.ipynb      # Notebook: usage examples
└── test.ipynb      # Notebook: debugging & method testing
```

---

## 🔧 Installation

```bash
pip install yfinance pandas numpy matplotlib scikit-learn python-dateutil
```

---

# 🧩 Class Overview — `stkSeries`

`stkSeries` 基于 yfinance，可进行：

* 股票价格下载
* 市场 R² 分析（当前 R² + 历史滚动 R²）
* 残差图（Residual Plot）
* 股票 vs 指数收益差图（Diff Plot）

`stkSeries` provides tools for:

* stock data retrieval
* market R² regression & rolling R²
* residual analysis
* return difference visualization

---

# ⚙️ Initialization 参数

| 参数         | 类型  | 中文说明                | English Description |
| ---------- | --- | ------------------- | ------------------- |
| `code`     | str | 股票代码                | Stock ticker        |
| `start`    | str | 起始日期 (`YYYY-MM-DD`) | Start date          |
| `end`      | str | 结束日期 (`YYYY-MM-DD`) | End date            |
| `interval` | str | 时间间隔（如 `1h`, `1d`）  | Data interval       |

对象创建后包含：

* `self.data`: 含 OHLCV 的 DataFrame

---

# 📈 Methods 方法说明

---

## `r2_market(year=1, window=30)`

### 中文

计算股票相对以下指数的：

* 道琼斯 `^DJI`
* 标普500 `^GSPC`
* 纳斯达克 `^IXIC`
* QQQ
* 多因子组合（QQQ + NASDAQ + SP500）

输出 DataFrame，包括：

* `current_r2`: 当前 R²
* `mean_r2_h`: 历史滚动窗口 R² 均值
* `std_r2_h`: 历史滚动窗口 R² 标准差
* `percentile_h`: 当前 R² 在历史中的百分位

### English

Computes R² of the stock against:

* `^DJI`
* `^GSPC`
* `^IXIC`
* `QQQ`
* combined factors (QQQ + NASDAQ + SP500)

Returns a DataFrame including:

* current R²
* mean historical rolling R²
* std of historical rolling R²
* percentile ranking

---

## `residual_plot(features)`

### 中文

使用线性回归：
**股票收益 = 指数收益的线性组合 + 残差**

绘制：

* 残差折线图
* 残差散点图

### English

Fits a linear regression:

`stock return = β₁ x₁ + β₂ x₂ + ... + ε`

Produces:

* residual time-series line plot
* residual scatter plot

输入示例：

```python
['^GSPC', '^IXIC']
```

---

## `diff_plot(b)`

### 中文

绘制：
**股票收益 - 指数收益** 的时间序列 + 散点图。

### English

Plots:

`stock return − benchmark return`

as both line & scatter chart.

---

# ▶️ Example Usage

```python
from stk import stkSeries

tsla = stkSeries('TSLA', '2024-01-01', '2024-11-10', '1d')

# R² vs market indices
print(tsla.r2_market(year=1, window=30))

# residual analysis
tsla.residual_plot(['^GSPC', '^IXIC'])

# diff vs QQQ
tsla.diff_plot('QQQ')
```

---



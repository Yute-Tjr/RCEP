# RCEP 贸易数据分析项目 / RCEP Trade Data Analysis Project

[English Version Below](#english-version)

本项目对中国与其他 RCEP（区域全面经济伙伴关系协定）成员国之间的贸易关系进行了全面分析。项目采用引力模型方法，结合多种经济和政治因素来分析贸易流向。

## 项目概览 (Project Overview)

核心分析内容包含在 `rcep_data_analysis/rcep.ipynb` 中。项目涉及收集、清洗和合并多个来源的数据，构建覆盖 2018-2024 年期间的数据集。随后应用引力模型估算贸易潜力，并将实际贸易值与预测值进行比较。

## 目录结构 (Directory Structure)

*   **`rcep_data_analysis/`**: 包含主要分析笔记本 (`rcep.ipynb`) 和用于分析及建模的生成/处理后的 CSV 文件。
*   **`data_cleaning/`**: 存储预处理阶段生成的中间清洗数据集。
*   **`引力模型作业原始数据/`**: 包含作为分析源的原始输入数据集（Excel 和 CSV 文件）。

## 数据来源与处理 (Data Sources & Processing)

分析整合了以下 RCEP 国家的数据点：

1.  **贸易数据 (Trade Data)**：中国对 RCEP 伙伴国的出口数据（初级产品和加工产品）。
    *   *处理*：通过插值和均值填充处理缺失值（特别是 2024 年）。
2.  **GDP**: 国内生产总值数据。
    *   *处理*：基于 2018-2023 年数据，使用线性趋势外推 2024 年数值。
3.  **距离 (Distance)**：中国与伙伴国之间的地理距离（来自 CEPII）。
4.  **经济自由度 (Economic Freedom)**：衡量经济自由度的指数。
    *   *处理*：使用线性趋势预测 2024 年数值。
5.  **政治稳定性 (Political Stability)**：世界治理指标（6 个维度）。
    *   *处理*：使用 PCA（主成分分析）将 6 个指标降维为单一的“政治稳定性得分”。预测 2024 年数值。
6.  **人口 (Population)**：人口统计数据。

## 方法论：引力模型 (Methodology: Gravity Model)

本项目应用引力模型，基于经济规模、距离和其他促进/阻碍因素解释贸易流 ($Y_{jt}$)。

**回归公式：**

```math
ln(Y_{jt}) = \beta_0 + \beta_1 ln(GDP_i \times GDP_j) + \beta_2 ln(DIST_{ij}) + \beta_3 ln(POP_{jt}) + \beta_4 EFW_{jt} + \beta_5 WGI_{jt} + \beta_6 ASEAN_j + \beta_7 IncomeLevel_{jt}
```


其中：
*   $Y_{jt}$: 贸易额（中国对伙伴国 $j$ 在时间 $t$ 的出口）
*   $GDP$: 国内生产总值
*   $DIST$: 首都之间的距离
*   $POP$: 人口
*   $EFW$: 世界经济自由度指数
*   $WGI$: 政治稳定性得分（源自 PCA）
*   $ASEAN$: 东盟成员国虚拟变量
*   $IncomeLevel$: 收入水平分类虚拟变量

## 主要输出 (Key Outputs)

*   **`reg_df.csv`**: 用于回归分析的最终合并数据集。
*   **贸易潜力分析**: 计算 2024 年实际贸易额与预测贸易额的比率。
*   **可视化**:
    *   比较各国贸易潜力的雷达图。
    *   2023-2024 年出口额及占比汇总表。

## 如何运行 (How to Run)

1.  确保所有原始数据文件存在于 `引力模型作业原始数据/` 目录中。
2.  按顺序运行 Jupyter Notebook `rcep_data_analysis/rcep.ipynb`。
3.  笔记本将在 `rcep_data_analysis/` 目录下生成处理后的 CSV 文件并显示可视化结果。

---

<a name="english-version"></a>
# English Version

This project performs a comprehensive analysis of trade relations between China and other RCEP (Regional Comprehensive Economic Partnership) member countries. It utilizes a Gravity Model approach to analyze trade flows, incorporating various economic and political factors.

## Project Overview

The core analysis is contained in `rcep_data_analysis/rcep.ipynb`. The project involves collecting, cleaning, and merging data from multiple sources to build a dataset covering the period 2018-2024. A gravity model is then applied to estimate trade potential and compare actual trade values against predicted ones.

## Directory Structure

*   **`rcep_data_analysis/`**: Contains the main analysis notebook (`rcep.ipynb`) and the generated/processed CSV files used for analysis and modeling.
*   **`data_cleaning/`**: Stores intermediate cleaned datasets produced during the preprocessing stages.
*   **`引力模型作业原始数据/`**: Contains the raw input datasets (Excel and CSV files) used as the source for analysis.

## Data Sources & Processing

The analysis integrates the following data points for RCEP countries:

1.  **Trade Data**: China's export data to RCEP partners (Primary & Processed goods).
    *   *Processing*: Missing values (especially for 2024) are handled via interpolation and mean imputation.
2.  **GDP**: Gross Domestic Product data.
    *   *Processing*: 2024 values are extrapolated using linear trends based on 2018-2023 data.
3.  **Distance**: Geographical distance between China and partner countries (from CEPII).
4.  **Economic Freedom**: Indices measuring economic freedom.
    *   *Processing*: 2024 values are projected using linear trends.
5.  **Political Stability**: World Governance Indicators (6 dimensions).
    *   *Processing*: PCA (Principal Component Analysis) is used to reduce the 6 indicators into a single "Political Stability Score". 2024 values are projected.
6.  **Population**: Population statistics.

## Methodology: Gravity Model

The project applies a Gravity Model to explain trade flows ($Y_{jt}$) based on economic size, distance, and other facilitators/barriers.

**Regression Formula Used:**

```math
ln(Y_{jt}) = \beta_0 + \beta_1 ln(GDP_i \times GDP_j) + \beta_2 ln(DIST_{ij}) + \beta_3 ln(POP_{jt}) + \beta_4 EFW_{jt} + \beta_5 WGI_{jt} + \beta_6 ASEAN_j + \beta_7 IncomeLevel_{jt}
```


Where:
*   $Y_{jt}$: Trade value (China to partner $j$ at time $t$)
*   $GDP$: Gross Domestic Product
*   $DIST$: Distance between capitals
*   $POP$: Population
*   $EFW$: Economic Freedom of the World index
*   $WGI$: Political Stability score (PCA derived)
*   $ASEAN$: Dummy variable for ASEAN membership
*   $IncomeLevel$: Dummy variable for income level classification

## Key Outputs

*   **`reg_df.csv`**: The final merged dataset used for the regression analysis.
*   **Trade Potential Analysis**: Calculation of the ratio between Actual Trade and Predicted Trade for 2024.
*   **Visualizations**:
    *   Radar charts comparing trade potential across countries.
    *   Summary tables of export values and shares for 2023-2024.

## How to Run

1.  Ensure all raw data files are present in `引力模型作业原始数据/`.
2.  Run the Jupyter Notebook `rcep_data_analysis/rcep.ipynb` sequentially.
3.  The notebook will generate processed CSV files in the `rcep_data_analysis/` directory and display visualizations inline.

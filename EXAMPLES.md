# Pandas Skill Usage Examples

English | [简体中文](EXAMPLES_CN.md)

## Example 1: Complete Data Cleaning Workflow

假设你有一个包含销售数据的CSV文件 `sales_data.csv`，包含缺失值、重复行和异常值。

### 步骤1: 分析数据
```bash
python scripts/data_analyzer.py sales_data.csv -o analysis_report.json
```

查看报告了解数据质量问题。

### 步骤2: 清洗数据
```bash
python scripts/data_cleaner.py sales_data.csv cleaned_sales.csv \
    --standardize-columns \
    --remove-duplicates \
    --handle-missing median \
    --remove-outliers \
    --outlier-method iqr
```

### 步骤3: 验证结果
```bash
python scripts/data_analyzer.py cleaned_sales.csv -o final_report.json
```

对比前后报告，确认清洗效果。

---

## 示例2: 格式转换

### CSV转Excel
```bash
python scripts/data_transformer.py convert data.csv report.xlsx
```

### Excel转JSON
```bash
python scripts/data_transformer.py convert input.xlsx output.json
```

### 多格式转换
```bash
python scripts/data_transformer.py convert report.xlsx report.parquet
```

---

## 示例3: 数据过滤和筛选

### 按条件过滤
```bash
python scripts/data_transformer.py filter employees.csv \
    --query "age > 30 and department == 'Engineering'" \
    --output senior_engineers.csv
```

### 多条件过滤
```bash
python scripts/data_transformer.py filter sales.csv \
    --query "amount > 10000 and status in ['completed', 'shipped']" \
    --output high_value_sales.csv
```

---

## 示例4: 合并多个文件

### 垂直合并(追加行)
```bash
python scripts/data_transformer.py merge \
    january.csv february.csv march.csv \
    --output q1_sales.csv
```

### 按键合并(类似SQL JOIN)
```bash
python scripts/data_transformer.py merge \
    customers.csv orders.csv \
    --output customer_orders.csv \
    --how left \
    --on customer_id
```

---

## 示例5: 数据排序

### 单列排序
```bash
python scripts/data_transformer.py sort employees.csv \
    --by salary \
    --descending \
    --output sorted_by_salary.csv
```

### 多列排序
```bash
python scripts/data_transformer.py sort data.csv \
    --by department salary \
    --output sorted.csv
```

---

## 示例6: 选择特定列

```bash
python scripts/data_transformer.py select full_data.csv \
    --columns name email phone department \
    --output contact_list.csv
```

---

## 示例7: 组合多个操作

完整的数据处理管道:

```bash
# 1. 清洗原始数据
python scripts/data_cleaner.py raw_data.csv clean_data.csv \
    --standardize-columns \
    --remove-duplicates \
    --handle-missing mean

# 2. 过滤有效数据
python scripts/data_transformer.py filter clean_data.csv \
    --query "status == 'active'" \
    --output active_data.csv

# 3. 按重要性排序
python scripts/data_transformer.py sort active_data.csv \
    --by priority \
    --descending \
    --output final_data.csv

# 4. 转换为Excel报表
python scripts/data_transformer.py convert final_data.csv report.xlsx

# 5. 生成最终分析报告
python scripts/data_analyzer.py final_data.csv -o final_analysis.json
```

---

## 常见使用场景

### 场景1: 准备机器学习数据
```bash
# 清洗和标准化
python scripts/data_cleaner.py raw_features.csv \
    ml_ready_data.csv \
    --remove-duplicates \
    --handle-missing mean \
    --remove-outliers \
    --standardize-columns
```

### 场景2: 生成数据质量报告
```bash
python scripts/data_analyzer.py monthly_data.csv \
    --output quality_report.json \
    --format json
```

### 场景3: ETL流程
```bash
# Extract: 合并多个源
python scripts/data_transformer.py merge source1.csv source2.csv source3.csv \
    --output extracted.csv

# Transform: 清洗和过滤
python scripts/data_cleaner.py extracted.csv transformed.csv \
    --handle-missing median \
    --remove-duplicates

# Load: 转换为目标格式
python scripts/data_transformer.py convert transformed.csv final_output.parquet
```

---

## 技巧和提示

1. **总是备份原始数据**
2. **使用分析器了解数据**再进行清洗
3. **渐进式清洗**: 一次应用一个操作,验证结果
4. **保存中间结果**: 方便回溯和调试
5. **查阅参考文档**: `references/` 目录包含详细的pandas操作指南

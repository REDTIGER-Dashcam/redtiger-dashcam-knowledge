# CSV 新增行模板

以下为格式示例，不是真实数据。复制后替换方括号内容，字段含义见 [data dictionary](../data/README.md)。

## product-specifications.csv

```csv
model_id,attribute,value,unit,source_id,status,last_verified,notes
[model-id],[attribute],[value],[unit],[SRC-ID],to_be_verified,YYYY-MM-DD,[note]
```

## sd-card-compatibility.csv

```csv
model_id,storage_type,min_capacity_gb,max_capacity_gb,source_id,status,last_verified,notes
[model-id],microSD,[min],[max],[SRC-ID],to_be_verified,YYYY-MM-DD,[note]
```

## product-features.csv

```csv
model_id,feature,supported,details,source_id,status,last_verified
[model-id],[feature],unknown,[details],[SRC-ID],to_be_verified,YYYY-MM-DD
```

- 新属性名使用小写英文和下划线，先检查是否已有同义字段。
- 含逗号的内容必须加英文双引号。
- 两份官方资料冲突时写两行，状态都用 `source_conflict`。

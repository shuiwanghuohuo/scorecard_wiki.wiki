```python
correlation(data, flag_name, factor_name)
```
    ----------
    计算相关系数

    Remark
    (1) 适用于连续性指标、离散有序型指标
    (2) 适用于粗分类后的新指标(哑变量或者woe证据权重)
    (3) 如果指标中存在缺失值，剔除缺失值计算
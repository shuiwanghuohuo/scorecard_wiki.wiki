```python
from tool_box import tool
single_filter(data, not_in_list=[])
```
    计算指标的单一阈值

    Parameter Description
    ---------------------
    data/data_rdd : pandas.core.frame.DataFrame/pyspark.rdd.PipelinedRDD
        spark dataframe经过trans_rdd转换过的数据集

    Return
    ------
    result : 一个pandas dataframe 包括了每个特征的变量名,单一阈值

```python
from tool_box import tool
single_filter(data, not_in_list=[])
```
# 1.线上单一阈值   
    计算指标的单一阈值

    Parameter Description
    ---------------------
    data_rdd : pyspark.rdd.PipelinedRDD
        spark dataframe经过trans_rdd转换过的数据集

    Return
    ------
    result : 一个pandas dataframe 包括了每个特征的变量名,单一阈值

# 2.线下单一阈值   
    计算指标的单一阈值

    Parameter Description
    ---------------------
    data : pandas.core.frame.DataFrame
        数据集

    Return
    ------
    result : 一个pandas dataframe 包括了每个特征的变量名,单一阈值
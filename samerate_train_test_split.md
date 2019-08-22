```python
from tool_box import tool
tool.samerate_train_test_split(x, y, random_state, test_size)
```

    保证黑白样本率的训练集测试集切割

    Parameter Description
    ---------------------
    x : pandas.core.frame.DataFrame
        指标集

    y : pandas.core.series.Series
        标签信息

    random_state : int
        随机数种子

    test_size : float
        切分测试集比例

    Return
    ------
    x_train, x_test, y_train, y_test : 切分后的训练集（测试集）指标，训练集（测试集）标签

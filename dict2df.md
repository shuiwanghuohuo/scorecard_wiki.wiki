```python
from tool_box import tool
tool.dict2df(scorecard_info)
```

将分bin信息由dict类型展平


    Parameter Description
    ---------------------
    scorecard_info : pandas.core.frame.DataFrame
        分箱信息，由feature.feature_select函数得到

    Return
    ------
    output : 展平后的分箱信息

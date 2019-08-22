```python
from tool_box import tool
tool.psi(fact, pre, exclude_column=[])
```
计算变量psi

    Parameter Description
    ---------------------
    fact : pandas.core.frame.DataFrame
        基准组

    pre : pandas.core.frame.DataFrame
        对照组

    exclude_column : list
        需要排除的列

    Return
    ------
    output : psi信息

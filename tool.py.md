# 1.score_trans
```python
score_trans(scorecard, now_min, now_max, inplace=False)
```
    评分卡分数限制转换

    Parameter Description
    ---------------------
    scorecard : pandas.core.frame.DataFrame
        评分卡信息

    now_min : int
        新的分数下限

    now_max : int
        新的分数上限

    inplace : boolean,(defult=False)
        更改分数上下限后是否将变量替换

    Return
    ------
    output : 转换分数后的评分卡信息

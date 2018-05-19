```python
score_describe(self, x, y, Bin=[])
```
        计算评分卡分数分布，展示评分卡排序能力

        Parameter Description
        ---------------------
        x : pandas.core.frame.DataFrame
            测试评分卡时所需要的woe数据

        y : pandas.core.Series.series
            标签数据

        Bin : list,(default=[])
            分组信息，分组区间为闭区间，若为[]，则默认按分数20等分

        Return
        ------
        display_df : 评分卡分数分布
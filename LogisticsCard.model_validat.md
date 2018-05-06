```python
LogisticsCard.model_validat(self, x, y="")
```
计算测试集分数,并且给出predict,以及ks,auc,f1,precision,recall,gini,ar等评价指标

        Parameter Description
        ---------------------
        x : pandas.core.frame.DataFrame
            测试评分卡时所需要的woe数据

        y : pandas.core.Series.series,(default="")
            标签数据,为""时只返回测试分数

        Return
        ------
        score_data : 评分卡预测结果,predict列为总分ks最大时作为cut_off的预测结果

        model_info : 评价指标
```python
LogisticsCard.model_vif(self, data, final_list=self.signi_var, key="")
```
        计算样本集指标的方差膨胀因子

        计算样本集指标的VIF

        Parameter Description
        ---------------------
        data:pandas.core.frame.DataFrame
            样本集

        final_list:list,(default=self.signi_var)
            最终筛选出的变量列表，不包含常数项

        key:float, (default="")
            是否输入样本集的名称

        Return
        ------
        vif:pandas.core.frame.DataFrame
            返回样本集指标的VIF


```python
character_psi(self, data, data_opposite, final_list=[], key="")
```
        样本集相对于训练集的指标psi

        Parameters
        ----------
        data:pandas.core.frame.DataFrame
            训练集样本

        data_opposite：pandas.core.frame.DataFrame
            需要对比的样本集

        final_list:list
            最终筛选出的变量列表，不包含常数项,若为空则选择所有显著变量

        key:float, default=""
            是否输入样本集的名称

        Return
        ------
        final_psi:pandas.core.frame.DataFrame
            样本集相对于训练集的指标psi

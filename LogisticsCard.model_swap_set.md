```python
model_swap_set(self, total_pre, flag_name, key_name)
```
        模型对实际业务的提升效果

        Parameters
        ----------
        total_pre: pandas.core.frame.DataFrame
            样本预测结果

        flag_name: string
            标签列名

        key_name: string
            判断是拒绝列名还是标签列名

        Return
        ------
        swap_c:pandas.core.frame.DataFrame
            模型预测结果混淆矩阵（数量）

        swap_p:pandas.core.frame.DataFrame
            模型预测结果混淆矩阵（比率）

        effect:pandas.core.frame.DataFrame
            模型对业务提升的效果
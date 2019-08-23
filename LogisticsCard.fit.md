```python 
LogisticsCard.fit(x,y,filter_evidence,p_value,method,class_weight)
```

        使用logistics模型构建评分卡

        Parameter Description
        ---------------------
        x : pandas.core.frame.DataFrame
            评分卡构建时所需要的指标woe数据

        y : pandas.core.frame.DataFrame
            标签信息

        filter_evidence : pandas.core.frame.DataFrame
            feature_select函数产生的结果

        x_nolabeled : pandas.core.frame.DataFrame
            未标记的指标woe数据

        p_value : float,(default=0.05)
            p_value阈值，小于等于阈值时变量可以被接受

        method : string,(default="newton-cg")
            训练方法，不同底层时命名会有所不同，与底层逻辑回归训练方法完全对应

            bottom为statsmodels时，method可取
                - "newton" for Newton-Raphson, "nm" for Nelder-Mead
                - "bfgs" for Broyden-Fletcher-Goldfarb-Shanno (BFGS)
                - "lbfgs" for limited-memory BFGS with optional box constraints
                - "powell" for modified Powell"s method
                - "cg" for conjugate gradient
                - "ncg" for Newton-conjugate gradient
                - "basinhopping" for global basin-hopping solver

            bottom为sklearn时，method可取
                - "newton-cg",
                - "lbfgs",
                - "liblinear",
                - "sag"
                |- For small datasets, "liblinear" is a good choice, whereas "sag" is
                |   faster for large ones.
                |- For multiclass problems, only "newton-cg", "sag" and "lbfgs" handle
                |   multinomial loss; "liblinear" is limited to one-versus-rest
                |   schemes.
                |- "newton-cg", "lbfgs" and "sag" only handle L2 penalty.
                |
                |Note that "sag" fast convergence is only guaranteed on features with
                |approximately the same scale. You can preprocess the data with a
                |scaler from sklearn.preprocessing.

        class_weight : dict or "balanced", (default = None)
            类别权重，类别不平衡时使用
            Weights associated with classes in the form {class_label: weight}.
            If not given, all classes are supposed to have weight one.

            The “balanced” mode uses the values of y to automatically
            adjust weights inversely proportional to class frequencies
            in the input data as n_samples / (n_classes * np.bincount(y)).

            Note that these weights will be multiplied with
            sample_weight (passed through the fit method) if
            sample_weight is specified.

        coef_positive : boolean,(default=True)
            是否保证回归系数一定为负，默认为True

        coef_positive_method : string,(default="step")
            保证回归系数方法，默认为步进，每次移除一个变量
            step:每次移除一个变量
            all:每次移除所有系数为负的变量

        Return
        ------
        self : object

        类的实例会增加以下两个self属性
            scorecard : 评分卡信息
            signi_var : 显著变量列表
            final_summary : 模型信息

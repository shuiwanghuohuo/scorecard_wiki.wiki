```python 
# 1.初始化评分卡类   
scorecard = scorecard(black_flag,not_in_list,sc_type,bottom)     
```

用于构建评分卡的类，可以快速，便捷的建立评分卡   

    Parameter Description
    ---------------------
    black_flag : sting,(default="label")
        标签列列名

    not_in_list : list,(default=["None", "NaN", "NA", "nan",None, "-999", "-999.0", -999,"-1111","-1111.0",-1111])
        空值列表,在列表中的值会被认为空值

    sc_type : string,(default="fraud")
        评分卡类型,可以取"fraud","credit"

    bottom : string,(default="sklearn")
        底层,可选sklearn或statsmodels

```python 
# 2.建立方程     
scorecard.Logistic(x,y,filter_evidence,p_value,method,class_weight)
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

        Return
        ------
        self : object

        类的实例会增加以下两个self属性
            scorecard : 评分卡信息
            signi_var : 显著变量列表
            final_summary : 模型信息

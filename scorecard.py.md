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
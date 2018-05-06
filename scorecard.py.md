*用于构建评分卡的类，可以快速，便捷的建立评分卡。*   
API:scorecard = scorecard(black_flag,not_in_list,sc_type,bottom)     
1) 作用：   
传入数据并建立和选择最优的评分卡   

2）类参数说明：
black_flag: 标签列
not_in_list:空值列表,在列表中的值会被认为空值
sc_type:评分卡类型,可以取"fraud","credit"
bottom:底层,可选sklearn或statsmodels

# 单元集  `/ELEM_SET/`

> /ELEM_SET/<br> 
> esetName, `ENUMERATE`, e1, e2, e3, ... <br>
> esetName, `GENERATE`, e1, e2, inc<br>
> ##<br>

**参数说明**

1. 两种定义单元集的方式: <br/>
   (1)直接列出所有单元序号: eNo1, eNo2, eNo3, ... (这种方式对同一单元集, 可以分多行列出) <br/>
   (2)根据初始单元(eNo1), 终止单元(eNo2), 增量(inc), 生成单元集<br>
2. esetName: 单元集名称, 不可重名<br>
3. 通过"GENERATE"生成单元集时, 要求eNo2>eNo1, 且(eNo2-eNo1)能被inc整除<br>

**前置条件**

- /ELEM/已定义

## 示例

```c
/ELEM_SET/
elem_set_1, ENUMERATE, 1, 3, 5, 8, 9, 10
elem_set_1, ENUMERATE, 11, 12, 14
elem_set_2, GENERATE, 1, 9, 2
##
```
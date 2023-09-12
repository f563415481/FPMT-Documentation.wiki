## 单元的应力积分点数设置
```c
/ELEM_INT_POINT/
TypeName, [intPointCount]
##
```
**参数说明**

1. `TypeName`: 单元类别
2. intPointCount : 单元应力积分点数, 如果不在这里设置, 则使用默认的积分点数

**示例**

```c
/ELEM_INT_POINT/
PLANE4, 4
##
```
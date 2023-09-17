# 局部坐标系  `/LOCAL_COR/`
主要用于施加基于非全局坐标系的荷载与约束。

>/LOCAL_COR/<br>
>lcNo, lcName, `TYPE`, typeName<br>
>lcNo, lcName, `MP`, m_nd<br>
>lcNo, lcName, `XP`\ `YP`\ `ZP`, nd0, nd1<br>
>lcNo, lcName, `XL`\ `YL`\ `ZL`, ex, ey, ez<br>
>\#\#<br>

**参数说明**

1. lcNo : 局部坐标系编号, 从1开始
2. lcName : 局部坐标系名称。
3. typeName: 局部种类名，包括`FIXED`, `RECT`, `BEAM`
4. `MP`：主节点序号`仅BEAM类型时需定义`
5. `XP`\ `YP`\ `ZP`：先后输入矢量的起始节点序号和终止节点序号
6. `XL`\ `YL`\ `ZL`：先后输入矢量的三个坐标分量
7. 局部坐标系创建时只需输入2个分量e1,e2，e3通过叉乘计算，并叉乘e3和e1获得修正的e2

**表 7.1 `TYPE`对应的局部坐标系种类名**

| 局部坐标系种类名                       | 备注                                                       |
| -------------------------------------- | ---------------------------------------------------------- |
| `FIXED`/ `固定坐标系`                  | 不会更新                                                   |
| `RECT`/ `直角坐标系`                   | 当采用`XP`\ `YP`\ `ZP`定义时，会根据下一时刻的矢量方向更新 |
| `BEAM`/ `转角坐标系`                   | 根据下一时刻的主质点的转角增量更新                         |

## 示例

```c++
/LOCAL_COR/
1, loc1, TYPE, FIXED
1, loc1, XL, 1,0,0
1, loc1, YL, 0,1,0
    
2, loc2, TYPE, RECT
2, loc2, XP, 101,100
2, loc2, YP, 102,100

3, loc3, TYPE, BEAM
3, loc3, MP, 100
3, loc3, XL, 1,0,0
3, loc3, YL, 0,1,0
##
```
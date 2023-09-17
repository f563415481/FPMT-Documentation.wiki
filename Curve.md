# 曲线  `\CURVE\`
暂时的使用场景: 对于已完成网格划分的二维模型, 用于选取结构表面的曲面作为二维接触单元
## 曲线定义

> /CURVE/<br>
> CurveName, TYPE, SUBTYPE, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10, D11, D12, D13<br>
> \#\#<br>

**表 9.1 Curve类别及参数**

| NO.  | Type   | SubType | Description | D1        | D2              | D3   | D4       | D5       | D6       | D7       | D8       | D9       | D10     | D11        | D12      | D13    |
| ---- | ------ | ------- | ----------- | --------- | --------------- | ---- | -------- | -------- | -------- | -------- | -------- | -------- | ------- | ---------- | -------- | ------ |
| 1    | `GEOM` | LINE    | LINE        | nx        | ny              | nz   | point1_x | point1_y | point1_z | point2_x | point2_y | point2_z |         |            |          |        |
| 2    | `GEOM` | CIRCLE  | Circle      | nx        | ny              | nz   | center_x | center_y | center_z | radius   | IN/OUT   |          |         |            |          |        |
| 3    | `GEOM` | ARC     | Arc         | nx        | ny              | nz   | center_x | center_y | center_z | radius   | xAxis_x  | xAxis_y  | xAxis_z | startAngle | endAngle | IN/OUT |
| 4    | `ESET` |         | by elem set | eset_name | *C<sub>i</sub>* |      |          |          |          |          |          |          |         |            |          |        |

**参数说明**

1. (nx, ny, nz): Curve所在平面的法向量,记为ez<br>
2. (point1_x, point1_y, point1_z), (point1_x, point1_y, point1_z): 直线两点的坐标<br>
3. 指定Curve的一侧: Curve每一段的切向向量(从点1指向点2)为ex, 则ey = ez*ex, ey指向的那一侧即为用户指定的Curve的那一侧<br>
4. *C<sub>i</sub>*: 参考Abaqus中定义Surface的做法, 由element set中的边连接成curve, 这里的*i*可取1,2,3,4. 分别对应单元的边:12,23,34,41 (程序中会依次生成21,32,43,14这4条边, 以确保segment的法向是朝外的!)<br>

## 示例

```c
/CURVE/
curve_line1, GEOM, LINE, 0, 0, 1, 0, 0, 0, 1, 0, 0
curve_line1, ESET, , eset1, C2
curve_circle1, GEOM, CIRCLE, 0, 0, 1, 0, 0, 0, 0.5, OUT
curve_arc1, GEOM, ARC, 0, 0, 1,  7.9, -8.5, 0, 10.0,  1,  1, 0, 10, 170, IN
##
```
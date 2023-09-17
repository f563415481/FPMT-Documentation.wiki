# 图元定义

## Curve 定义
```c
/CURVE/
CurveName, TYPE, SUBTYPE, [D1], [D2], [D3], [D4], [D5], [D6], [D7], [D8], [D9], [D10], [D11], [D12], [D13]
##
```

**表. Curve类别及参数**

| NO.  | Type   | SubType | Description | D1        | D2              | D3   | D4       | D5       | D6       | D7       | D8       | D9       | D10     | D11        | D12      | D13    |
| ---- | ------ | ------- | ----------- | --------- | --------------- | ---- | -------- | -------- | -------- | -------- | -------- | -------- | ------- | ---------- | -------- | ------ |
| 1    | `GEOM` | LINE    | LINE        | nx        | ny              | nz   | point1_x | point1_y | point1_z | point2_x | point2_y | point2_z |         |            |          |        |
| 2    | `GEOM` | CIRCLE  | Circle      | nx        | ny              | nz   | center_x | center_y | center_z | radius   | IN/OUT   |          |         |            |          |        |
| 3    | `GEOM` | ARC     | Arc         | nx        | ny              | nz   | center_x | center_y | center_z | radius   | xAxis_x  | xAxis_y  | xAxis_z | startAngle | endAngle | IN/OUT |
| 4    | `ESET` |         | by elem set | eset_name | *C<sub>i</sub>* |      |          |          |          |          |          |          |         |            |          |        |

**参数说明**

1. (nx, ny, nz): Curve所在平面的法向量,记为ez
2. (point1_x, point1_y, point1_z), (point1_x, point1_y, point1_z): 直线两点的坐标
3. 指定Curve的一侧: Curve每一段的切向向量(从点1指向点2)为ex, 则ey = ez*ex, ey指向的那一侧即为用户指定的Curve的那一侧
4. *C<sub>i</sub>*: 参考Abaqus中定义Surface的做法, 由element set中的边连接成curve, 这里的*i*可取1,2,3,4. 分别对应单元的边:12,23,34,41 (程序中会依次生成21,32,43,14这4条边, 以确保segment的法向是朝外的!)

**示例**

```c
/CURVE/
curve_line1, GEOM, LINE, 0, 0, 1, 0, 0, 0, 1, 0, 0
curve_line1, ESET, , eset1, C2
curve_circle1, GEOM, CIRCLE, 0, 0, 1, 0, 0, 0, 0.5, OUT
curve_arc1, GEOM, ARC, 0, 0, 1,  7.9, -8.5, 0, 10.0,  1,  1, 0, 10, 170, IN
##
```



## Surface 定义
```c
/SURFACE/
SurfName, TYPE, D1, D2, D3, D4, D5, D6, D7, D8, D9, D10, D11, D12, D13
##
```

**表. Surface类别及参数**

| NO.  | Type   | SubType  | Description         | D1        | D2       | D3       | D4   | D5      | D6      | D7      | D8      | D9      | D10     | D11      | D12      | D13    |
| ---- | ------ | -------- | ------------------- | --------- | -------- | -------- | ---- | ------- | ------- | ------- | ------- | ------- | ------- | -------- | -------- | ------ |
| 1    | `GEOM` | `RECT`   | Rectangle Surface   | origin_x  | origin_y | origin_z | R/L  | AxisX_x | AyisX_y | AyisX_z | AxisY_x | AyisY_y | AyisY_z | length_x | length_y |        |
| 2    | `GEOM` | `CYLIND` | Cylindrical Surface | origin_x  | origin_y | origin_z | R/L  | AxisX_x | AyisX_y | AyisX_z | AxisY_x | AyisY_y | AyisY_z | Radius   | Height   | IN/OUT |
| 3    | `GEOM` | `SPHERE` | Spherical Surface   | origin_x  | origin_y | origin_z | R/L  | AxisX_x | AyisX_y | AyisX_z | AxisY_x | AyisY_y | AyisY_z | Radius   | IN/OUT   |        |
| 4    | `ESET` |          | by elem set         | eset_name | C        |          |      |         |         |         |         |         |         |          |          |        |

**参数说明**

1. (origin_x, origin_y, origin_z): 局部坐标系原点
2. (AxisX_x, AyisX_y, AyisX_z): 局部坐标系X轴
3. (AxisY_x, AyisY_y, AyisY_z): 局部坐标系Y轴
4. R/L: R代表右手坐标系(RHCS), L代表左手坐标系(LHCS), 默认为R (已弃用, 都用右手坐标系 !!!)
5. Rectangle Surface 法向的指定: 选择RHCS/LHCS, 局部坐标系Z轴即为曲面的法向
6. length_x, length_y: 矩形面 在X,Y方向的边长
7. Radius: 圆柱面的底面半径 (或球面的半径)
8. Height: 圆柱面的高
9. IN/OUT: 分别代表圆柱面(或球面)的内表面和外表面, 默认为OUT
10. C: 有两种写法 { OUTER-代表单元集的所有外表面，S(I)n-代表单元集内每个单元的第n个面`n>0, S朝外，I朝内` }

**注意事项**

- 暂时的使用场景: 对于已完成网格划分的模型, 用于选取结构表面的曲面作为接触单元

**示例**

```c
/SURFACE/
surf_rect, GEOM, RECT, -1, -0.5, -0.5, 0, 1, 0, 0, 0, 1, 1.0, 1.0
surf_cylind, GEOM, CYLIND, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1, 4, OUT
surf_sphere, GEOM, SPHERE, 0, 0, 0, 1, 0, 0, 0, 1, 0, 3.0, OUT
// 对每一种 GEOM, 前9个value的值都分别是: 坐标原点, 局部坐标系x轴, 局部坐标系y轴
// 对 SPHERE, 局部坐标系x轴和y轴没有意义, 但是仍然要输入, 为了确保格式一致
    
surf_1, ESET, , eset1, S1
surf_1, ESET, , eset_body_1, OUTER // 该单元集中的所有外表面的 contact segment
##
```

---
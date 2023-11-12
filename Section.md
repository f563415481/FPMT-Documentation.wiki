# 截面 `/SECTION/`

## 截面定义

截面定义由多行命令完成，首行定义截面编号、名称和类型，后续行定义截面几何参数。

> /SECTION/ <br>
sNo, sName, `TYPE`, typeName <br>
sNo, sName, `SHAPE`, shapeParam<br>
sNo, sName, `ANGLE`, eularAngle<br>
##<br>

**参数说明**

1. sNo : 截面编号, 从1开始
2. sName : 截面名称，不能重名
3. typeName : 截面类别，见下
4. shapeParam : 截面类型参数"TYPE"及对应"SHAPE"参数
5. eularAngle: 欧拉角`角度`                       

## 截面类型参数

下表列出了平台目前支持的截面类型：
**表 3.1  `TYPE`对应的截面种类名**

| 截面种类名                   | 维度  |
| ---------------------------- | ----- |
| [`TUBE`/`圆管截面`](#TUBE)            | 1D    |
| [`ROUND`/`圆形截面`](#ROUND)           | 1D    |
| [`RECT`/`矩形截面`](#RECT)            | 1D    |
| [`FIBER`/`纤维截面`](#FIBER)           | 1D    |
| [`BOX`/`箱型截面`](#BOX)             | 1D    |
| [`CUSTOM`/`自定义截面`](#CUSTOM)        | 1D    |
| [`THICK`/`厚度截面`](#THICK)           | 2D    |
| `SOLID`/`实体截面`（未启用） | 3D    |
| [`LAYER`/`层截面`](#LAYER)              | 2D/3D |
| [`COLAYER`/`组合层截面`](#COLAYER)      | 2D/3D |
| [`CONTACT`/`接触面截面`](#CONTACT)      | 2D/3D |

不同截面类型的几何参数通过 `SHAPE` 等关键词进行设置。

### TUBE: 

> sNo, sName, `SHAPE`, outerDiameter, thickness

### ROUND: 

> sNo, sName, `SHAPE`, diameter

### RECT:

> sNo, sName, `SHAPE`, width, height

### FIBER:
`SHAPE`→`ADDFIBER`
> sNo, sName, `ADDFIBER`, fiber.yPos, fiber.zPos, area

### BOX:

> sNo, sName, `SHAPE`, width, width_thickness, height, height_thickness

### CUSTOM:  

> sNo, sName, `SHAPE`, area, Iy, Iz, Iyz

### THICK: 

> sNo, sName, `SHAPE`, thickness

### LAYER:

> sNo, sName, `SHAPE`, width<br>
> sNo, sName, `SHAPE`, ratio, height<br>

1. 仅应用于`COLAYER`的子层设置<br>
2. 设置eularAngle后为钢筋网截面，eularAngle为钢筋与等参坐标轴1的夹角，此时`SHAPE`的写法改为：ratio-截面配筋率，height-距离组合层截面的高度`height>0`<br>

### COLAYER:
 `SHAPE`→`COMP`、`DOF`和`BEAR`

> sNo, sName, `COMP`,  matNo, sectNo<br>
> sNo, sName, `DOF`, m_dof<br>
> sNo, sName, `BEAR`, d1, d2, ts, cv, cs<br>

1. `COMP`-截面子层 {matNo-子层材料序号， sectNo-子层截面序号`只允许LAYER`}<br>
2. `DOF`-类别设置`默认m_dof=3`<br>
3. `BEAR`-铅芯橡胶支座尺寸参数`可选` {d1-支座外径, d2-支座内径,  ts-钢层总厚度, cv-轴压刚度调整系数, cs-剪切刚度调整系数}<br>

### CONTACT: 

> sNo, sName, `SHAPE`, thickness, pos, searthDepth

thickness-截面厚度, pos-中面沿厚度方向的偏移量, searthDepth-接触搜索深度`>0` `默认为厚度的1/5`<br>

## 示例

```c
/SECTION/
// 圆管截面
1, tube, TYPE, TUBE
1, tube, SHAPE, 0.25, 0.025
// 圆形截面
2, round, TYPE, ROUND
2, round, SHAPE, 0.25
// 矩形截面
3, rect, TYPE, RECT
3, rect, ANGLE, 5
3, rect, SHAPE, 0.25, 0.25
// 纤维截面
4, rebar, TYPE, FIBER
4, rebar, ANGLE, 5
4, rebar, ADDFIBER, 0.105, 0.105, 0.000381
4, rebar, ADDFIBER, 0.105, -0.105, 0.000381
4, rebar, ADDFIBER, -0.105, -0.105, 0.000381
4, rebar, ADDFIBER, -0.105, 0.105, 0.000381
// 箱型截面
5, box, TYPE, BOX
5, box, SHAPE, 0.2, 0.025, 0.25, 0.025
##
```
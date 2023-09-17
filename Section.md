# 截面 `/SECTION/`

## 截面定义

截面定义由多行命令完成，首行定义截面编号、名称和类型，后续行定义截面几何参数。

```c
/SECTION/
sect_id, sect_name, TYPE, [sect_type]
sect_id, sect_name, KEYWORD, ...
sect_id, sect_name, KEYWORD, ...
##
```

参数 | 说明
-- | --
sect_id					| 截面编号, 从1开始, 必须连续编号
sect_name		| 截面名称, 自定义, 不能重名     
sect_type	    | 截面类型关键词
`KEYWORD`	| 参数关键词[`SHAPE`](#截面类型参数), [`ANGLE`](#截面转角-angle), `ADDFIBER`                         

## 截面类型参数

下表列出了平台目前支持的截面类型：
**`TYPE`对应的截面种类名**

| 截面种类名                   | 维度  |
| ---------------------------- | ----- |
| [`TUBE`/`圆管截面`](#圆管截面-tube)            | 1D    |
| [`ROUND`/`圆形截面`](#圆形截面-round)          | 1D    |
| [`RECT`/`矩形截面`](#矩形截面-rect)            | 1D    |
| [`FIBER`/`纤维截面`](#纤维截面-fiber)          | 1D    |
| [`BOX`/`箱型截面`](#箱型截面-box)              | 1D    |
| [`CUSTOM`/`自定义截面`](#自定义截面-custom)    |       |
| [`THICK`/`厚度截面`](#厚度截面-thick)          | 2D    |
| `SOLID`/`实体截面`(未启用) | 3D    |
| [`LAYER`/`层截面`](#层截面-layer)             | 2D    |
| [`COLAYER`/`组合层截面`](#组合层截面-colayer)  | 2D/3D |

不同截面类型的几何参数通过 `SHAPE` 关键词进行设置。

### 矩形截面 `RECT`

矩形截面适用于索、杆、梁等线单元。

```
sect_id, sect_name, TYPE, RECT
sect_id, sect_name, SHAPE, [w], [h]
```

参数 | 说明
-- | --
| w	| 矩形宽度 |
| h	| 矩形高度 |

```c
1, sect_rect, TYPE, RECT
1, sect_rect, SHAPE, 0.1, 0.1
```

### 圆管截面 `TUBE`

圆管截面适用于索、杆、梁等线单元。

```
sect_id, sect_name, TYPE, TUBE
sect_id, sect_name, SHAPE, [d], [t]
```

参数 | 说明
-- | --
| d  | 外径 |
| t		| 厚度 |

```c
1, sect_tube, TYPE, TUBE
1, sect_tube, SHAPE, 0.1, 0.03
```

### 圆形截面 `ROUND`

圆形截面适用于索、杆、梁等线单元。

```
sect_id, sect_name, TYPE, ROUND
sect_id, sect_name, SHAPE, [d]
```

参数 | 说明
-- | --
| d  | 外径 |

```c
1, sect_round, TYPE, ROUND
1, sect_round, SHAPE, 0.2
```

### 箱型截面 `BOX`

箱型截面适用于索、杆、梁等线单元。

```
sect_id, sect_name, TYPE, BOX
sect_id, sect_name, SHAPE, [w], [t_w], [h], [t_h]
```

参数 | 说明
-- | --
| w   | 矩形宽度     |
| t_w | 宽度方向厚度 |
| h   | 矩形高度     |
| t_h | 高度方向厚度 |

```c
1, sect_box, TYPE, BOX
1, sect_box, SHAPE, 0.2, 0.025, 0.25, 0.025 
```

### 自定义截面 `CUSTOM`

自定义截面忽略截面的几何形状，直接定义截面面积、惯性矩等信息，适用于索、杆等线单元，以及除纤维梁之外的梁单元。

```
sect_id, sect_name, TYPE, CUSTOM
sect_id, sect_name, SHAPE, [A], [I_y], [I_z], [I_yz]
```

参数 | 说明
-- | --
| A      | 截面面积          |
| I_y    | 截面 Y 向惯性矩 |
| I_z    | 截面 Z 向惯性矩 |
| I_yz | 截面极惯性矩      |

```c
1, sect_custom, TYPE, CUSTOM
1, sect_custom, SHAPE, 0.5, 0.1, 0.1, 0.2
```

### 纤维截面 `FIBER`

纤维截面通过 `ADDFIBER` 命令直接定义截面中的每一根纤维的位置和面积，每根纤维视为权重为纤维面积的截面积分点，主要用于纤维梁中截面塑性开展的精细模拟，也适用于索、杆、梁等线单元的常规分析。

```c
sect_id, sect_name, TYPE, FIBER
sect_id, sect_name, ADDFIBER, [y], [z], [A]
sect_id, sect_name, ADDFIBER, [y], [z], [A]
...
```

参数 | 说明
-- | --
| y  | 纤维 Y 坐标 |
| z  | 纤维 Z 坐标 |
| A  | 纤维面积      |

```c
1, sect_rebar, TYPE, FIBER
1, sect_rebar, ADDFIBER, 0.105, 0.105, 0.000381
1, sect_rebar, ADDFIBER, 0.105, -0.105, 0.000381
1, sect_rebar, ADDFIBER, -0.105, -0.105, 0.000381
1, sect_rebar, ADDFIBER, -0.105, 0.105, 0.000381 
```

### 厚度截面 `THICK`

厚度截面适用于膜、壳单元法向的厚度。

```
sect_id, sect_name, TYPE, THICK
sect_id, sect_name, SHAPE, [t]
```

参数 | 说明
-- | --
| t | 厚度 |

```c
1, sect_shell, TYPE, THICK
1, sect_shell, SHAPE, 0.01
```

### 层截面 `LAYER`

仅应用于`COLAYER`的子层设置。

```
sect_id, sect_name, TYPE, LAYER
sect_id, sect_name, SHAPE, [w]
设置eularAngle后为钢筋网截面，eularAngle为钢筋与等参坐标轴1的夹角，此时`SHAPE`的写法改为：
sect_id, sect_name, SHAPE, [ratio], [height]
```

参数 | 说明
-- | --
| w | 宽度 |
| ratio | 截面配筋率 |
| height| 距离组合层截面的高度`height>0` |

### 组合层截面 `COLAYER`

`COMP`和`DOF`。

```
sect_id, sect_name, TYPE, COLAYER
sect_id, sect_name, COMP, [matNo], [sectNo]  //`COMP`-截面子层 {matNo-子层材料序号， sectNo-子层截面序号`只允许LAYER`}
sect_id, sect_name, DOF, [m_dof]             //`DOF`-类别设置`默认m_dof=3`
```

## 截面转角 `ANGLE`

对于非中心对称的截面形状，如 `RECT`、`BOX` 等，可以通过 `ANGLE` 关键词设置截面在梁局部坐标系下的欧拉角。

```
sect_id, sect_name, ANGLE, [phi]
```

参数 | 说明
-- | --
| phi	| 截面欧拉角（角度制） |

```c
1, sect_RECT, TYPE, RECT
1, sect_RECT, ANGLE, 12
```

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
# 单元定义

---

## 通用输入格式

### 单元定义

**前置条件**
  - 质点`/PARTICLE/`已定义
  - 实常数`/REALCONSTANT/`已定义
  - 截面`/SECTION/`已定义
  - 材料`/MATERIAL/`已定义

**输入格式**
```
/ELEM/
element_id, TYPE, [particle_id], real_id, [sect_id, mat_id]
##
```

**参数说明**
| 参数             | 值                                                                                                     |
| -----------------| ------------------------------------------------------------------------------------------------------ |
| element_id       | 单元序号, 从 1 开始编号                                                                                |
| `TYPE`           | 单元类别                                                                                               |
| particle_id      | 单元质点`/PARTICLE/`序号, 个数为单元节点数|
| real_id          | 实常数`/REALCONSTANT/`编号，不需要的编号可置 0 或空格                                          |
| sect_id, mat_id  | 每一组分所对应的截面`/SECTION/`编号和材料`/MATERIAL/`编号，不需要的置 0，个数为组分数 |

---

### 单元属性设置

**前置条件**
  - 单元集`/ELEM_SET/` 已定义

**输入格式**
```
/ELEM_PROP/
elem_set_name, PROP_TYPE, FLAG
##
```

**参数说明**
| 参数        | 值                              |
| ----------- | ------------------------------- |
| elem_set_name | 属性作用的单元集/ELEM_SET/名称 |
| `PROP_TYPE` | 单元属性种类                    |
| `FLAG`      | 对应的属性标识符                |

---

## 单元种类

下表列出了平台支持的单元类型
| `TYPE` | 说明 |
| - | - |
| 线单元 |  |
| [`TRUSS`](#truss) | 二质点杆单元 |
| [`CABLE`](#cable) | 二质点索单元 |
| [`BEAM`](#beam) | 二质点梁单元 |
| [`FIBER_BEAM`](#fiber_beam) | 二质点纤维梁单元 |
| 二维面单元 |  |
| [`PLANE_TRI`](#plane_tri) | 三角形平面单元 |
| [`PLANE_QUAD`](#plane_quad) | 四边形平面单元 |
| 三维面单元 | - |
| [`MEMBRANE_TRI`](#membrane_tri) | 三角形膜单元 |
| [`MEMBRANE_QUAD`](#membrane_quad) | 四边形膜单元 |
| 三维壳单元 | - |
| [`SHELL_TRI`](#shell_tri) | 三角形壳单元 |
| [`SHELL_QUAD`](#shell_quad) | 四边形壳单元 |
| 实体单元 |  |
| [`SOLID_TETRA`](#solid_tetra) | 四面体实体单元 |
| [`SOLID_HEX`](#solid_hex) | 六面体实体单元 |
| 组合单元 | - |
| [`FIBER_BEAM_2C`](#fiber_beam_2c) | 两截面组分的纤维梁单元 |
| [`FIBER_BEAM_3C`](#fiber_beam_3c) | 三截面组分的纤维梁单元 |
| 特殊单元 | - |
| [`MASS`](#mass) | 集中质量单元 |
| [`SPRING`](#spring) | 两质点弹簧阻尼单元 |
| [`INTERFACE`](#interface) | 三角形界面单元 |

### 线单元

#### `TRUSS`
两质点杆单元，提供轴向拉压刚度。单积分点，积分点为轴向应力状态，支持塑性本构。
```
element_id, TRUSS, particle_1_id, particle_2_id, *, sect_id, mat_id
```

#### `CABLE`
两质点索单元，提供轴向受拉刚度。单积分点，积分点为轴向应力状态，支持塑性本构。
```
element_id, CABLE, particle_1_id, particle_2_id, real_id, sect_id, mat_id
```

#### `BEAM`
两质点线弹性梁单元，提供拉压、受弯、受剪以及扭转刚度。如果设置了塑性材料，则仅使用材料定义中的弹性部分进行计算。
```
element_id, BEAM, particle_1_id, particle_2_id, *, sect_id, mat_id
```
- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

#### `FIBER_BEAM`
两质点弹塑性纤维梁单元，提供拉压、受弯、受剪以及扭转刚度。截面纤维束（即积分点）为轴向受力状态，支持塑性本构，但剪力和扭矩根据平衡关系计算，并非直接由剪应变积分而来。
```
element_id, FIBER_BEAM, particle_1_id, particle_2_id, *, sect_id, mat_id
```
- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

### 二维面单元

二维面单元需要设置材料，无需设置截面和实常数。

#### `PLANE_TRI`
三角形平面单元。单积分点，积分点为二维应力状态，支持塑性本构。
```
element_id, PLANE_TRI, particle_1_id, particle_2_id, particle_3_id, *, *, mat_id
```
- `PROP_TYPE` = `PLANE_TYPE` 平面单元状态设置
  - `FLAG` = `PLANE_STRAIN` 设置为平面应变单元 `DEFAULT`
  - `FLAG` = `PLANE_STRESS` 设置为平面应力单元

#### `PLANE_QUAD`
四边形平面单元。四积分点等参单元，积分点为二维应力状态，支持塑性本构。
```
element_id, PLANE_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, *, mat_id
```
- `PROP_TYPE` = `PLANE_TYPE` 平面单元状态设置
  - `FLAG` = `PLANE_STRAIN` 设置为平面应变单元 `DEFAULT`
  - `FLAG` = `PLANE_STRESS` 设置为平面应力单元

### 三维面单元

三维面单元需要设置材料和截面，其中单元厚度通过截面进行设置。实常数仅用于设置找形分析时的目标预应力，如果不进行找形，实常数可以忽略。

#### `MEMBRANE_TRI`
三角形膜单元。单积分点，积分点为三维应力状态，支持塑性材料。
```
element_id, MEMBRANE_TRI, particle_1_id, particle_2_id, particle_3_id, real_id, sect_id, mat_id
```

#### `MEMBRANE_QUAD`
四边形膜单元。四积分点等参单元，积分点为三维应力状态，支持塑性材料。
```
element_id, MEMBRANE_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, real_id, sect_id, mat_id
```

#### `SHELL_TRI`
三角形壳单元。面内四积分点，厚度方向五积分点，积分点为三维应力状态，支持塑性材料。
```
element_id, SHELL_TRI, particle_1_id, particle_2_id, particle_3_id, *, sect_id, mat_id
```

#### `SHELL_QUAD`
四边形板单元。面内四积分点，厚度方向五积分点，积分点为三维应力状态，支持塑性材料。
```
element_id, SHELL_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, sect_id, mat_id
```

### 实体单元

实体单元仅需设置材料，无需设置截面和实常数

#### `SOLID_TETRA`
四面体实体单元。单积分点单元，积分点为三维应力状态，支持塑性材料。
```
element_id, SOLID_TETRA, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, *, mat_id
```

#### `SOLID_HEX`
六面体实体单元。八积分点等参单元，积分点为三维应力状态，支持塑性材料。
```
element_id, SOLID_HEX, particle_1_id, particle_2_id, ..., particle_8_id, *, *, mat_id
```
- `PROP_TYPE` = `INTEGRAL_ORDER` 单元积分阶数设置
  - `FLAG` = `FULL` 完全积分单元  `DEFAULT`
  - `FLAG` = `REDUCED` 缩减积分单元
- `PROP_TYPE` = `SHAPE_FUNC` 单元形函数设置
  - `FLAG` = `DEFAULT` 标准形函数  `DEFAULT` 
  - `FLAG` = `MEAN_BBAR` 单元内平均的 $\overline{B}$ 形函数
  - `FLAG` = `CENTER_BBAR` 以单元中心点代替单元内平均的 $\overline{B}$ 形函数

### 组合单元

#### 双组纤维梁单元 `FIBER_BEAM_2C`
单元理论与常规纤维梁相同，截面可以由两种截面形状组成，各自设置不同的材料类型。主要用于钢筋混凝土梁的模拟。
```
element_id, FIBER_BEAM_2C, particle_1_id, particle_2_id, *, sect_1_id, mat_1_id, sect_2_id, mat_2_id
```
- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用 Euler-Bernoulli 梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用 Timoshenko 梁的形函数

#### `FIBER_BEAM_3C`
单元理论与常规纤维梁相同，截面可以由三种截面形状组成，各自设置不同的材料类型。主要用于钢管混凝土梁的模拟。
```
element_id, FIBER_BEAM_3C, particle_1_id, particle_2_id, *, sect_1_id, mat_1_id, sect_2_id, mat_2_id, sect_3_id, mat_3_id
```
- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

### 特殊单元

#### `MASS`
集中质量单元，可通过实常数设置质点上的集中质量。无需设置截面和材料。
```
element_id, MASS, particle_id, real_id, *, * 
```

#### `SPRING`
两质点弹簧阻尼单元，可通过实常数设置弹簧阻尼行为。无需设置截面和材料。
```
element_id, SPRING, particle_1_id, particle_2_id, real_id, *, * 
```

#### `INTERFACE`
通用型的三角形截面接触单元，使用罚函数法计算接触力。具体接触行为通过实常数进行设置，无需设置材料和截面。
```
element_id, INTERFACE, particle_1_id, particle_2_id, particle_3_id, real_id, *, *
```
- 按照 3 个质点右手螺旋决定外法线方向
- `PROP_TYPE` = `TARGET_SLAVE` 界面单元主从设置
  - `FLAG` = `SLAVE` 从界面单元 `DEFALULT`
  - `FLAG` = `TARGET` 目标界面单元


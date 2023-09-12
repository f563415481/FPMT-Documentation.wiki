# 单元 `/ELEM/`

## 单元属性定义

**前置条件**
  - 质点`/NODE/`已定义
  - 实常数`/REAL_CONSTANT/`已定义（如果需要）
  - 截面`/SECTION/`已定义（如果需要）
  - 材料`/MATERIAL/`已定义（如果需要）

**输入格式**
```c
/ELEM/
element_id, TYPE, [nNo1, nNo2, ... , nNon], real_id, [sect_id, mat_id]
##
```

**参数说明**
| 参数             | 值                                                                                                     |
| -----------------| ------------------------------------------------------------------------------------------------------ |
| element_id       | 单元序号, 从 1 开始编号                                                                                |
| `TYPE`           | 单元类别                                                                                               |
| nNo1, nNo2, ... , nNon | 单元质点`/NODE/`序号, 个数为单元节点数|
| real_id          | 实常数`/REALCONSTANT/`编号，不需要的编号可置 0 或空格                                          |
| sect_id, mat_id  | 每一组分所对应的截面`/SECTION/`编号和材料`/MATERIAL/`编号，不需要的置 0，个数为组分数 |

---
**表. 单元类别`TYPE`及参数**

| Element  Type |NdCount| REAL | SECT                                         | MAT                                            |
| ------------- | ----  | ---- | -------------------------------------------- | ---------------------------------------------- |
|线单元     |
| [`BEAM`/`梁`](#beam)   | 2 | × | TUBE/RECT/ROUND/BOX/CUSTOM                    | LE/BILH/VE                            |
| [`CABLE`/`索`](#cable) | 2 | PRES | TUBE/RECT/ROUND/BOX/CUSTOM             | LE/BILH/MISO/SGMP/SHCM2/HE                     |
| [`TRUSS`/`杆`](#truss) | 2 | PRES | TUBE/RECT/ROUND/BOX/CUSTOM             | LE/BILH/MISO/MKIN/CONC2/SGMP/SHCM2/SHCM3/BW/HE |
| [`FIBER_BEAM`/`纤维梁`](#fiber_beam) | 2 | × | TUBE/RECT/ROUND/BOX/FIBER                    | LE/BILH/CONC2/SGMP/SHCM2/SHCM3                 |
|二维面单元  |
| [`PLANE3`/`三角形平面`](#plane3) | 3 | × | ×                                         | LE/BILH/HE                       |
| [`PLANE4`/`四边形平面`](#plane4) | 4 | × | ×                                         | LE/BILH/HE                       |
|三维面单元  |
| [`MEMBRANE`/`三角形膜`](#membrane) | 3 | PRES | THICK                                        | LE/BILH/HE                          |
|三维壳单元  |
| [`SHELL`/`经典薄壳`](#shell) | 3 | × | THICK                                        | LE/BILH/HE                       |
| [`DKGT`/`DKT+G9壳`] | 3 | × | THICK                                        | LE/BILH/HE                          |
| [`DKGQ`/`DKQ+G12壳`] | 4 | × | THICK                                        | LE/BILH/HE                          |
|实体单元  |
| [`SOLID`/`四面体实体`](#solid) | 4 | × | ×                                         | LE/BILH/DP/HE/VE                   |
| [`BRICK`/`六面体实体`](#brick) | 8 | × | ×                                         | LE/BILH/DP/HE/CDP/VE             |
| [`LYHEX`/`分层六面体实体`] | 8 | 分层方向（1,2,3） | COLAYER                                      | ×                   |
|特殊单元  |
| [`COMBIN`/`三维弹簧`](#combin) | 2 | SPRG | ×                                          | ×                                      |
| [`UNCOMBIN`/`单轴弹簧`] | 2 | SPRG/× | ×                                          | BILH/MISO/MKIN/BW/HE/VE/×           |
| [`MLCOMBIN`/`多元弹簧`] | 2 | × | COLAYER | × |
| [`ROCOMBIN`/`转角弹簧`] | 4 | SPRG | ×                                          | ×                                            |
| [`FPS`/`摩擦摆`]  | 2 | FPS  | 竖向受力点序号                          | ×                                           |
| [`MASS`/`集中质量`](#mass) | 1 | MASS | ×                                         | ×                                           |
| [`BUSHING`/`套筒`] | 2 | × | ×                                         | ×                                            |
| [`MITC3`/`张量元素混合插值三角形壳`] | 3 | × | THICK                                        | LE/BILH/HE                          |
| [`MITC4`/`张量元素混合插值四边形壳`] | 4 | × | THICK                                        | LE/BILH/HE                          |
| [`LYMITC4`/`张量元素混合插值分层四边形壳`] | 4 | × | COLAYER                                      | ×                        |
| [`CONTACT3`/`三角形接触面`](#contact3) | 3 | `CTCT3` | RECT| LE                                         |
| [`CONTACT4`/`四边形接触面`] | 4 | `CTCT3` | RECT| LE                                        |

**示例**

```c
/ELEM/
1, TRUSS, 1, 2, 1, 1, 1
2, CABLE, 2, 3, 1, 1, 1
3, COMBIN, 1, 2, 1, 0, 0
4, BEAM, 2, 3, 0, 1, 1
5, MEMBRANE, 1, 2, 12, 2, 5, 1
6, SHELL, 1, 2, 12, 0, 6, 1
7, PLANE3, 1, 2, 12, 0, 0, 1
8, SOLID, 1, 2, 11, 12, 0, 0, 1
9, BRICK, 1, 2, 3, 4, 5, 6, 7, 8, 0, 0, 1
10, CONTACT, 1, 2, 3, 1, 2, 0	//master/Target (sectNo=2)
##
```

## 单元属性设置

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

### 线单元

#### `TRUSS`
两质点杆单元，提供轴向拉压刚度。单积分点，积分点为轴向应力状态，支持塑性本构。
```c
element_id, TRUSS, node_1_id, node_2_id, *, sect_id, mat_id
```

#### `CABLE`
两质点索单元，提供轴向受拉刚度。单积分点，积分点为轴向应力状态，支持塑性本构。
```c
element_id, CABLE, node_1_id, node_2_id, real_id, sect_id, mat_id
```

#### `BEAM`
两质点线弹性梁单元，提供拉压、受弯、受剪以及扭转刚度。如果设置了塑性材料，则仅使用材料定义中的弹性部分进行计算。
```c
element_id, BEAM, node_1_id, node_2_id, *, sect_id, mat_id
```
可在单元属性设置`/ELEM_PROP/`中设置单元形函数：
- Euler-Bernoulli 形函数（默认）
```c
elem_set_name, SHAPE_FUNC, EB
```
- Timoshenko 形函数
```c
elem_set_name, SHAPE_FUNC, TIMO
```

#### `FIBER_BEAM`
两质点弹塑性纤维梁单元，提供拉压、受弯、受剪以及扭转刚度。截面纤维束（即积分点）为轴向受力状态，支持塑性本构，但剪力和扭矩根据平衡关系计算，并非直接由剪应变积分而来。
```c
element_id, FIBER_BEAM, node_1_id, node_2_id, *, sect_id, mat_id
```
形函数设置与`BEAM`相同。

### 二维面单元

二维面单元需要设置材料，无需设置截面和实常数。

#### `PLANE3`
三角形平面单元。单积分点，积分点为二维应力状态，支持塑性本构。
```c
element_id, PLANE3, node_1_id, node_2_id, node_3_id, *, *, mat_id
```
可在单元属性设置`/ELEM_PROP/`中设置平面单元状态：
- 平面应变单元（默认）
```c
elem_set_name, PLANE_TYPE, PLANE_STRAIN
```
- 平面应力单元
```c
elem_set_name, PLANE_TYPE, PLANE_STRESS
```

#### `PLANE4 `
四边形平面单元。四积分点等参单元，积分点为二维应力状态，支持塑性本构。
```c
element_id, PLANE4, node_1_id, node_2_id, node_3_id, node_4_id, *, *, mat_id
```
平面单元状态设置与`PLANE3`相同

### 三维面单元

三维面单元需要设置材料和截面，其中单元厚度通过截面进行设置。实常数仅用于设置找形分析时的目标预应力，如果不进行找形，实常数可以忽略。

#### `MEMBRANE`
三角形膜单元。单积分点，积分点为三维应力状态，支持塑性材料。
```c
element_id, MEMBRANE, node_1_id, node_2_id, node_3_id, real_id, sect_id, mat_id
```

#### `SHELL`
三角形壳单元。面内四积分点，厚度方向五积分点，积分点为三维应力状态，支持塑性材料。
```c
element_id, SHELL, node_1_id, node_2_id, node_3_id, *, sect_id, mat_id
```

### 实体单元

实体单元仅需设置材料，无需设置截面和实常数。

#### `SOLID`
四面体实体单元。单积分点单元，积分点为三维应力状态，支持塑性材料。
```c
element_id, SOLID, node_1_id, node_2_id, node_3_id, node_4_id, *, *, mat_id
```

#### `BRICK`
六面体实体单元。八积分点等参单元，积分点为三维应力状态，支持塑性材料。
```c
element_id, BRICK, node_1_id, node_2_id, ..., node_8_id, *, *, mat_id
```
可在单元属性设置`/ELEM_PROP/`中设置单元积分形式：
- 完全积分单元（默认）
```c
elem_set_name, INTEGRAL_ORDER, FULL
```
- 缩减积分单元
```c
elem_set_name, INTEGRAL_ORDER, REDUCED
```
可在单元属性设置`/ELEM_PROP/`中设置单元形函数：
- 常规形函数（默认）
```c
elem_set_name, SHAPE_FUNC, DEFAULT
```
- 单元内平均的 $\overline{B}$ 形函数
```c
elem_set_name, SHAPE_FUNC, MEAN_BBAR
```
- 以单元中心点代替单元内平均的 $\overline{B}$ 形函数
```c
elem_set_name, SHAPE_FUNC, CENTER_BBAR
```

### 特殊单元

#### `MASS`
集中质量单元，可通过实常数设置质点上的集中质量。无需设置截面和材料。
```c
element_id, MASS, node_id, real_id, *, * 
```

#### `COMBIN`
两质点三维弹簧阻尼单元，可通过实常数设置弹簧阻尼行为。无需设置截面和材料。
```c
element_id, COMBIN, node_1_id, node_2_id, real_id, *, * 
```

#### `CONTACT3`
通用型的三角形截面接触单元，使用罚函数法计算接触力。具体接触行为通过实常数进行设置，无需设置材料和截面。
```c
element_id, CONTACT3, node_1_id, node_2_id, node_3_id, real_id, *, *
```
可在单元属性设置`/ELEM_PROP/`中设置单元形函数：
- 从界面单元（默认）
```c
elem_set_name, TARGET_SLAVE, SLAVE
```
- 目标界面单元
```c
elem_set_name, TARGET_SLAVE, TARGET
```


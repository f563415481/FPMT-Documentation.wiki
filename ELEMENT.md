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
| elem_set_name| 属性作用的单元集/ELEM_SET/名称 |
| `PROP_TYPE` | 单元属性种类                    |
| `FLAG`      | 对应的属性标识符                |

---

## 单元种类

### 线单元

#### 杆单元 `TRUSS`

```
element_id, TRUSS, particle_1_id, particle_2_id, *, sect_id, mat_id
```

#### 索单元 `CABLE`

```
element_id, CABLE, particle_1_id, particle_2_id, real_id, sect_id, mat_id
```

#### 梁单元 `BEAM`

```
element_id, BEAM, particle_1_id, particle_2_id, *, sect_id, mat_id
```

- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

#### 纤维梁单元 `FIBER_BEAM`

```
element_id, FIBER_BEAM, particle_1_id, particle_2_id, *, sect_id, mat_id
```

- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

### 二维面单元

#### 三角形平面单元 `PLANE_TRI`

```
element_id, PLANE_TRI, particle_1_id, particle_2_id, particle_3_id, *, sect_id, mat_id
```

- `PROP_TYPE` = `PLANE_TYPE` 平面单元状态设置
  - `FLAG` = `PLANE_STRAIN` 设置为平面应变单元 `DEFAULT`
  - `FLAG` = `PLANE_STRESS` 设置为平面应力单元

#### 四边形平面单元 `PLANE_QUAD`

```
element_id, PLANE_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, sect_id, mat_id
```

- `PROP_TYPE` = `PLANE_TYPE` 平面单元状态设置
  - `FLAG` = `PLANE_STRAIN` 设置为平面应变单元 `DEFAULT`
  - `FLAG` = `PLANE_STRESS` 设置为平面应力单元

### 三维面单元

#### 三角形膜单元 `MEMBRANE_TRI`

```
element_id, MEMBRANE_TRI, particle_1_id, particle_2_id, particle_3_id, real_id, sect_id, mat_id
```

#### 四边形膜单元 `MEMBRANE_QUAD`

```
element_id, MEMBRANE_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, real_id, sect_id, mat_id
```

#### 三角形壳单元 `SHELL_TRI`

```
element_id, SHELL_TRI, particle_1_id, particle_2_id, particle_3_id, *, sect_id, mat_id
```

#### 四边形板单元 `SHELL_QUAD`

```
element_id, SHELL_QUAD, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, sect_id, mat_id
```

### 实体单元

#### 四面体实体单元 `SOLID_TETRA`

```
element_id, SOLID_TETRA, particle_1_id, particle_2_id, particle_3_id, particle_4_id, *, sect_id, mat_id
```

#### 六面体实体单元 `SOLID_HEX`

```
element_id, SOLID_HEX, particle_1_id, particle_2_id, ..., particle_8_id, *, sect_id, mat_id
```

- `PROP_TYPE` = `INTEGRAL_ORDER` 单元积分阶数设置
  - `FLAG` = `FULL` 完全积分单元  `DEFAULT`
  - `FLAG` = `REDUCED` 缩减积分单元

- `PROP_TYPE` = `SHAPE_FUNC` 单元形函数设置
  - `LAG` = `DEFAULT` 标准形函数  `DEFAULT` 
  - `FLAG` = `MEAN_BBAR` 单元内平均的 $\overline{B}$ 形函数
  - `FLAG` = `CENTER_BBAR` 以单元中心点代替单元内平均的 $\overline{B}$ 形函数

### 组合单元

#### 双组纤维梁单元 `FIBER_BEAM_2C`

```
element_id, FIBER_BEAM_2C, particle_1_id, particle_2_id, *, sect_1_id, mat_1_id, sect_2_id, mat_2_id
```

- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用 Euler-Bernoulli 梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用 Timoshenko 梁的形函数

#### 三组纤维梁单元 `FIBER_BEAM_3C`

```
element_id, FIBER_BEAM_3C, particle_1_id, particle_2_id, *, sect_1_id, mat_1_id, sect_2_id, mat_2_id, sect_3_id, mat_3_id
```

- `PROP_TYPE` = `SHAPE_FUNC` 梁形函数设置
  - `FLAG` = `EB` 采用Euler-Bernoulli梁的形函数 `DEFAULT`
  - `FLAG` = `TIMO` 采用Timoshenko梁的形函数

### 特殊单元

#### 质量惯性矩单元 `MASS`

```
element_id, MASS, particle_id, real_id, *, * 
```

#### 弹簧阻尼单元 `SPRING`

```
element_id, SPRING, particle_1_id, particle_2_id, real_id, *, * 
```

#### 三角形界面单元 `INTERFACE`

```
element_id, INTERFACE, particle_1_id, particle_2_id, particle_3_id, real_id, sect_id, mat_id
```

- 按照 3 个质点右手螺旋决定外法线方向
- `PROP_TYPE` = `TARGET_SLAVE` 界面单元主从设置
  - `FLAG` = `SLAVE` 从界面单元 `DEFALULT`
  - `FLAG` = `TARGET` 目标界面单元


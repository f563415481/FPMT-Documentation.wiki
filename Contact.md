# 接触 `/CONTACT/`
包含[一般接触求解器定义 `/CONTACT_PROP/`](#一般接触求解器定义)和[自接触求解器定义 `/CONTACT_PROP/`](#自接触求解器定义)

## 一般接触求解器定义
> /CONTACT_PROP/<br>
> ctName, `TYPE`, typeName<br>
> ctName, `REAL`, realNo<br>
> ctName, `PAIR_COUNT`, 5<br>
> ctName, `BODY_COUNT`, 5<br>
> ctName, `CELL`, iPair, 1.0<br>
> ctName, `BUFFER`, iPair, 0.1,0.1, 0.1,0.1, 0.1, 0.1<br>
> ctName, `FREQ`, 1<br>
> ctName, `XI_T`, iPair, 1e-3<br>
> ctName, `KN`, iPair, 0.05<br>
> ctName, `KT`, iPair, 0.0<br>
> ctName, `FRICTION`, 0<br>
> ctName, `MU_D`, iPair, 0.0<br>
> ctName, `MU_S`, iPair, 0.0<br>
> ctName, `DECAY_C`, iPair, 0.0<br>
> ctName, `HEIGHT`, iPair, 0.4<br>
> \#\#<br>

**参数说明**

1. ctName: 接触求解器名称 <br>
2. `TYPE`: 接触求解器类别，包含`NTS2D`，`NTS3D_QUAD`，`NTS3D_MULTIBODY`<br>
3. `PAIR_COUNT`: 接触求解器包含的接触对数 (不同接触对间不进行接触判断)<br>
4. `BODY_COUNT`: `NTS3D_MULTIBODY`时应用，接触求解器包含的接触单体数 (相同接触单体间不进行接触判断)<br>
5. [iPair]: 接触对序号，可改为ALL(表示应用于所有接触对)<br>
6. `CELL`: 接触对包围盒尺寸的放大系数`基础尺寸一般为单元尺寸的0.5-2倍`<br>
7. `BUFFER`: 搜索空间的扩展值`后续六个数据，每两个是一个方向上下限的扩展值`<br>
8. `FREQ`: 包围盒每几步更新一次<br>
9. `XI_T`: 点-面从属关系时的允许误差<br>
10. `KN`: 法向接触力的缩放系数<br>
11. `KT`: 计算摩擦力时法向接触力的缩放系数<br>
12. `FRICTION`: 摩擦力计算方法<br>
13. `MU_D`: 动摩擦系数<br>
14. `MU_S`: 静摩擦系数<br>
15. `DECAY_C`: 摩擦系数计算时指数随速度的变化率<br>
16. `HEIGHT`: 求接触单元的体积<br>

## 示例

```c
/CONTACT_PROP/
contact0, TYPE, NTS3D_QUAD  //三维接触求解器设置
contact0, REAL, 1
contact0, PAIR_COUNT, 1
contact0, CELL, ALL, 1.0
contact0, BUFFER, ALL, 0.1,0.1, 0.1,0.1, 0.1,0.1
contact0, FREQ, 1
contact0, XI_T, ALL, 1e-3
contact0, KN, ALL, 0.05
contact0, KT, ALL, 0.0
contact0, FRICTION, 0
contact0, MU_D, ALL, 0.0
contact0, MU_S, ALL, 0.0
contact0, DECAY_C, ALL, 0.0
contact0, HEIGHT, ALL, 0.4
    
contact1, TYPE, NTS3D_MULTIBODY  //三维多体接触求解器设置
contact1, REAL, 1
contact1, BODY_COUNT, 5
contact1, CELL, ALL, 1.0
contact1, BUFFER, ALL, 0.1,0.1, 0.1,0.1, 0.1,0.1
contact1, FREQ, 1
contact1, XI_T, ALL, 1e-3
contact1, KN, ALL, 0.05
contact1, KT, ALL, 0.0
contact1, FRICTION, 0
contact1, MU_D, ALL, 0.0
contact1, MU_S, ALL, 0.0
contact1, DECAY_C, ALL, 0.0
contact1, HEIGHT, ALL, 0.4

##
```

## 一般接触面定义
> /CONTACT/ <br>
> ctName, `Type`, `Subtype`, D1, D2, D3, D4<br>
> \#\#<br>

**表 12.1 一般接触面类别及参数**
| NO.  | Type           | Subtype    | Description    | D1    | D2   | D3           | D4           | D5           |
| ---- | -------------- | -------------- | ---------- | ----- | ---- | ------------ | ------------ | ------------ |
| 1    | `SURFACE_PAIR` | GEOM_SURF  | 三维表面接触对 | [iPair] | [iMat] | TARGET/SLAVE | Surface Name | [error_factor] |
| 2    | `SURFACE_PAIR` | GEOM_CURVE | 二维表面接触对 | [iPair] | [iMat] | TARGET/SLAVE | Curve Name   | [error_factor] |

**参数说明**

1. ctName: 指定接触求解器的名称<br>
2. TARGET/SLAVE: 表面接触对的Target Surface和Slave Surface<br>
3. [error_factor]: 根据曲面参数定位接触单元时的容许误差因子, 根据此factor乘以曲面的尺寸即为容许误差`以单元集创建曲面时不需要`<br>
4. [iPair]: 所属的接触对序号，`NTS3D_MULTIBODY`时为iBody<br>
5. [iMat]: 材料编号, 为该组接触单元赋予材料!<br>

## 示例

```c
/CONTACT/
contact1, SURFACE_PAIR, GEOM_SURF, 1, 2, TARGET, surf_target, 1.0e-8
contact1, SURFACE_PAIR, GEOM_SURF, 1, 2, SLAVE,  surf_slave, 1.0e-6
contact2, SURFACE_PAIR, GEOM_CURVE, 1, 2, TARGET, curve_target, 1.0e-6
contact2, SURFACE_PAIR, GEOM_CURVE, 1, 2, TARGET, curve_slave, 1.0e-6
##
```

## 自接触求解器定义
> /CONTACT_PROP/ <br>
> ctName, `TYPE`, SELF <br>
> ctName, `CELL`, iPair, 1.0 <br>
> ctName, `BUFFER`, iPair, 0.1,0.1, 0.1,0.1, 0.1,0.1 <br>
> ctName, `FREQ`, 1 <br>
> ctName, `XI_T`, iBody, 1e-3 <br>
> ctName, `KN`, iBody, 0.05 <br>
> ctName, `KT`, iBody, 0.0 <br>
> ctName, `FRICTION`, 0 <br>
> ctName, `MU_D`, iBody, 0.0 <br>
> ctName, `MU_S`, iBody, 0.0 <br>
> ctName, `DECAY_C`, iBody, 0.0 <br>
> \#\# <br>
**参数说明**

1. ctName: 接触求解器名称 <br>
2. [iPair]: 接触对序号 (不同接触对间不进行接触判断)，可改为ALL(表示应用于所有接触对)<br>
3. [iBody]: 接触单体序号 (不同接触单体采用不同力学参数)，可改为ALL(表示应用于所有接触单体)<br>
4. `CELL`: 接触对包围盒尺寸的放大系数`基础尺寸一般为单元尺寸的0.5-2倍`<br>
5. `BUFFER`: 搜索空间的扩展值`后续六个数据，每两个是一个方向上下限的扩展值`<br>
6. `FREQ`: 包围盒每几步更新一次<br>
7. `XI_T`: 点-面从属关系时的允许误差<br>
8. `KN`: 法向接触力的缩放系数<br>
9. `KT`: 计算摩擦力时法向接触力的缩放系数<br>
10. `FRICTION`: 摩擦力计算方法<br>
11. `MU_D`: 动摩擦系数<br>
12. `MU_S`: 静摩擦系数<br>
13. `DECAY_C`: 摩擦系数计算时指数随速度的变化率<br>

## 示例

```c
/CONTACT_PROP/
contact_self, TYPE, SELF		//自接触求解器设置
contact_self, CELL, ALL, 1.0
contact_self, BUFFER, ALL, 0.1,0.1, 0.1,0.1, 0.1,0.1
contact_self, FREQ, 1
contact_self, XI_T, ALL, 0.001
contact_self, KN, ALL, 0.05
contact_self, KT, ALL, 0.0
contact_self, FRICTION, 0
contact_self, MU_D, ALL, 0.0
contact_self, MU_S, ALL, 0.0
contact_self, DECAY_C, ALL, 0.0
##
```

## 自接触面定义
> /CONTACT/ <br>
> ctSelfName, `Type`, `Subtype`, D1, D2, D3, D4, D5<br>
> \#\#<br>

**表 12.2 自接触类别及参数**

| NO.  | Type       | Subtype | Description | D1    | D2    | D3   | D4    | D5       |
| ---- | ---------- | ------- | ----------- | ----- | ----- | ---- | ----- | -------- |
| 1    | `ADD_BODY` | SURF    | 三维表面    | [iPair] | [iBody] | [iMat] | [iSect] | [surfName] |
| 2    | `ADD_BODY` | NODE    | 点集        | [iPair] | [iBody] |      |       |          |

**参数说明**

1. ctSelfName: 指定自接触求解器的名称<br>
2. [iMat]: 材料序号，为该组接触单元赋予材料!<br>
3. [iSect]: 截面序号，为该组接触单元赋予截面`截面以RECT类型{ width-接触面厚度, height-接触搜索深度}`<br>

## 示例

```c
/CONTACT/
contact1, ADD_BODY, SURF, 1, 1, 1, 2, surf_01, 1.0e-5
contact1, ADD_BODY, NODE, 1, 1, , , nsetName
##
```

# 约束  `/CONSTRAINT/`

> /CONSTRAINT/<br>
> consName, `PROP`, `TYPE`, lcNo, nsetName,DOF, v1, v2, ... <br>
> \#\#<br>

**参数说明**

1. consName: 约束名称 
2. `PROP`: 约束属性，包含`STATIC`，`DYNA`
3. `TYPE`: 约束类别，包含`FIXED`，`ACEL0`，`VEL0`，`ACEL`，`VEL`，`DISP`
4. lcNo: 局部坐标系序号`可跳过输入，默认为全局坐标系`
5. nsetName: 节点集名称
6. DOF: 自由度方向，包括平动(1,2,3)，转动(4, 5, 6)
7. v1, v2, ... : 相关参数
8. 在时程约束中，同一时程序列不能同时用于位移、速度。

**表10.1 约束与边界类别及参数**

|      Prop       |          Type           |  D1  |    D2    |  D3  |    D4     |   D5    |   D    |
| :-------------: | :---------------------: | :--: | :------: | :--: | :-------: | :-----: | :----: |
| `STATIC`/`定值` |     `FIXED`/`固定`      | lcNo | nsetName | DOF  |    DOF    |   DOF   | DOF... |
|                 |   `ACEL0`/`初加速度`    | lcNo | nsetName | DOF  |    val    |   DOF   | val... |
|                 |     `VEL0`/`初速度`     | lcNo | nsetName | DOF  |    val    |   DOF   | val... |
|  `DYNA`/`时程`  | `ACEL`/`加速度时程边界` | lcNo | nsetName | DOF  | amplitude | seqName | DOF... |
|                 |  `VEL`/`速度时程边界`   | lcNo | nsetName | DOF  | amplitude | seqName | DOF... |
|                 |    `DISP`/`位移边界`    | lcNo | nsetName | DOF  | amplitude | seqName | DOF... |

**前置条件**

- /NODE_SET/ 已定义
- /LOCAL_COR/ 已定义

## 示例

```c
/CONSTRAINT/
cons_1, STATIC, FIXED, ,nset1, 1, 2, 3	//约束x,y,z三个方向
cons_1, STATIC, FIXED, 1, nset2, 1, 2, 3, 4, 5, 6	//约束x,y,z,rx,ry,rz六个方向

acel0_1, STATIC, ACEL0, ,nset3, 1, 10, 2, 10
vel0_1, STATIC, VEL0, ,nset3, 1, 0.2, 2, 0.2
    
cons_2, DYNA, DISP, ,nset4, 1, 0.6, seq1, 2, 0.3, seq2
##
```

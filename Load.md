# 荷载  `\LOAD\`

> /LOAD/<br>
> loadName, `PROP`, `TYPE`, lcNo, nsetName,DOF, v1, v2, ... <br>
> \#\#<br>

**参数说明**

1. loadName: 荷载名称 
2. `PROP`: 荷载属性，包含`STATIC`，`DYNA`
3. `TYPE`: 荷载类别，包含`GRAVITY`，`ACELF`，`FORCE`
4. lcNo: 局部坐标系序号`可跳过输入，默认为全局坐标系`
5. nsetName: 节点集名称
6. DOF: 自由度方向，包括平动(1,2,3)，转动(4, 5, 6)
7. v1, v2, ... : 相关参数

**表11.1 荷载类别及参数**

|      Prop       |         Type         |  D1  |    D2    |  D3  |    D4     |   D5    |   D    |
| :-------------: | :------------------: | :--: | :------: | :--: | :-------: | :-----: | :----: |
| `STATIC`/`定值` |   `GRAVITY`/`重力`   | lcNo |   跳过   | DOF  |    val    |   DOF   | val... |
|                 | `ACELF`/`加速度荷载` | lcNo | nsetName | DOF  |    val    |   DOF   | val... |
|                 |   `FORCE`/`力荷载`   | lcNo | nsetName | DOF  |    val    |   DOF   | val... |
|  `DYNA`/`时程`  |   `GRAVITY`/`重力`   | lcNo |   跳过   | DOF  | amplitude | seqName | DOF... |
|                 | `ACELF`/`加速度荷载` | lcNo | nsetName | DOF  | amplitude | seqName | DOF... |
|                 |   `FORCE`/`力荷载`   | lcNo | nsetName | DOF  | amplitude | seqName | DOF... |

**前置条件**

- /NODE_SET/ 已定义
- /LOCAL_COR/ 已定义

## 示例

```c
/LOAD/
load_1, STATIC, GRAVITY, , , 3, -9.8	//重力荷载
load_2, STATIC, ACELF, ,nset3, 1, 10, 2, 10
load_3, STATIC, FORCE, ,nset3, 1, 1E6, 2, 1E6

load_4, DYNA, FORCE, ,nset4, 1, 2e6, seq1, 2, 2e6, seq2
##
```

------
# 多点耦合 `/MPC/`

>/MPC/<br>
>mpcNo, `TYPE`,  mpcName,  typeName<br>
>mpcNo, `MN`,  nd0      <br>
>mpcNo, `SN` , nsetName                  <br>
>mpcNo, `DOF` , dof1,dof2,dof3...          <br>
>mpcNo, `COR` , lcNo  <br>
>mpcNo,  `{ParamName}`,  param1,  param2, ...<br>
>\#\#<br>

**参数说明**

1. mpcNo : 多质点约束编号, 从1开始
2. typeName: 多质点约束类型，包含`PIN`; `TIE`; `ALIGN`; `DISTR`; `KNMC`; `SLSO`; `RIGID`; `ATOR`; `SPAL`; `SLID`
3. `MN`: 主质点序号
4. `SN`: 从质点集名称
5. `DOF`: 自由度分量，同点集约束
6. `COR`: 局部坐标系序号，同点集约束，默认为-1即全局坐标系
7. `{ParamName}`: 参数关键词
8. param1,  param2, ...: 参数值

**前置条件**

- /NODE/ 已定义

**表10.2 多点耦合类别及通用参数**
|           Type            |  MN  |  SN  | 平动DOF | 转动DOF | COR  |
| :-----------------------: | :--: | :--: | :-----: | :-----: | :--: |
|     `PIN`\ `平动耦合`     | Yes  | Yes  |   Yes   |   No    | Yes  |
|    `ALIGN`\ `转角耦合`    | Yes  | Yes  |   No    |   No    | Yes  |
|   `TIE`\ `平动转角耦合`   | Yes  | Yes  |   Yes   |   No    | Yes  |
| [`DISTR`\ `分布协调式耦合`](#DISTR) | Yes  | Yes  |   No    |   No    | Yes  |
|   `KNMC`\ `动力学耦合`    | Yes  | Yes  |   No    |   Yes   | Yes  |
|   [`SLSO`\ `壳-实体耦合`](#SLSO)   | Yes  | Yes  |   No    |   No    | Yes  |
|    [`RIGID`\ `刚体约束`](#RIGID)    | Yes  | Yes  |   No    |   No    |  No  |
|   [`ATOR`\ `长度执行器`](#ATOR)    | Yes  | Yes  |   No    |   No    |  No  |
|   [`SPAL`\ `转角执行器`](#SPAL)    | Yes  | Yes  |   Yes   |   Yes   | Yes  |
|    [`SLID`\ `滑移约束`](#SLID)     | Yes  |  No  |   No    |   No    |  No  |
|     [`EMD`\ `嵌入约束`](#EMD)     |  No  |  No  |   No    |   No    |  No  |

### DISTR：
(可选)
> mpcNo, `ELEM`, esetName<br>
> mpcNo, `FAR`, v0,v1,v2,v3,v4,v5,v6<br>
> mpcNo, `SUB`,  1or2<br>
> mpcNo, `BP`,  distrNo<br>
> mpcNo, `BT`,  distrNo<br>
> mpcNo, `B2Q`,  distrNo0,  distrNo1<br>
> mpcNo, `B3Q`,  distrNo0,  distrNo1<br>

1. `ELEM`- 耦合的实体or平面单元集<br>
2. `FAR`- 调整系数 { v0-1or0是否更新界面转动惯量，v1至v6-分布模式，轴力，剪力1，剪力2，扭矩，弯矩1，弯矩2，值取0~4，整数部分n为采用n次分布，小数部分m为调幅系数}<br>
3. `SUB`- 子类别 { 1-映射主体，2-映射子结构}`默认为1`<br>
4. `BP`- 轴力分量映射的子结构序号<br>
5. `BT`- 扭矩分量映射的子结构序号<br>
6. `B2Q`- 方向2上剪弯分量映射的子结构序号{distrNo0-剪力映射，distrNo1-弯矩映射}<br>
7. `B3Q`- 方向3上剪弯分量映射的子结构序号{distrNo0-剪力映射，distrNo1-弯矩映射}<br>

### SLSO：
> mpcNo `CN`,  nd1       <br>                                        		
> mpcNo, `ELEM`, esetName <br>
> mpcNo, `SUB`,  1or2<br>
> mpcNo, `CONSF`, val1<br>

1. `CN` - 壳耦合边的除主质点外的另一质点<br>
2. `ELEM`- 耦合的实体单元集`必须要有`<br>
3. `SUB`- 子类别 { 1-采用线性形函数，2-采用三次形函数}`默认为1`<br>
4. `CONSF`- 界面额外约束刚度`默认为0` <br>

### RIGID：

> mpcNo, `FAR`,  bRot, bUpdateLoc <br>

1. `FAR`- 调整系数 { bRot-是否为转动点`1 or 0,默认0`， bUpdateLoc-是否更新到质心`1 or 0,默认0` }<br>
2. `MN`- 不输入，则在质心处生成质点<br>

### ATOR：

> mpcNo, `SEQ`,  seqName

1. `SEQ` - 执行器施加的位移时程序列名称

### SPAL：

> mpcNo, `SEQ`,  seqName

1. `SEQ` - 执行器施加的位移时程序列名称

### SLID：

> mpcNo, `CN`,  nsetName1, nsetName2, nsetName3...

1. `CN` - 滑移过程轨迹上相邻两个点组成的集合

### EMD：

> mpcNo, `CN`,  esetName1<br>
> mpcNo, `ELEM`, esetName2<br>
> mpcNo, `FAR`, val1<br>

1. `CN` - 被嵌入单元的单元集（杆、梁、壳）<br>
2. `ELEM`- 嵌入单元的单元集（壳、实体）<br>
3. `FAR`- 搜索嵌入关系时的包围盒尺寸`默认为1`<br>

## 示例

```c++
/MPC/
1, TYPE, mpc1, distr
1, MN, 2300
1, SN, node_set_2
1, COR, 1
1, far,,,2.3,2.3,,0.03,0.03
1, elem, elem_set_1
##
```

---


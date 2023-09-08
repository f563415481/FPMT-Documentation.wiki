## 多点耦合

>/MPC/
>mpcNo, `TYPE`,  mpcName,  typeName
>mpcNo, `MN`,  nd0      
>mpcNo, `SN` , nsetName                  
>mpcNo, `DOF` , dof1,dof2,dof3...          
>mpcNo, `COR` , lcNo  
>mpcNo,  `{ParamName}`,  param1,  param2, ...
>\#\#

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

**表. 多点耦合类别及通用参数**

|           Type            |  MN  |  SN  | 平动DOF | 转动DOF | COR  |
| :-----------------------: | :--: | :--: | :-----: | :-----: | :--: |
|     `PIN`\ `平动耦合`     | Yes  | Yes  |   Yes   |   No    | Yes  |
|    `ALIGN`\ `转角耦合`    | Yes  | Yes  |   No    |   No    | Yes  |
|   `TIE`\ `平动转角耦合`   | Yes  | Yes  |   Yes   |   No    | Yes  |
| `DISTR`\ `分布协调式耦合` | Yes  | Yes  |   No    |   No    | Yes  |
|   `KNMC`\ `动力学耦合`    | Yes  | Yes  |   No    |   Yes   | Yes  |
|   `SLSO`\ `壳-实体耦合`   | Yes  | Yes  |   No    |   No    | Yes  |
|    `RIGID`\ `刚体约束`    | Yes  | Yes  |   No    |   No    |  No  |
|   `ATOR`\ `长度执行器`    | Yes  | Yes  |   No    |   No    |  No  |
|   `SPAL`\ `转角执行器`    | Yes  | Yes  |   Yes   |   Yes   | Yes  |
|    `SLID`\ `滑移约束`     | Yes  |  No  |   No    |   No    |  No  |
|     `EMD`\ `嵌入约束`     |  No  |  No  |   No    |   No    |  No  |

##### 注释

`DISTR`：
```c
(可选)
mpcNo, ELEM, [esetName]                                  //`ELEM`- 耦合的实体or平面单元集
mpcNo, FAR, [v0], [v1], [v2], [v3], [v4], [v5], [v6]     //`FAR`- 调整系数 { v0-1or0是否更新界面转动惯量，v1~v6-分布模式，轴力，剪力1，剪力2，扭矩，弯矩1， 
                                                         //  弯矩2，值取0~4，整数部分n为采用n次分布，小数部分m为调幅系数}
mpcNo, SUB, [1or2]                                       //`SUB`- 子类别 { 1-映射主体，2-映射子结构}`默认为1`
mpcNo, BP, [distrNo]                                     //`BP`- 轴力分量映射的子结构序号
mpcNo, BT, [distrNo]                                     //`BT`- 扭矩分量映射的子结构序号
mpcNo, B2Q, [distrNo0],  [distrNo1]                      // `B2Q`- 方向2上剪弯分量映射的子结构序号{distrNo0-剪力映射，distrNo1-弯矩映射}
mpcNo, B3Q, [distrNo0],  [distrNo1]                      // `B3Q`- 方向3上剪弯分量映射的子结构序号{distrNo0-剪力映射，distrNo1-弯矩映射}
```

`SLSO`：

> mpcNo `CN`,  nd1                                               		 //`CN` - 壳耦合边的除主质点外的另一质点
> mpcNo, `ELEM`, esetName                                         //`ELEM`- 耦合的实体单元集`必须要有`
> mpcNo, `SUB`,  1or2                                      			  //`SUB`- 子类别 { 1-采用线性形函数，2-采用三次形函数}`默认为1`
> mpcNo, `CONSF`, val1							 					 //`CONSF`- 界面额外约束刚度`默认为0` 

`RIGID`：

> mpcNo, `FAR`,  1or0											        //`FAR`- 主质点是否转换至质心{ 1-转换，0-不转换}`默认为0`

`ATOR`：

> mpcNo, `SEQ`,  seqName                                           //`SEQ` - 执行器施加的位移时程序列名称

`SPAL`：

> mpcNo, `SEQ`,  seqName                                           //`SEQ` - 执行器施加的位移时程序列名称

`SLID`：

> mpcNo, `CN`,  nsetName1, nsetName2, nsetName3...   //`CN` - 滑移过程轨迹上相邻两个点组成的集合

`EMD`：

> mpcNo, `CN`,  esetName1                                             //`CN` - 被嵌入单元的单元集（杆、梁、壳）
> mpcNo, `ELEM`, esetName2                                         //`ELEM`- 嵌入单元的单元集（壳、实体）
> mpcNo, `FAR`, val1														//`FAR`- 搜索嵌入关系时的包围盒尺寸`默认为1`

**示例**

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


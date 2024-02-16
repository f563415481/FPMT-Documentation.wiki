# 实常数  `/REAL_CONSTANT/`

## 实常数定义
实常数定义由多行命令完成，首行定义截面编号、名称和类型，后续行定义具体参数。
> /REAL_CONSTANT/<br>
> rNo, rName, `TYPE` , typeName<br>
> rNo, rName, `SUB` , subtypeName<br>
> rNo, rName, `{ParamName}`, param<br>
> ##<br>

**参数说明**

1. rNo: 实常数编号, 从1开始
2. rName: 实常数命名, 不能重名
3. typeName: 实常数类别。`PRES`, `SPRG`, `MASS`, `CTCT3`, `FPS`
4. subtypeName: 实常数子类别。具体见**表 4.1**

## 实常数类型参数
**表4.1  实常数类别及子类别**

| Element Type | Real Constant Type    | SubType                                                      |
| ------------ | ------- | ------------------------------------------------------------ |
| CABLE        | [`PRES`](#PRES-索)  | 预应力                                                       |
| MEMBRANCE    | [`PRES`](#PRES-膜)  | 预应力                                                       |
| COMBIN       | [`SPRG`](#SPRG-线弹簧)  | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| UNCOMBIN     | [`SPRG`](#SPRG-线弹簧)  | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| ROCOMBIN     | [`SPRG`](#SPRG-转角弹簧) | `SPDP`/`弹簧刚度与阻尼系数`, `EULER`/`欧拉弹簧`, `CARDEN`/`万向节弹簧`, `TORSION`/`屈扭弹簧` |
| BUSHING      | [`SPRG`](#SPRG-线弹簧)   | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| MASS         | [`MASS`](#MASS-集中质量)   | 集中质量和惯性矩                                             |
| FPB          | [`FPB`](#FPB-摩擦摆)    | 摩擦摆相关系数                                               |
| PADM         | [`PADM`](#PADM-颗粒阻尼器)    | 颗粒阻尼器相关系数                                               |

### PRES-索: 

> rNo, rName, `STRESS`, m_sig<br>
> rNo, rName, `FORCE`, m_fn<br>
> rNo, rName, `LENGTH`, m_L0<br>

1. `STRESS`- 预应力<br>
2. `FORCE`- 预轴力<br>
3. `LENGTH`- 原长 <br>

### PRES-膜: 

> rNo, rName, `STRESS`, m_sigx, m_sigy<br>
> rNo, rName, `AXIS`, e1x,e1y,e1z,e2x,e2y,e2z<br>

1. `STRESS`- 预应力{m_sigx, m_sigy主应力}<br>
2. `AXIS`- 主应力方向<br>

### SPRG-线弹簧: 

> rNo, rName, `K`, kx, ky, kz<br>
> rNo, rName, `C`, cx, cy, cz<br>
> rNo, rName, `ALPHA`, αx, αy, αz<br>
> rNo, rName, `MASS`, m_Mass<br>
> rNo, rName, `COR`, lcNo<br>

1. `K`- 刚度系数<br>
2. `C`- 阻尼系数<br>
3. `ALPHA`- 粘性系数<br>
4. `MASS`- 单元质量<br>
5. `COR`- 局部坐标系<br>

### SPRG-转角弹簧: 

> rNo, rName, `SUB`,  `SPDP`/`EULER`/`CARDEN`/`TORSION`<br>
> rNo, rName, `K`, kx, ky, kz<br>
> rNo, rName, `C`, cx, cy, cz<br>
> rNo, rName, `ALPHA`, αx, αy, αz<br>
> rNo, rName, `MASS`, m_Mass<br>
> rNo, rName, `COR`, lcNo<br>

1. `SUB`- 确定转角弹簧模型<br>
2. `K`- 转角刚度系数<br>
3. `C`- 转角阻尼系数<br>
4. `ALPHA`- 转角粘性系数<br>
5. `MASS`- 单元质量<br>
6. `COR`- 局部坐标系

### MASS-集中质量:

> rNo, rName, `MASS`, mass_x, mass_y, mass_z<br>
> rNo, rName, `IM`, imxx, imyy, imzz, imxy, imyz, imxz<br>
> rNo, rName, `COR`, lcNo<br>

1. `MASS`- 附加的集中质量<br>
2. `IM`- 附加的集中转动惯量<br>
3. `COR`- 局部坐标系<br>

### FPB-摩擦摆: 

> rNo, rName, `K`, kh, kv<br>
> rNo, rName, `NU`, ud, us, v<br>
> rNo, rName, `L`, L1, L2, LT, LB<br>
> rNo, rName, `MASS`, m_Mass<br>
> rNo, rName, `COR`, lcNo<br>
> rNo, rName, `R`, R1, R2, H<br>

1. `K`- 刚度系数 { kh-初始水平刚度，kv-竖向刚度`默认为0定义为无穷大` }<br>
2. `NU`-摩擦力系数 { ud-动摩擦系数，us-静摩擦系数， v-指数随速度变化率 }<br>
3. `L`-活动宽度(摩擦摆单元) { L1-上滑块活动宽度，L2-下滑块活动宽度，LT-轴承上缘宽度，LB-轴承下缘宽度 }<br>
   `L`-活动宽度(摩擦面单元) { L1-x向活动宽度，L2-y向活动宽度 }<br>
4. `MASS`- 单元质量<br>
5. `COR`- 局部坐标系<br>
6. `R`-曲率半径(仅用于摩擦摆单元有效) { R1-上滑块曲率半径， R2-下滑块曲率半径，H-轴承高度 }<br>

### PADM-颗粒阻尼器: 
> rNo, rName, `K1`, k, e<br>
> rNo, rName, `K2`, k, e<br>
> rNo, rName, `NU1`, ud, us, v<br>
> rNo, rName, `NU2`, ud, us, v<br>
> rNo, rName, `R`, R1, R2<br>
> rNo, rName, `SAVE`, 1 or 0<br>
> rNo, rName, `X`, 10, 10, 10, 10<br>

1. `K1`- 颗粒间法向参数 { k-嵌入刚度，e-速度恢复系数 }<br>
2. `K2`- 颗粒与壁法向参数 `默认与K1相同` { k-嵌入刚度，e-速度恢复系数 }<br>
3. `NU1`- 颗粒间切向参数 { ud-动摩擦系数，us-静摩擦系数，v-指数随速度变化率 }<br>
4. `NU2`- 颗粒与壁切向参数 `默认与NU1相同` { ud-动摩擦系数，us-静摩擦系数，v-指数随速度变化率 }<br>
5. `R`-颗粒半径 { R1-颗粒外径，R2-颗粒内径 }<br>
5. `SAVE`-颗粒结果存储设置 { 1-存储，0-不存储 }<br>
6. `X`-颗粒布置(可多行) { 单项-x向个数，多项-y向个数，多行-z向个数 }<br>

## 示例

```c
/REAL_CONSTANT/
1, real_spring, TYPE, SPRG
1, real_spring, K, 1000, 1000, 1000
1, real_spring, C, 2.4, 2.4, 2.4
1, real_spring, ALPHA, 0.2, 0.2, 0.2
1, real_spring, MASS, 1000
    
2, real_stress, TYPE, PRES
2, real_stress, STRESS, 1e8
    
3, rfps, TYPE, FPS
3, rfps, K, 3000, 0
3, rfps, NU, 0.035, 0.025, 20
3, rfps, R, 2.12, 2.12, 0.43
3, rfps, L, 1.02, 1.02, 0.22, 0.22
3, rfps, COR, 1
3, rfps, MASS, 0.2
    
4, real_NTS3D, TYPE, CTCT3
##
```

------
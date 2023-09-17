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
**实常数类别及子类别**

| Element Type | TYPE    | SUBTYPE                                                      |
| ------------ | ------- | ------------------------------------------------------------ |
| CABLE        | `PRES`  | 预应力                                                       |
| MEMBRANCE    | `PRES`  | 预应力                                                       |
| COMBIN       | `SPRG`  | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| UNCOMBIN     | `SPRG`  | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| ROCOMBIN     | `SPRG`  | `SPDP`/`弹簧刚度与阻尼系数`, `EULER`/`欧拉弹簧`, `CARDEN`/`万向节弹簧`, `TORSION`/`屈扭弹簧` |
| BUSHING      | `SPRG`  | `SPDP`/`弹簧刚度与阻尼系数`                                  |
| MASS         | `MASS`  | 集中质量和惯性矩                                             |
| FPS          | `FPS`   | 摩擦摆相关系数                                               |
| ContactTri   | `CTCT3` | 三角形接触，无参数                                           |

### PRES（索）: 

> rNo, rName, `STRESS`, m_sig                                  	//`STRESS`- 预应力<br>
> rNo, rName, `FORCE`, m_fn										 //`FORCE`- 预轴力<br>
> rNo, rName, `LENGTH`, m_L0									  //`LENGTH`- 原长 <br>

### PRES（膜）: 

> rNo, rName, `STRESS`, m_sigx, m_sigy					//`STRESS`- 预应力{m_sigx, m_sigy主应力}<br>
> rNo, rName, `AXIS`, e1x,e1y,e1z,e2x,e2y,e2z        //`AXIS`- 主应力方向<br>

### SPRG（线弹簧）: 

> rNo, rName, `K`, kx, ky, kz										//`K`- 刚度系数<br>
> rNo, rName, `C`, cx, cy, cz										 //`C`- 阻尼系数<br>
> rNo, rName, `ALPHA`, αx, αy, αz							  //`ALPHA`- 粘性系数<br>
> rNo, rName, `MASS`, m_Mass								  //`MASS`- 单元质量<br>
> rNo, rName, `COR`, lcNo											//`COR`- 局部坐标系<br>

### SPRG（转角弹簧）: 

> rNo, rName, `SUB`,  `SPDP`/`EULER`/`CARDEN`/`TORSION`		//`SUB`- 确定转角弹簧模型<br>
> rNo, rName, `K`, kx, ky, kz													 //`K`- 转角刚度系数<br>
> rNo, rName, `C`, cx, cy, cz													 //`C`- 转角阻尼系数<br>
> rNo, rName, `ALPHA`, αx, αy, αz											 //`ALPHA`- 转角粘性系数<br>
> rNo, rName, `MASS`, m_Mass												//`MASS`- 单元质量<br>
> rNo, rName, `COR`, lcNo														//`COR`- 局部坐标系

### MASS:

> sNo, sName, `MASS`, mass_x, mass_y, mass_z				//`MASS`- 附加的集中质量<br>
> sNo, sName, `IM`, imxx, imyy, imzz, imxy, imyz, imxz		//`MASS`- 附加的集中转动惯量<br>
> rNo, rName, `COR`, lcNo											//`COR`- 局部坐标系<br>

### FPS: 

> rNo, rName, `K`, kh, kv							//`K`- 刚度系数 { kh初始水平刚度，kv竖向刚度`默认为0定义为无穷大`}<br>
> rNo, rName, `NU`, ud, us, v												 //`NU`-摩擦力系数 { ud动摩擦系数，us静摩擦系数， v指数随速度变化率 }<br>
> rNo, rName, `R`, R1, R2, H												  //`R`-曲率半径 { R1上滑块曲率半径， R2下滑块曲率半径，H轴承高度 }<br>
> rNo, rName, `L`, L1, L2, LT, LB											//`L`-活动宽度 { L1上滑块活动宽度， R2下滑块活动宽度，LT轴承上缘宽度，LB轴承下缘宽度 }<br>
> rNo, rName, `MASS`, m_Mass											 //`MASS`- 单元质量<br>
> rNo, rName, `COR`, lcNo													 //`COR`- 局部坐标系<br>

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
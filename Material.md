# 材料 `/MATERIAL/`

## 材料定义
材料定义由多行命令完成，首行定义材料编号、名称和类型，后续行定义材料通用参数和弹塑性行为参数。

**输入格式**

> /MATERIAL/<br />
> mNo, mName, `TYPE` , typeName<br />
> mNo, mName, `{ParamName}`, param<br />
> ##<br />

**参数说明**

1. mNo: 材料编号, 从1开始
2. mName: 材料名称, 不能重名。建议mat_材料编号
3. typeName: 材料种类名，具体见表2.1
4. `{ParamName}`：通用关键词：`DENS`/ `EM`/ `NU`/ `RDMP`/ `FRACTURE`/ `SUB`/ `COLOR`等。其他具体见注释
5. param：参数值。具体见注释

## 材料类型参数
**表 2.1 `TYPE`对应的材料种类名**

| 材料种类名                             | 包含参数（除通用）                         | 维度                                    |
| -------------------------------------- | ------------------------------------------ | --------------------------------------- |
| [`LE`/ `线弹性本构`](#通用)                    |                                            | 1D/ 2D/ 3D                              |
| [`BILH`/ `双线性强化本构`](#BILH)              | `NONH`/ `ISOH`/ `KINH`/ `COMH`             | 1D/ 2D/ 3D                              |
| [`CONC2`/ `Concrete02 本构`](#CONC2)             | `COMP`/ `TENS`                             | 1D                                     |
| [`DP`/ `Drucker-Prager 本构`](#DP)         | `DP`                                       | 2D/ 3D                                  |
| [`SGMP`/ `钢材GMP本构`](#SGMP)                  | `BHI`/ `R`/ `COMP`/ `TENS`                 | 1D                                      |
| [`BW`/ `Bouc‑Wen滞回本构`](#BW)          | `RATIO`/ `PARAM`                           | 1D                                      |
| [`CDP`/ `混凝土损伤塑性本构`](#CDP)            | `CDP_GEN`/ `CDP_TENS`/ `CDP_COMP`          | 1D/ 2D/ 3D                                  |
| [`HE`/ `超弹性本构`](#HE)                     | `NUM`/ `C01`/ `C10`/ `D1`/ `VAN`           | 1D/ 2D/ 3D                              |
| [`MISO`/ `多线性等向强化本构`](#MISO)            | `SKCU`/ `PLCU`                             | 1D                                      |
| [`MKIN`/ `多线性随动强化本构`](#MKIN)           | `SKCU`/ `PLCU`                             | 1D                                      |
| [`SHCM02`/ `钢材滞回本构`](#SHCM02)               | `SIG`/ `MONO`/ `SKELET`                    | 1D                                      |
| [`SHCM03`/ `钢材滞回本构(局部屈曲)`](#SHCM03)  | `BUCK`/ `SIG`/ `MONO`/ `SKELET`/ `FATIGUE` | 1D                                      |
| [`VE`/ `粘弹性本构`](#VE)                     | `K1`/ `G1`                                 | 1D/ 2D/ 3D                              |
| [`VISC`/ `黏滞性本构`](#VISC)                 | `C`                                        | 1D                              |
| [`LEADC`/ `铅芯滞回本构`](#LEADC)             | `TP`/ `B`/ `C`                             | 1D                                      |

### 通用：
> mNo, mName,  `DENS`, 7850<br />
mNo, mName,  `EM` , 2.1e11<br />
mNo, mName,  `NU` , 0.2<br />
mNo, mName,  `RDMP` , a,b<br />
mNo, mName,  `SUB` , 5<br />
mNo, mName,  `FRACTURE` , v1, v2 <br />
mNo, mName,  `COLOR` , r, g, b <br />

1. `DENS`- 密度<br />
2. `EM` - 弹性模量<br />
3. `NU` - 泊松比<br />
4. `RDMP` - 单元阻尼 { a-质量阻尼，b-刚度阻尼 }<br />
5. `SUB` - 子类别<br />
6. `FRACTURE` - 材料断裂 { v1-断裂应力`Pa`，v2-断裂释放能 J/m<sup>2</sup> ，暂时只有应力断裂准则} <br />
7. `COLOR` - 材料颜色定义 { r,g,b-颜色RGB值 }<br />

### BILH:

> mNo, mName, `NONH`,  sigCr<br />
mNo, mName, `ISOH`, sigCr, Hiso<br />
mNo, mName, `KINH`,  sigCr, Hkin<br />
mNo, mName, `COMH`, sigCr, Hiso, Hkin <br />
mNo, mName, `VP`, C, p <br />

1. `NONH`- 无强化 { sigCr-初始屈服应力`Pa` }<br />
2. `ISOH`- 等向强化 { sigCr-初始屈服应力`Pa`，Hiso-等向强化模量`Pa`}<br />
3. `KINH`- 随动强化 { sigCr-初始屈服应力`Pa`，Hkin-等向强化模量`Pa`}<br />
4. `CONH`- 混合强化 { sigCr-初始屈服应力`Pa`，Hiso-等向强化模量`Pa`，Hkin-等向强化模量`Pa`}<br />
5. `VP`- Cowper Symonds 模型应变率参数 { C-`s-1`，p-`\`}<br />

### CONC2：

> mNo, mName, `COMP`,  fc0, epsc0, fcu, epscu, lamda<br />
mNo, mName, `TENS`, ft, Ets<br />

1. `COMP`-受压参数 { fc0-28天受压强度`负值`,  epsc0-fc0处对应应变`负值`, fcu-残余强度`负值`  }<br />
2. `COMP`-受压参数 { epscu-fcu处对应应变,  lamda-epscu处卸载斜率与初始斜率的比值 }  <br />
3. `TENS`-受拉参数  { ft-抗拉强度; Ets-受拉软化刚度 }<br />

### DP：

> mNo, mName, `DP`, cohesion, phi, phif <br />

`DP`-相关参数 { cohesion-粘聚应力, phi-摩擦角`角度`, phif-剪胀角`角度`} <br />

### SGMP：

> mNo, mName, `BHI`,  sigCr, HardenRatio<br />
mNo, mName, `R`, R0, ChangeR1, ChangeR2<br />
mNo, mName, `COMP`, v1, v2  <br />
mNo, mName, `TENS`, v1, v2  <br />

1. `BHI`-相关参数 { sigCr-屈服应力, HardenRatio-hardening ratio (Esh/E0) }<br />
2. `R`-控制从弹性进入塑性时过度曲线曲率的经验参数 {R0取10-20，CR1=0.925；CR2=0.15；R0 - exp transition elastic-plastic}<br />
3. `COMP`-受压参数 { coefficient for isotropic hardening }<br />
4. `TENS`-受拉参数 { coefficient for isotropic hardening}<br />

### BW：

> mNo, mName, `RATIO`, ratio<br />
mNo, mName, `PARAM`, Fy, beta, gama, exp<br />

1. `RATIO`-屈服后刚度与弹性刚度比值<br />
2. `PARAM`-相关参数 {Fy-屈服强度，beta, gama-曲线形状参数`可限制和为1`，exp-曲线拐点锐化指数 }<br />

### CDP：

> mNo, mName,  `GEN`, ap, ratio, wt, wc, u, maxIter<br />
mNo, mName,  `ADT`, ec, Kc<br />
mNo, mName,  `TENS`, e, s, d<br />
mNo, mName,  `COMP`, e, s, d<br />

1. `GEN`-通用参数 {ap-膨胀角`默认30`, ratio-fb0/fc0, 初始双轴等效应力与单轴压缩应力比`默认1.16`, wt\wc-受拉\受压刚度回复系数, u-粘度系数，提高迭代收敛性`默认5e-4`, maxIter-最大迭代次数`默认10`}<br />
2. `ADT`-默认参数 {ec-偏心率`默认0.1`, Kc-拉压屈服应力比`默认2/3`}
2. `TENS`-受拉参数序列`复数条` {e-非弹性应变, s-名义应力, d-损伤因子}<br />
2. `COMP`-受压参数序列`复数条` {e-非弹性应变, s-名义应力, d-损伤因子}<br />

### HE：

> mNo, mName, `SUB`, subType<br />
mNo, mName, `NUM`,  n<br />           							
mNo, mName, `C01`, C01[4]<br />
mNo, mName, `C10`, C10[4]<br />
mNo, mName, `D1`, D1[4]<br />
mNo, mName, `VAN`, μ, λm, α, β<br />
mNo, mName, `PARAM`, S, A, m, C, e <br />

1. `SUB`-子类别 { Neo-Hookean, Mooney-Rivlin, Arruda-Boyce, Ogden, 多项式, 简化多项式, Van der Waals, Yeoh, Marlow`序号从1开始`}<br />
3. `NUM`-超弹性材料的组件数量 `n<=4`<br />
4. `C01`[4] = {C01, C02, C03, C12};<br />
5. `C10`[4] = { C10, C20, C30, C21};<br />
6. `D1`[4] = { D1, D2, D3, C11};<br />
7. `VAN`-Van der Waals模型相关参数<br />
8. `PARAM`-(可选)滞回相关参数 { S-组分B/组分A应力比, A-蠕变系数, m-正指数(>0), C-蠕变应变指数[-1,0], e-初始偏移值(>0) }<br />

### MISO：

> mNo, mName, `SKCU`, seq_name<br />
mNo, mName, `PLCU`, seq_name<br />

1. `SKCU`-应力应变曲线对应的序列名`与PLCU选其一`<br />
2. `PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`<br />

### MKIN：

> mNo, mName, `SKCU`, seq_name<br />
mNo, mName, `PLCU`, seq_name<br />

1. `SKCU`-应力应变曲线对应的序列名`与PLCU选其一`<br />
2. `PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`<br />

### SHCM02：

> mNo, mName, `SIG`, sigy, sigu<br />
mNo, mName, `MONO`, k1, k2, k3<br />
mNo, mName, `SKELET`, a, b0, b1, b2<br />

1. `SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }<br />
2. `MONO`-单调加载曲线控制参数<br />
3. `SKELET`-骨架曲线控制参数<br />

### SHCM03：

> mNo, mName, `SIG`, sigy, sigu<br />
mNo, mName, `MONO`, k1, k2, k3<br />
mNo, mName, `SKELET`, a, b0, b1, b2<br />
mNo, mName, `BUCK`, epscr<br />
mNo, mName, `FATIGUE`, fatibeta<br />

1. `SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }<br />
2. `MONO`-单调加载曲线控制参数<br />
3. `SKELET`-骨架曲线控制参数<br />
4. `BUCK`-局部屈曲临界应变<br />
5. `FATIGUE`-疲劳参数<br />

### VE：

> mNo, mName, `K1`, k, beta<br />
mNo, mName, `G1`, g, alpha<br />

1. `K1`-粘性体积模量参数 { k-短期体积模量增量, beta-体积变形粘性系数 }<br />
2. `G1`-粘性剪切模量参数 { g-短期剪切模量增量, alpha-剪切变形粘性系数 }<br />

### VISC：

> mNo, mName, `C`, c, alpha, bMaxwell<br />

1. `C`-阻尼参数 { c-阻尼系数, alpha-阻尼指数, bMaxwell-是否采用Maxwell模型`0或1，0则采用Kelvin` }<br />

### LEADC：

> mNo, mName, `SIG`, yl<br /> 
mNo, mName, `TP`, cl, E2, as, ks<br />
mNo, mName, `B`, b1, b2, b3, b4<br />
mNo, mName, `C`, c1, c2, c3, c4, c5, c6<br />

1. `SIG`-铅芯屈服力 `默认11.6MPa`<br />
2. `TP`-铅芯热力学相关参数 { cl-铅的比热容`默认130`, E2-铅温度系数`默认0.0069`, as-夹层钢热扩散率`默认1.4e-5`, ks-夹层钢导热系数`默认50` }<br />
3. `B`-铅芯滞回相关参数 {b1、b2、b3-一次、二次、三次系数，b4-控制方向转变时的过渡锐度}<br />
4. `C`-铅芯损伤与初始强化相关参数 {c1-橡胶scargging损伤系数, c2-铅芯损伤系数, c3、c4-橡胶Mullins影响系数, c5-铅芯初始强化缩放系数, c6-铅芯初始强化衰减系数}<br />

## 示例

```c
/MATERIAL/
// elestic
1, mat_LE, TYPE, LE
1, mat_LE, DENS, 7850.00
1, mat_LE, EM, 2.06e+11
1, mat_LE, NU, 0.30
1, mat_LE, RDMP, 0, 0
// concrete
2, mat_CONC2, TYPE, CONC2
2, mat_CONC2, DENS, 7850.00
2, mat_CONC2, EM, 2.06e+11
2, mat_CONC2, NU, 0.30
2, mat_CONC2, RDMP, 0.2, 0
2, mat_CONC2, COMP, -36.05E6, -0.00173, -18.03E6, -0.00365, 0.5
2, mat_CONC2, TENS, 3.22E6, 3250E6
// metal
3, mat_KINH, TYPE, BILH
3, mat_KINH, DENS, 7850.00
3, mat_KINH, EM, 2.06e+11
3, mat_KINH, NU, 0.30
3, mat_KINH, KINH, 235E9, 3E9
## 
```
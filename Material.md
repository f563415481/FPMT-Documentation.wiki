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

**表 2.1 `TYPE`对应的材料种类名**

| 材料种类名                             | 包含参数（除通用）                         | 维度                                    |
| -------------------------------------- | ------------------------------------------ | --------------------------------------- |
| [`LE`/ `线弹性本构`](#通用)                    |                                            | 1D/ 2D/ 3D                              |
| [`BILH`/ `双线性强化本构`](#BILH)              | `NONH`/ `ISOH`/ `KINH`/ `COMH`             | 1D/ 2D/ 3D                              |
| [`CONC2`/ `Concrete02 本构`](#CONC2)             | `COMP`/ `TENS`                             | 1D                                     |
| [`DP`/ `Drucker-Prager 本构`](#DP)         | `DP`                                       | 2D/ 3D                                  |
| [`SGMP`/ `钢材GMP本构`](#SGMP)                  | `BHI`/ `R`/ `COMP`/ `TENS`                 | 1D                                      |
| [`BoucWen`/ `Bouc‑Wen滞回本构`](#BOUCWEN)          | `RATIO`/ `PARAM`                           | 1D                                      |
| [`CDP`/ `混凝土损伤塑性本构`](#CDP)            | `CDP_GEN`/ `CDP_TENS`/ `CDP_COMP`          | 2D/ 3D                                  |
| [`HE`/ `超弹性本构`](#HE)                     | `NUM`/ `C01`/ `C10`/ `D1`/ `VAN`           | 1D/ 2D/ 3D                              |
| [`MISO`/ `多线性等向强化本构`](#MISO)            | `SKCU`/ `PLCU`                             | 1D                                      |
| [`MKIN`/ `多线性随动强化本构`](#MKIN)           | `SKCU`/ `PLCU`                             | 1D                                      |
| [`SHCM02`/ `钢材滞回本构`](#SHCM02)               | `SIG`/ `MONO`/ `SKELET`                    | 1D                                      |
| [`SHCM03`/ `钢材滞回本构(局部屈曲)`](#SHCM03)  | `BUCK`/ `SIG`/ `MONO`/ `SKELET`/ `FATIGUE` | 1D                                      |
| [`VE`/ `粘弹性本构`](#VE)                     | `K1`/ `G1`                                 | 1D/ 2D/ 3D                              |

#### 注释
##### 通用：

> mNo, mName,  `DENS`, 7850 $~~~~~~~~~$  <br />
//`DENS`- 密度<br />
> mNo, mName,  `EM` , 2.1e11 $~~~~~~~~$  <br />
//`EM` - 弹性模量<br />
> mNo, mName,  `NU` , 0.2 $~~~~~~~~~~~~$  <br />
//`NU` - 泊松比<br />
> mNo, mName,  `RDMP` , a,b $~~~~~~~~~$  <br />
//`RDMP` - 单元阻尼 { a-质量阻尼，b-刚度阻尼 }<br />
> mNo, mName,  `SUB` , 5 $~~~~~~~~~~~~$             <br />         	 
//`SUB` - 子类别<br />
> mNo, mName,  `FRACTURE` , v1, v2 $~~$<br />         
//`FRACTURE` - 材料断裂 { v1-断裂应力`Pa`，v2-断裂释放能 J/m<sup>2</sup> ，暂时只有应力断裂准则} <br />
> mNo, mName,  `COLOR` , r, g, b $~~~~$   <br />             
//`COLOR` - 材料颜色定义 { r,g,b-颜色RGB值 }<br />

##### BILH:

> mNo, mName, `NONH`,  sigCr $~~~~~~~~~~~~$                                                 //`NONH`- 无强化 { sigCr-初始屈服应力`Pa` }<br />
> mNo, mName, `ISOH`, sigCr, Hiso $~~~~~~~$                                        //`ISOH`- 等向强化 { sigCr-初始屈服应力`Pa`，Hiso-等向强化模量`Pa`}<br />
> mNo, mName, `NONH`,  sigCr, Hkin $~~~~~~$                                       //`KINH`- 随动强化 { sigCr-初始屈服应力`Pa`，Hkin-等向强化模量`Pa`}<br />
> mNo, mName, `COMH`, sigCr, Hiso, Hkin $~$ 							 //`CONH`- 混合强化 { sigCr-初始屈服应力`Pa`，Hiso-等向强化模量`Pa`，Hkin-等向强化模量`Pa`}<br />

##### CONC2：

> mNo, mName, `COMP`,  fc0, epsc0, fcu, epscu, lamda     //`COMP`-受压参数 { fc0-28天受压强度`负值`,  epsc0-fc0处对应应变`负值`, fcu-残余强度`负值`  }<br />
>                                                                                     			   //`COMP`-受压参数 { epscu-fcu处对应应变,  lamda-epscu处卸载斜率与初始斜率的比值 }  <br />
> mNo, mName, `TENS`, ft, Ets                          					 //`TENS`-受拉参数  { ft-抗拉强度; Ets-受拉软化刚度 }<br />

##### DP：

> mNo, mName, `DP`, cohesion, phi, phif    						//`DP`-相关参数 { cohesion-粘聚应力, phi-摩擦角`角度`, phif-剪胀角`角度`} <br />

##### SGMP：

> mNo, mName, `BHI`,  sigCr, HardenRatio    					//`BHI`-相关参数 { sigCr-屈服应力, HardenRatio-hardening ratio (Esh/E0) }<br />
> mNo, mName, `R`, R0, ChangeR1, ChangeR2           	   //`R`-控制从弹性进入塑性时过度曲线曲率的经验参数 {R0取10-20，CR1=0.925；CR2=0.15；R0 - exp transition elastic-plastic}<br />
> mNo, mName, `COMP`, v1, v2  											//`COMP`-受压参数 { coefficient for isotropic hardening }<br />
> mNo, mName, `TENS`, v1, v2  											// `TENS`-受拉参数 { coefficient for isotropic hardening}<br />

##### BOUCWEN：

> mNo, mName, `RATIO`, ratio											//`RATIO`-屈服后刚度与弹性刚度比值<br />
> mNo, mName, `PARAM`, Fy, beta, gama, exp				  //`PARAM`-相关参数 {Fy-屈服强度，beta, gama-曲线形状参数`可限制和为1`，exp-曲线拐点锐化指数 }<br />

##### CDP：

> mNo, mName,  `CDP_GEN`, ap, Maxite<br />
> mNo, mName,  `CDP_TENS`, ft, at, Dt, gt, wt, Ttorren<br />
> mNo, mName,  `CDP_COMP`, fc, ratio, Dc, gc, wc,  Ctorren<br />

##### HE：

> mNo, mName, `SUB`, subType                            //`SUB`-子类别 { Neo-Hookean, Mooney-Rivlin, Arruda-Boyce, Ogden, 多项式, 简化多项式, Van der Waals, Yeoh, Marlow`序号从1开始`}<br />
> mNo, mName, `NUM`,  n           							//`NUM`-超弹性材料的组件数量 `n<=4`<br />
> mNo, mName, `C01`, C01[4]                               //`C01`[4] = {C01, C02, C03, C12};<br />
> mNo, mName, `C10`, C10[4]                               //`C10`[4] = { C10, C20, C30, C21};<br />
> mNo, mName, `D1`, D1[4]                                  //`D1`[4] = { D1, D2, D3, C11};<br />
> mNo, mName, `VAN`, μ, λm, α, β                        //`VAN`-Van der Waals模型相关参数<br />
> mNo, mName, `PARAM`, S, A, m, c, e                  //(可选)`PARAM`-滞回相关参数 { S-组分B/组分A应力比, A-蠕变系数, m-正指数(>0), C-蠕变应变指数[-1,0], e-零值时的修正系数(1e-X) }<br />

##### MISO：

> mNo, mName, `SKCU`, seq_name					//`SKCU`-应力应变曲线对应的序列名`与PLCU选其一`<br />
> mNo, mName, `PLCU`, seq_name					//`PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`<br />

##### MKIN：

> mNo, mName, `SKCU`, seq_name					//`SKCU`-应力应变曲线对应的序列名`与PLCU选其一`<br />
> mNo, mName, `PLCU`, seq_name					//`PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`<br />

##### SHCM02：

> mNo, mName, `SIG`, sigy, sigu   					//`SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }<br />
> mNo, mName, `MONO`, k1, k2, k3    			   //`MONO`-单调加载曲线控制参数<br />
> mNo, mName, `SKELET`, a, b0, b1, b2 	     //`SKELET`-骨架曲线控制参数<br />

##### SHCM03：

> mNo, mName, `SIG`, sigy, sigu   					//`SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }<br />
> mNo, mName, `MONO`, k1, k2, k3   				 //`MONO`-单调加载曲线控制参数<br />
> mNo, mName, `SKELET`, a, b0, b1, b2 	     //`SKELET`-骨架曲线控制参数<br />
> mNo, mName, `BUCK`, epscr    					  //`BUCK`-局部屈曲临界应变<br />
> mNo, mName, `FATIGUE`, fatibeta    		    //`FATIGUE`-疲劳参数<br />

##### VE：

> mNo, mName, `K1`, k, beta          //`K1`-粘性体积模量参数 { k-短期体积模量增量, beta-体积变形粘性系数 }<br />
> mNo, mName, `G1`, g, alpha        //`G1`-粘性剪切模量参数 { g-短期剪切模量增量, alpha-剪切变形粘性系数 }<br />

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
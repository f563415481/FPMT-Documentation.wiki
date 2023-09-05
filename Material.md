# 材料 `/MATERIAL/`

## 材料定义

材料定义由多行命令完成，首行定义材料编号、名称和类型，后续行定义材料通用参数和弹塑性行为参数。

**输入格式**

```c
/MATERIAL/
mat_id, mat_name, TYPE, [mat_type]
mat_id, mat_name, KEYWORD, ...
mat_id, mat_name, KEYWORD, ...
##
```

**参数说明**
参数 | 说明
--- | ---
mat_id    | 材料编号, 从1开始, 必须连续编号 
mat_name  | 材料名称, 自定义, 不能重名 
[mat_type](#材料类型参数)  | 材料类型关键词 
`KEYWORD` | 参数关键词 

## 材料通用参数定义

材料通用参数定义密度、弹性模量、泊松比等与材料本构类型无关的通用参数。[密度 `DENS`](#密度-dens), [弹性模量 `EM`](#弹性模量-em), [泊松比 `NU`](#泊松比-nu), [材料阻尼 `RDMP`](#材料阻尼-rdmp-optional), [材料断裂参数 `FRAC`](#材料断裂参数-frac-optional), [子类别 `SUB`](#子类别-sub-optional), [颜色 `COLOR`](#颜色-color-optional)。

### 密度 `DENS` 
```c
mat_id, mat_name, DENS, [rho]
```

参数 | 说明
--- | ---
`DENS`  | `KEYWORD`
rho     | 材料质量密度

```c
1, mat_LE, DENS, 7850.00
```

### 弹性模量 `EM`

```c
mat_id, mat_name, EM, [E]
```

参数 | 说明
--- | ---
`EM`    | `KEYWORD`
E       | 材料弹性模量

```c
1, mat_LE, EM, 2.06e+11
```

### 泊松比 `NU`

```c
mat_id, mat_name, NU, [nu]
```

参数 | 说明
--- | ---
`NU`    | `KEYWORD`
nu      | 材料泊松比

```c
1, mat_LE, NU, 0.30
```

### 材料阻尼 `RDMP` (Optional)

```c
mat_id, mat_name, RDMP, [alpha], [beta]
```

参数 | 说明
--- | ---
`RDMP`  | `KEYWORD`
alpha   | 材料质量阻尼系数
beta    | 材料刚度阻尼系数

```c
1, mat_LE, RDMP, 5, 0.01
```

### 材料断裂参数 `FRAC` (Optional)

```c
mat_id, mat_name, FRAC, [S_cr], [E_frac]
```

参数 | 说明
--- | ---
`FRAC`  | `KEYWORD`
S_cr    | 材料临界应力
E_frac  | 材料断裂释放能

```c
1, mat1, FRAC, 7.0e8, 12.25e3
```

### 子类别 `SUB` (Optional)

```c
mat_id, mat_name, SUB, [sub]
```

参数 | 说明
--- | ---
`SUB`    | `KEYWORD`
sub      | 材料子类别

```c
1, mat_LE, SUB, 5
```

### 颜色 `COLOR` (Optional)

```c
mat_id, mat_name, COLOR, [r], [g], [b]
```

参数 | 说明
--- | ---
`COLOR`  | `KEYWORD`
r,g,b    | 颜色RGB值

```c
1, mat_LE, COLOR, 0, 63, 136
```

## 材料类型参数

下表列出了平台目前支持的材料类型：

** `TYPE`对应的材料类型关键词**

| `TYPE`                             | 包含参数（除通用）                         | 维度                                    |
| -------------------------------------- | ------------------------------------------ | --------------------------------------- |
| [`LE`/ `线弹性本构`](#线弹性材料-le)    |                                            | 1D/ 2D/ 3D                              |
| [`BILH`/ `双线性强化本构`](#双线性混合强化材料-bilh)   | `NONH`/ `ISOH`/ `KINH`/ `COMH`             | 1D/ 2D/ 3D                              |
| [`CONC2`/ `Concrete02 本构`](#concrete02材料-conc2)    | `COMP`/ `TENS`                             | Compr_Envlp, Tens_Envlp, Stress1D_CONS2 |
| [`DP`/ `Drucker-Prager 本构`](#drucker-prager-材料-dp) | `DP`                                       | 2D/ 3D                                  |
| [`SGMP`/ `钢材GMP本构`](#钢材gmp本构材料-sgmp)           | `BHI`/ `R`/ `COMP`/ `TENS`                 | 1D                                      |
| [`BoucWen`/ `Bouc‑Wen滞回本构`](#bouc‑wen滞回本构材料-boucwen)     | `RATIO`/ `PARAM`                  | 1D                                      |
| [`CDP`/ `混凝土损伤塑性本构`](#混凝土损伤塑性本构材料-cdp)     | `CDP_GEN`/ `CDP_TENS`/ `CDP_COMP`          | 2D/ 3D                                  |
| [`HE`/ `超弹性本构`](#超弹性本构材料-he)           | `NUM`/ `C01`/ `C10`/ `D1`/ `VAN`           | 1D/ 2D/ 3D                              |
| [`MISO`/ `多线性等向强化本构`](#多线性等向强化本构材料-miso)     | `SKCU`/ `PLCU`                             | 1D                                      |
| [`MKIN`/ `多线性随动强化本构`](#多线性随动强化本构材料-mkin)     | `SKCU`/ `PLCU`                             | 1D                                      |
| [`SHCM02`/ `钢材滞回本构`](#多钢材滞回本构材料-shcm02)        | `SIG`/ `MONO`/ `SKELET`                    | 1D                                      |
| [`SHCM03`/ `钢材滞回本构(考虑局部屈曲)`](#钢材滞回本构(考虑局部屈曲)材料-shcm03) | `BUCK`/ `SIG`/ `MONO`/ `SKELET`/ `FATIGUE` | 1D                        |
| [`VE`/ `粘弹性本构`](#粘弹性本构材料-ve)         | `K1`/ `G1`                                 | 1D/ 2D/ 3D                              |

### 线弹性材料 `LE`

线弹性材料，使用通用参数输入即可，例如：
```c
1, mat_LE, TYPE, LE
1, mat_LE, DENS, 7850.00
1, mat_LE, EM, 2.06e+11
1, mat_LE, NU, 0.30
```

### 双线性混合强化材料 `BILH`

基于 J2 塑性理论，融合双线性等向强化、双线性随动强化的双线性混合强化材料。通过关键词 `NONH`、`ISOH`、`KINH`或`COMH`设置塑性强化的类型，例如：
```c
1, mat_NONH, TYPE, BILH
1, mat_NONH, NONH, 235E9
2, mat_ISOH, TYPE, BILH
2, mat_ISOH, ISOH, 235E9, 2E9
3, mat_KINH, TYPE, BILH
3, mat_KINH, KINH, 235E9, 2E9
4, mat_COMH, TYPE, BILH
4, mat_COMH, COMH, 235E9, 1E9, 1E9
```

#### 无强化 `NONH`

```c
mat_id, mat_name, NONH, [S_cr]
```

参数 | 说明
--- | ---
`NONH`  | `KEYWORD`
S_cr    | 屈服强度

#### 等向强化 `ISOH`

```c
mat_id, mat_name, ISOH, [S_cr], [H_iso]
```

参数 | 说明
--- | ---
`ISOH`  | `KEYWORD`
S_cr    | 屈服强度          
H_iso   | 等向强化模量

#### 随动强化 `KINH`

```c
mat_id, mat_name, KINH, [S_cr], [H_kin]
```

参数 | 说明
--- | ---
`KINH`  | `KEYWORD` 
S_cr    | 屈服强度           
H_kin   | 随动强化模量 

#### 混合强化 `COMH`

```c
mat_id, mat_name, COMH, [S_cr], [H_iso], [H_kin]
```

参数 | 说明
--- | ---
`KINH` | `KEYWORD` 
S_cr   | 屈服强度           
H_iso  |  等向强化模量 
H_kin  |  随动强化模量 

### Drucker-Prager 材料 `DP`

采用非关联流动法则的线性 Drucker-Prager 材料。通过关键词 `LDP` 设置塑性参数。

```c
mat_id, mat_name, LDP, [cohesion], [phi], [phi_f]
```

参数 | 说明
--- | ---
`LDP`     | `KEYWORD`
cohesion  | 材料粘聚力
phi       | 摩擦角，角度制
phi_f     | 剪胀角，角度制

```c
1, mat_DP, TYPE, DP
1, mat_DP, LDP, 3e6, 12.0, 0.0 
```

### Concrete02材料 `CONC2`

基于修正Kent-Park受压区骨架曲线、Yassin滞回规则，并考虑线性软化的受拉性能的一维混凝土本构，需要同时设置受压区 `COMP` 和受拉区 `TENS` 本构曲线参数。

```c
1, mat_CONC2, TYPE, CONC2
1, mat_CONC2, COMP, -36.05E6, -0.00173, -18.03E6, -0.00365, 0.5
1, mat_CONC2, TENS, 3.22E6, 3250E6
```

#### 受压区参数 `COMP`

```
mat_id, mat_name, COMP, [fc0], [ec0], [fcu], [ecu], [lambda]
```

参数 | 说明
--- | ---
`COMP` | `KEYWORD`                         
fc0    | 混凝土受压强度（取负值）                 
ec0    | 混凝土受压强度对应受压应变（取负值）     
fcu    | 混凝土受压极限强度（取负值）             
ecu    | 混凝土受压极限强度对应受压应变（取负值） 
lambda | 

#### 受拉区参数 `TENS`

```
mat_id, mat_name, TENS, [ft], [Ets]
```

参数 | 说明
--- | ---
`TENS`  | `KEYWORD`   
ft      | 混凝土受拉强度     
Ets     | 混凝土受压软化模量 

### 钢材GMP本构材料 `SGMP`

包含参数`BHI`, `R`, `COMP`, `TENS`。具体参数可参考[网页](https://opensees.berkeley.edu/wiki/index.php/Steel02_Material_--_Giuffr%C3%A9-Menegotto-Pinto_Model_with_Isotropic_Strain_Hardening)。
#### `BHI`
```c
mat_id, mat_name, BHI, [sigCr], [HardenRatio] 
```

参数 | 说明
--- | ---
`BHI`     | `KEYWORD`
sigCr     | 屈服应力
HardenRatio  | 硬化率 (Esh/E0)

#### `R`
```c
mat_id, mat_name, R, [R0], [ChangeR1], [ChangeR2]
```


参数 | 说明
--- | ---
`R`     | `KEYWORD`
R0      | 控制从弹性进入塑性时过度曲线曲率的经验参数
ChangeR1  | 
ChangeR2  | 

推荐值：R0取10-20，CR1=0.925；CR2=0.15；

#### `COMP` 受压参数
```c
mat_id, mat_name, COMP, [v1], [v2] 
```

参数 | 说明
--- | ---
`COMP`     | `KEYWORD`
v1      | coefficient for isotropic hardening
v2      | 

#### `TENS` 受拉参数
```c
mat_id, mat_name, TENS, [v1], [v2] 
```

参数 | 说明
--- | ---
`TENS`     | `KEYWORD`
v1      | coefficient for isotropic hardening
v2      | 

### Bouc‑Wen滞回本构材料 `BoucWen`

包含参数`RATIO`, `PARAM`。
#### `RATIO`
```c
mat_id, mat_name, RATIO, [ratio]
```

参数 | 说明
--- | ---
`RATIO`     | `KEYWORD`
ratio       | 屈服后刚度与弹性刚度比值

#### `PARAM`
```c
mat_id, mat_name, PARAM, [Fy], [beta], [gama], [exp]		
```

参数 | 说明
--- | ---
`PARAM`     | `KEYWORD`
Fy          | 屈服强度
beta        | 曲线形状参数
gama        | 曲线形状参数
exp         | 曲线拐点锐化指数

`beta`和`gama``可限制和为1`

### 混凝土损伤塑性本构材料 `CDP`

包含参数`CDP_GEN`, `CDP_TENS`, `CDP_COMP`。
#### `CDP_GEN`
```c
mat_id, mat_name, `CDP_GEN`, [ap], [Maxite]
```

参数 | 说明
--- | ---
`CDP_GEN`     | `KEYWORD`
ap            | 
Maxite        |   

#### `CDP_TENS`
```c
mat_id, mat_name, `CDP_TENS`, [ft], [at], [Dt], [gt], [wt], [Ttorren]
```

参数 | 说明
--- | ---
`CDP_TENS`     | `KEYWORD`
ft            | 
at            | 
Dt            | 
gt            | 
wt            | 
Ttorren       | 
  
#### `CDP_COMP`
```c
mat_id, mat_name, `CDP_COMP`, [fc], [ratio], [Dc], [gc], [wc], [Ctorren]
```

参数 | 说明
--- | ---
`CDP_COMP`     | `KEYWORD`
fc            | 
ratio         | 
Dc            | 
gc            | 
wc            | 
Ctorren       | 

### 超弹性本构材料 `HE`

包含参数`SUB`, `NUM`, `C01`, `C10`, `D1`, `VAN`。

```c
mat_id, mat_name, SUB, [subType]             //`SUB`-子类别 { Neo-Hookean, Mooney-Rivlin, Arruda-Boyce, Ogden,
                                             多项式, 简化多项式, Van der Waals, Yeoh, Marlow`序号从1开始`}
mat_id, mat_name, NUM, [n ]          	    //`NUM`-超弹性材料的组件数量 `n<=4`
mat_id, mat_name, C01, [C01[4]]             //`C01`[4] = {C01, C02, C03, C12};
mat_id, mat_name, C10, [C10[4]]             //`C10`[4] = { C10, C20, C30, C21};
mat_id, mat_name, D1, [D1[4]]               //`D1`[4] = { D1, D2, D3, C11};
mat_id, mat_name, VAN, [μ], [λm], [α], [β]          //`VAN`-Van der Waals模型相关参数
```

### 多线性等向强化本构材料 `MISO`

包含参数`SKCU`, `PLCU`。

```c
mat_id, mat_name, SKCU, [seq_name]	    //`SKCU`-应力应变曲线对应的序列名`与PLCU选其一`
mat_id, mat_name, PLCU, [seq_name]	    //`PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`
```

### 多线性随动强化本构材料 `MKIN`

包含参数`SKCU`, `PLCU`。

```c
mat_id, mat_name, SKCU, [seq_name]	    //`SKCU`-应力应变曲线对应的序列名`与PLCU选其一`
mat_id, mat_name, PLCU, [seq_name]	    //`PLCU`-应力塑性应变曲线对应的序列名`与SKCU选其一`
```

### 多钢材滞回本构材料 `SHCM02`

包含参数`SIG`, `MONO`, `SKELET`。

```c
mat_id, mat_name, SIG, [sigy], [sigu]   	    //`SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }
mat_id, mat_name, MONO, [k1], [k2], [k3]    	    //`MONO`-单调加载曲线控制参数
mat_id, mat_name, SKELET, [a], [b0], [b1], [b2]     //`SKELET`-骨架曲线控制参数
```

### 钢材滞回本构(考虑局部屈曲)材料 `SHCM03`

包含参数`BUCK`, `SIG`, `MONO`, `SKELET`, `FATIGUE`。

```c
mat_id, mat_name, SIG, [sigy], [sigu]			//`SIG`-力学参数 { sigy-屈服应力，sigu-极限应力 }
mat_id, mat_name, MONO, [k1], [k2], [k3]   		//`MONO`-单调加载曲线控制参数
mat_id, mat_name, SKELET, [a], [b0], [b1], [b2] 	//`SKELET`-骨架曲线控制参数
mat_id, mat_name, BUCK, [epscr]    			//`BUCK`-局部屈曲临界应变
mat_id, mat_name, FATIGUE, [fatibeta]    		//`FATIGUE`-疲劳参数
```

### 粘弹性本构材料 `VE`

包含参数`K1`, `G1`。

```c
mat_id, mat_name, K1, [k], [beta]         //`K1`-粘性体积模量参数 { k-短期体积模量增量, beta-体积变形粘性系数 }
mat_id, mat_name, G1, [g], [alpha]        //`G1`-粘性剪切模量参数 { g-短期剪切模量增量, alpha-剪切变形粘性系数 }
```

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
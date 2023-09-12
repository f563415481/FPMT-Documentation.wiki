## 单元属性设置
```c
/ELEM_OPT/
TypeName, OPT0, OPT1... 
##
```
**参数说明**

1. TypeName : 单元类别
2. OPT0: 单元属性设置 Flag, 默认为 0

#### 6.3.1 BEAM

- **OPT0: 形函数设置**

  OPT0 = 0: E-B 梁
  OPT0 = 1: TIMOSHENKO 梁

#### 6.3.2 FIBER_BEAM

- **OPT0: 形函数设置**

  OPT0 = 0: E-B 梁
  OPT0 = 1: TIMOSHENKO 梁

#### 6.3.3 PLANE3

+ **OPT0: 应力模式设置**

  OPT0 = 0: 平面应变(默认)
  OPT0 = 1: 平面应力

#### 6.3.4 PLANE4

+ **OPT0: 应力模式设置**

  OPT0 = 0: 平面应变(默认)
  OPT0 = 1: 平面应力

- **OPT2和OPT3: 沙漏控制设置**`采用单点积分时`

  OPT2: ξ for anti-hourglass
  OPT3: κ for anti-hourglass

#### 6.3.5 BRICK

+ **OPT0: 积分点设置**

  OPT0 = 0: 全积分
  OPT0 = 1: 单点积分

- 单点积分下**OPT2和OPT3: 沙漏控制设置**

  OPT2: ξ for anti-hourglass
  OPT3: κ for anti-hourglass

- 全积分下**OPT2和OPT3: 体积粘度设置**

  OPT2: bulk_viscosity1`默认0.06`
  OPT3: bulk_viscosity2`默认1.2`

#### 6.3.6 LYHEX

- **OPT2和OPT3: 体积粘度设置**

  OPT2: bulk_viscosity1`默认0.06`
  OPT3: bulk_viscosity2`默认1.2`

#### 6.3.7 MITC3/MITC4

- **OPT0: 厚度方向积分点输出设置**

  OPT0: 范围在[-2,2]间，共五个积分点位置

- **OPT1: 薄厚壳界限设置**`默认为5`

  OPT1: 面特征长度与厚度的比值，大于该值为薄壳，小于该值为厚壳

- **OPT2和OPT3: 体积粘度设置**

  OPT2: bulk_viscosity1`默认0.06`
  OPT3: bulk_viscosity2`默认1.2`

- **OPT4: 简化计算设置**`默认为0`

  OPT4 >= 0: 简化模式
  OPT4 < 0: 非简化模式

#### 6.3.8 LYMITC4

- **OPT0: 厚度方向积分点输出设置**

  OPT0: 范围在[0,layerCount-1]间

- **OPT1: 薄厚壳界限设置**`默认为5`

  OPT1: 面特征长度与厚度的比值，大于该值为薄壳，小于该值为厚壳

- **OPT2和OPT3: 体积粘度设置**

  OPT2: bulk_viscosity1`默认0.06`
  OPT3: bulk_viscosity2`默认1.2`

- **OPT4: 简化计算设置**`默认为0`

  OPT4 >= 0: 开启简化模式
  OPT4 < 0: 不开启简化模式

**示例**

```c
/ELEM_OPT/
PLANE3, 1

PLANE4, 1, 0, 0.01, 0.02
    
// full integration
BRICK, 0, 0, 0.06, 1.2
LYHEX, 0, 0, 0.06, 1.2
    
// reduced integration (without anti-hourglass)
BRICK, 1
    
// reduced integration (with anti-hourglass)
BRICK, 1, 0, 1.0, 1.0

// 不开启简化模式
MITC3, 2, 10, 0.06, 1.2, -1
##
```

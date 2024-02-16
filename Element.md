# 单元 `/ELEM/`

## 单元定义

> /ELEM/<br>
> eNo, `TypeName`, [nNo1, nNo2, ... , nNon], rNo, sNo, mNo<br>
> ##<br>

**参数说明**

1. eNo : 单元序号, 从 1 开始编号
2. `TypeName`: 单元类别见表 6.1
3. [nNo1, nNo2, ... , nNon] : 单元质点序号, 个数为单元质点数, 见表 6.1
4.  rNo, sNo, mNo: 实常数序号, 截面序号, 材料序号, 不需要的序号可置-1或空格
5. Contact单元中，一般速度较小的面作为Target (Master) Surface; 同一接触对, 必须在Contact单元中设置相同的Contact实常数
6. Contact单元中, 3个质点按照 "右手螺旋定则" 确定单元外法线方向
7. Contact单元中, Target单元的Sect编号置为2, Slave的Sect编号置为0

**前置条件**
  - 质点`/NODE/`已定义
  - 实常数`/REAL_CONSTANT/`已定义（如果需要）
  - 截面`/SECTION/`已定义（如果需要）
  - 材料`/MATERIAL/`已定义（如果需要）

## 单元类型参数
**表 6.1 单元类别及参数**

| Element  Type |NdCount| REAL | SECT                                         | MAT                                            |
| ------------- | ----  | ---- | -------------------------------------------- | ---------------------------------------------- |
| `BEAM`/`梁`   | 2 | × | TUBE/RECT/ROUND/BOX/CUSTOM                    | LE/BILH/VE                            |
| `CABLE`/`索`  | 2 | PRES | TUBE/RECT/ROUND/BOX/CUSTOM             | LE/BILH/MISO/SGMP/SHCM2/HE                     |
| `TRUSS`/`杆` | 2 | PRES | TUBE/RECT/ROUND/BOX/CUSTOM             | LE/BILH/MISO/MKIN/CONC2/SGMP/SHCM2/SHCM3/BW/HE |
| `COMBIN`/`三维弹簧` | 2 | SPRG | ×                                          | ×                                      |
| `UNCOMBIN`/`单轴弹簧` | 2 | SPRG/× | ×                                          | BILH/MISO/MKIN/BW/HE/VE/×           |
| `MLCOMBIN`/`多元弹簧` | 2 | × | COLAYER | × |
| `ROCOMBIN`/`转角弹簧` | 4 | SPRG | ×                                          | ×                                            |
| `FPB`/`摩擦摆支座`  | 2 | FPB  | 竖向受力点序号                          | ×                                           |
| `FSURF`/`摩擦面`  | 2 | FPB  | 竖向受力点序号                          | ×                                           |
| `PADM`/`颗粒阻尼器`  | 8 | PADM | -1                          | LE                                           |
| `MASS`/`集中质量` | 1 | MASS | ×                                         | ×                                           |
| `MEMBRANE`/`三角形膜` | 3 | PRES | THICK                                        | LE/BILH/HE                          |
| `FIBER_BEAM`/`纤维梁` | 2 | × | TUBE/RECT/ROUND/BOX/FIBER                    | LE/BILH/CONC2/SGMP/SHCM2/SHCM3                 |
| `BUSHING`/`套筒` | 2 | × | ×                                         | ×                                            |
| `SHELL`/`经典薄壳` | 3 | × | THICK                                        | LE/BILH/HE                       |
| `DKGT`/`DKT+G9壳` | 3 | × | THICK                                        | LE/BILH/HE                          |
| `DKGQ`/`DKQ+G12壳` | 4 | × | THICK                                        | LE/BILH/HE                          |
| `MITC3`/`张量元素混合插值三角形壳` | 3 | × | THICK                                        | LE/BILH/HE                          |
| `MITC4`/`张量元素混合插值四边形壳` | 4 | × | THICK                                        | LE/BILH/HE                          |
| `LYMITC4`/`张量元素混合插值分层四边形壳` | 4 | × | COLAYER                                      | ×                       |
| `PLANE3`/`三角形平面` | 3 | × | ×                                         | LE/BILH/HE                       |
| `PLANE4`/`四边形平面` | 4 | × | ×                                         | LE/BILH/HE                       |
| `SOLID`/`四面体实体` | 4 | × | ×                                         | LE/BILH/DP/HE/VE                   |
| `BRICK`/`六面体实体` | 8 | × | ×                                         | LE/BILH/DP/HE/CDP/VE             |
| `LYHEX`/`分层六面体实体` | 8 | 分层方向（1,2,3） | COLAYER                                      | ×/LEADC                 |
| `CONTACT3`/`三角形接触面` | 3 | `CTCT3` | RECT| LE                                         |
| `CONTACT4`/`四边形接触面` | 4 | `CTCT3` | RECT| LE                                        |

## 示例

```c
/ELEM/
1, TRUSS, 1, 2, 1, 1, 1
2, CABLE, 2, 3, 1, 1, 1
3, COMBIN, 1, 2, 1, 0, 0
4, BEAM, 2, 3, 0, 1, 1
5, MEMBRANE, 1, 2, 12, 2, 5, 1
6, SHELL, 1, 2, 12, 0, 6, 1
7, PLANE3, 1, 2, 12, 0, 0, 1
8, SOLID, 1, 2, 11, 12, 0, 0, 1
9, BRICK, 1, 2, 3, 4, 5, 6, 7, 8, 0, 0, 1
10, CONTACT, 1, 2, 3, 1, 2, 0	//master/Target (sectNo=2)
##
```


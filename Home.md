## <img width="34" alt="Snipaste_2023-09-16_16-45-41" src="https://github.com/Psycho115/FPMT-Documentation/assets/80676839/3ebe3637-f859-4b85-9f17-cf36fbe3e368">  总说明

本文档为`FPM`平台模型文本文件`FPMT`格式的编写说明。`FPM`平台通过导入`.FPMT`格式文件实现建模，后续在平台中完成分析求解。

> **FPMT导入窗口**
<img width="318" alt="Snipaste_2023-09-16_16-48-04" src="https://github.com/Psycho115/FPMT-Documentation/assets/80676839/7121c54b-1558-4f9d-9e27-53b9145703e3">

> **FPMT导出窗口**
<img width="320" alt="Snipaste_2023-09-16_16-48-18" src="https://github.com/Psycho115/FPMT-Documentation/assets/80676839/a9b44c38-7d56-4e4d-bdcf-57660ec06875">


`FPMT`文件根据命令关键词出现的顺序从上至下读取，不同建模命令按照关键词 `/KEYWORD/` 与完结符号`##` 进行分块。不同建模命令存在各自的前置条件，编写时请注意命令说明中的**前置条件**说明。

## 示例

以下为`.FPMT`文件的简单示例。

```
/MATERIAL/
1, Material-1, TYPE, LE
1, Material-1, DENS, 7850
1, Material-1, EM, 2.1e+11
1, Material-1, NU, 0.3
##

/SECTION/
1, rect, TYPE, RECT, 
1, rect, SHAPE, 0.25, 0.25
##

/REAL_CONSTANT/
1, combinx, TYPE, SPRG
1, combinx, K, 938500, 469200, 0
1, combinx, C, 60500, 105000, 0
1, combinx, ALPHA, 0.8, 0.8, 0.8
1, combinx, MASS, 100
##

/NODE/
1, 0, 0, 0, 1
2, 1, 0, 0, 1
3, 2, 0, 0, 1
4, 3, 0, 0, 1
5, 4, 0, 0, 1
6, 5, 0, 0, 1
7, 6, 0, 0, 1
8, 7, 0, 0, 1
9, 8, 0, 0, 1
10, 9, 0, 0, 1
11, 10, 0, 0, 1
12, 10, 1, 0, 1
13, 10, 2, 0, 1
14, 10, 3, 0, 1
15, 10, 4, 0, 1
16, 10, 5, 0, 1
17, 10, 6, 0, 1
18, 10, 7, 0, 1
19, 10, 8, 0, 1
20, 10, 9, 0, 1
21, 10, 10, 0, 1
##

/ELEM/
1, BEAM, 1, 2, 0, 1, 1
2, BEAM, 2, 3, 0, 1, 1
3, BEAM, 3, 4, 0, 1, 1
4, BEAM, 4, 5, 0, 1, 1
5, BEAM, 5, 6, 0, 1, 1
6, BEAM, 6, 7, 0, 1, 1
7, BEAM, 7, 8, 0, 1, 1
8, BEAM, 8, 9, 0, 1, 1
9, BEAM, 9, 10, 0, 1, 1
10, BEAM, 10, 11, 0, 1, 1
11, BEAM, 11, 12, 0, 1, 1
12, BEAM, 12, 13, 0, 1, 1
13, BEAM, 13, 14, 0, 1, 1
14, BEAM, 14, 15, 0, 1, 1
15, BEAM, 15, 16, 0, 1, 1
16, BEAM, 16, 17, 0, 1, 1
17, BEAM, 17, 18, 0, 1, 1
18, BEAM, 18, 19, 0, 1, 1
19, BEAM, 19, 20, 0, 1, 1
20, COMBIN, 20, 21, 1, 0, 0
##

/NODE_SET/
CONS_SET, ENUMERATE, 1, 21
LOAD_SET1, ENUMERATE, 16
LOAD_SET2, ENUMERATE, 18
##

/ELEM_SET/
ELEM_SET, GENERATE, 1, 100, 2
##

/SEQUENCE/
seq1, DATA, 0.000000, 0.000000
seq1, DATA, 0.1, -1
##

/LOCAL_COR/
1, loc1, TYPE, FIXED
1, loc1, XL, 0.8, 0.6, 0
1, loc1, YL, -0.6, 0.8, 0
##

/CONSTRAINT/
CONS_1, STATIC, FIXED, , CONS_SET, 1, 2, 3, 4, 5, 6
##

/LOAD/
FORCE_1, STATIC, FORCE, , LOAD_SET1, 3, 500000
FORCE_2, DYNA, FORCE, 1, LOAD_SET2, 2, 100000, seq1
##

/STEP/
step_init, TYPE, INITIAL
step_init, CONSTRAINT, CONS_1, YES
step_dyna_1, TYPE, DYNA
step_dyna_1, TIME, 1e-4, 40
step_dyna_1, DAMPING, ON, 0.1, 0
step_dyna_1, LOAD, FORCE_1, YES, FORCE_2, YES
##
```


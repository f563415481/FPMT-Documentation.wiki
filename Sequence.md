# 时程序列  `\SEQUENCE\`

## 时程序列定义

时程序列定义由多行命令完成。可以通过 `DATA` 关键词每行定义序列中的一个（时间，值）对。另外，也可以通过 `MAXVAL` 关键词定义序列幅值。

> /SEQUENCE/ <br>
> seqName, `{ParamName}`, param<br>
> \#\#<br>

**参数说明**

1. seqName : 序列名称 
2. `{ParamName}`: 关键词，包含[`DATA`](#DATA), [`MAXVAL`](#通用), [`TIME`](#通用), [`RAMP`](#RAMP), [`SMOOTH`](#通用), [`TSHIFT`](#通用), [`SIN`](#SIN), [`SEIS`](#SEIS)
3. param：参数值。具体见注释

## 关键词说明

### DATA：

> seqName, `DATA`, t0,v0<br>

`DATA`- 序列数据 { t0-时刻，v0-对应值 }`可不按顺序输入`<br>

### RAMP：

> seqName, `RAMP`, t0<br>
> seqName, `RAMP`, t0, seg<br>

1. `RAMP`- 斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`}<br>
2. `RAMP`- 分段斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`，seg-分段数`每段一半时间斜坡一半时间平台` }<br>

### SIN：

> seqName, `SIN`, T, phase, samp, cirCount<br>

`SIN`- 生成正弦数据 { T-单个周期, phase-相位差/π, samp-单个周期采样点数`默认100`, cirCount-循环次数}<br>

### SEIS：

> seqName, `SEIS`, name, X, A<br>

1. `SEIS`- 文件导入式地震波数据 { name-地震波名称_测点名, X-方向分量, A-数据类别 加速度`A`、速度`V`、位移`D`}<br>
2. 地震波数据文件位于bin\x64\Release\SeismicWave中，需额外在Information.md文件内添加相关信息

### 通用：

> seqName, `MAXVAL`, 10.0<br>
> seqName, `TIME`, 2.5<br>
> seqName, `SMOOTH`, val<br>
> seqName, `TSHIFT`, dt<br>

1. `MAXVAL`- 将序列按照其最大值等比例缩放幅值<br>
2. `TIME` - 将序列按照其总时间等比例缩放时刻<br>
3. `SMOOTH` - 位移数据转速度数据时，数据点间的平滑系数`[0,0.5]` `默认0.05`<br>
4. `TSHIFT` - 序列时间偏移值<br>

## 示例

```c
/SEQUENCE/
seq1, DATA, 0.0, 0.0
seq1, DATA, 0.1, 0.05
seq1, DATA, 0.2, 0.15
seq1, MAXVAL, 0.2

seq2, RAMP, 0.8
seq2, TIME, 2.5
    
seq3, RAMP, 1.0, 5
seq3, TIME, 5.0
##
```

------
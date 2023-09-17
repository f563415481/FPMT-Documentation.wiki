# 时程序列  `\SEQUENCE\`

## 时程序列定义

时程序列定义由多行命令完成。可以通过 `DATA` 关键词每行定义序列中的一个（时间，值）对。另外，也可以通过 `MAXVAL` 关键词定义序列幅值。

> /SEQUENCE/ <br>
> seqName, `{ParamName}`, param<br>
> \#\#<br>

**参数说明**

1. seqName : 序列名称 
2. `{ParamName}`: 关键词，包含`DATA`,`MAXVAL`,`TIME`,`RAMP`
3. param：参数值。具体见注释

## 关键词说明

### DATA：

> seqName, `DATA`, t0,v0<br>

//`DATA`- 序列数据 { t0-时刻，v0-对应值 }`可不按顺序输入`<br>

### RAMP：

> seqName, `RAMP`, t0<br>
> seqName, `RAMP`, t0, seg<br>

//`RAMP`- 斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`}<br>
//`RAMP`- 分段斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`，seg-分段数`每段一半时间斜坡一半时间平台` }<br>

### 通用：

> seqName, `MAXVAL`, 10.0<br>
> seqName, `TIME`, 2.5<br>

//`MAXVAL`- 将序列按照其最大值等比例缩放幅值<br>
//`TIME` - 将序列按照其总时间等比例缩放时刻<br>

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
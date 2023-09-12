# 时程序列 `SEQUENCE`

## 时程序列定义

时程序列定义由多行命令完成。可以通过 `DATA` 关键词每行定义序列中的一个（时间，值）对。另外，也可以通过 `MAXVAL` 关键词定义序列幅值。

```c
/SEQUENCE/
seqName, `{ParamName}`, param
##
```

**参数说明**

1. seqName : 序列名称 
2. `{ParamName}`: 关键词，包含`DATA`,`MAXVAL`,`TIME`,`RAMP`
3. param：参数值。具体见注释

### 序列幅值 `MAXVAL` (Optional)

定义非零的序列最大值，会根据此值对整条序列进行缩放，缺省为 1.0。

```c
seq_name, MAXVAL, [factor]     //将序列按照其最大值等比例缩放幅值，非0
```

### `TIME` 

```c
seq_name, TIME, [factor]     //将序列按照其总时间等比例缩放时刻，非0
```

### 添加数据对 `DATA`

定义序列中的一个（时间，值）对，可以乱序。
时间点默认从 0 开始；如果未指定 0 时刻的值，则 0 时刻的值默认为 0.0。

```c
seq_name, DATA, [time_0], [value_0]     //序列数据 { time_0-时刻，value_0-对应值 }`可不按顺序输入`
``````

### `RAMP`

```c
seq_name, RAMP, t0          //`RAMP`- 斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`}
seq_name, RAMP, t0, seg     //`RAMP`- 分段斜坡加载数据 { t0-加载结束时刻`小于总时长，总时长为1`，seg-分段数`每段一半时间斜坡一半时间平台` }
``````

## 示例

```c
/SEQUENCE/
// sequence 1
seq1, DATA, 0.0, 0.0
seq1, DATA, 0.1, 0.05
seq1, DATA, 0.2, 0.15
seq1, MAXVAL, 0.2
// sequence 2
seq2, RAMP, 0.8
seq2, TIME, 2.5
    
seq3, RAMP, 1.0, 5
seq3, TIME, 5.0
##
```
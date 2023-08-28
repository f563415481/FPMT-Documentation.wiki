# 时程序列 `SEQUENCE`

## 时程序列定义

时程序列定义由多行命令完成。可以通过 `DATA` 关键词每行定义序列中的一个（时间，值）对。另外，也可以通过 `MAXVAL` 关键词定义序列幅值。

```c
/SEQUENCE/
seq_name, MAXVAL, [factor]
seq_name, DATA, [time], [value]
seq_name, DATA, [time], [value]
...
##
```

### 序列幅值 `MAXVAL` (Optional)

定义非零的序列最大值，会根据此值对整条序列进行缩放，缺省为 1.0。

```c
seq_name, MAXVAL, [factor]
```

参数 | 说明
-- | --
factor | 序列幅值，非零

### 添加数据对 `DATA`

定义序列中的一个（时间，值）对，可以乱序。
时间点默认从 0 开始；如果未指定 0 时刻的值，则 0 时刻的值默认为 0.0。

```c
seq_name, DATA, [time], [value]
``````

参数 | 说明
-- | --
time    | 时间点，非负
value   | 值

## 示例

```c
/SEQUENCE/
// sequence 1
seq01, MAX, 1.5
seq01, DATA, 3, 1
seq01, DATA, 4, -1
seq01, DATA, 1, 5
// sequence 2
seq02, DATA, 3, 2
seq02, DATA, 4, -0.05
seq02, DATA, 1, 0.5
##
```
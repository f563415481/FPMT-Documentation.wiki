# 求解步设置  `/STEP/`
> /STEP/<br>
> step_name, `TYPE`, typeName<br>
> step_name, `TIME`, dt, t_total<br>
> step_name, `DAMPING`, ON/OFF, α, β<br>
> step_name, `OUTPUT`, count, step1, step2<br>
> step_name, `CONSTRAINT`, cons0, YES/NO, cons1, YES/NO, cons2, YES/NO...<br>
> step_name, `LOAD`, load0, YES/NO, load1, YES/NO, load2, YES/NO...<br>
> step_name, `CONTACT`, ctName<br>
> step_name, `INHERIT`, YES/NO<br>
> \#\#<br>

**表 16.1 求解步类别及参数**

| Type          | Description | TIME | DAMPING | OUTPUT |         CONSTRAINT          |    LOAD     | CONTACT | INHERIT |
| ------------- | ----------- | :--: | :-----: | :----: | :-------------------------: | :---------: | :-----: | :-----: |
| `INITIAL`     | 初始求解步  |  ×   |    ×    |   ×    | √，仅约束、初速度、初加速度 |      ×      |    ×    |    ×    |
| `STATIC`      | 静力求解步  |  √   |    √    |   √    |         √，时程除外         | √，时程除外 |    √    |    √    |
| `DYNA`        | 动力求解步  |  √   |    √    |   √    |              √              |      √      |    √    |    √    |
| `FORMFINDING` | 找形求解步  |  √   |    √    |   √    |         √，时程除外         | √，时程除外 |    √    |    √    |

**参数说明**

1. `TIME`: 计算时间设置 {dt-计算步长,  t_total-求解步总时长}   
2. `DAMPING`: 求解步全局瑞雷阻尼设置 {ON/OFF-开关,  α-质量阻尼,  β-刚度阻尼 }
3. `OUTPUT`: 求解步输出频率设置 {count-输出总次数, step1-输出起始子步, step2-输出结束子步`后面两项可跳过`}
4. `CONSTRAINT`: 求解步约束设置 { cons0-添加的约束组名称, YES/NO-后续步是否沿用}
5. `LOAD`: 求解步荷载设置 { load0-添加的荷载组名称, YES/NO-后续步是否沿用}
6. `CONTACT`: 求解步接触设置 { ctName-添加的接触组名称}
7. `INHERIT`: 求解步继承设置 {当前求解器位移是否继承至后续求解步`默认YES`}

## 示例

```C
/STEP/
step_initial, TYPE, INITIAL
step_initial, CONSTRAINT, consgroup_1, YES

step_static, TYPE, STATIC
step_static, TIME, 1e-4, 3
step_static, DAMPING, ON, 0.5, 0
step_static, OUTPUT, 20, 1, 10000
step_static, CONSTRAINT, consgroup_2, YES
step_static, LOAD, loadgroup_1, YES
step_static, CONTACT, contact1
step_static, INHERIT, YES
##
```

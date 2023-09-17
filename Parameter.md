# 用户参数  `/PARAMETER/`
> /PARAMETER/<br>
> SET, param_name, value<br>
> SET, param_name, expression<br>
> \#\#<br>

**参数说明**

1. param_name 为用户自定义的变量名<br>
2. 两种输入变量值的方式:<br>
   (1) 直接输入[value](整数或浮点数)<br>
   (2) 输入数学表达式, 支持加减乘除等常见运算, 其中表达式中可包含已赋值的变量<br>
3. 只存储各变量的名称和值, 不存储表达式!<br>
4. 在后续语句中使用这些parameter时, 只能直接使用, 不能再包含表达式!<br>

## 示例

```c
// Import: (从.fpmt文件导入模型)
/PARAMETER/
// Geometry
SET, radius, 300
SET, length, 600    // 总长度, 计算时只取了一半!
SET, thickness, radius/100

// Mesh
SET, nR, 4
SET, nY, 4

// Constraint
SET, tol, 1e-2

SET, x_min, radius-tol
SET, x_max, radius+tol
SET, z_min, radius-tol
SET, z_max, radius+tol

SET, y_min_1, -tol
SET, y_max_1, tol

SET, y_min_2, length/2-tol
SET, y_max_2, length/2+tol

// Load
SET, tipNode, (nR+1)*(nY+1)
##

// Export: (导出模型到.fpmt文件中)
// 直接用"%g"输出的, 有效位数可能不够
/PARAMETER/
SET, length, 600
SET, nr, 4
SET, ny, 4
SET, radius, 300
SET, thickness, 3
SET, tipnode, 25
SET, tol, 0.01
SET, x_max, 300.01
SET, x_min, 299.99
SET, y_max_1, 0.01
SET, y_max_2, 300.01
SET, y_min_1, -0.01
SET, y_min_2, 299.99
SET, z_max, 300.01
SET, z_min, 299.99
##
```
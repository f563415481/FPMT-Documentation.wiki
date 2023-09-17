# 输出设置  `/OUTPUT_CONTENT/`
> /OUTPUT_CONTENT/<br>
> Content name, ON/OFF<br>
> \#\#<br>

**参数说明**

1. Content name: 输出表的名称

**表 14.1 输出表类别及参数**

| Conent name               | Description                 |
| ------------------------- | --------------------------- |
| NODAL_DOF                 | 质点位移`默认打开`          |
| NODAL_FORCE               | 质点力                      |
| ELEM_FORCE_LOCAL          | 单元内力@单元局部坐标系     |
| ELEM_FORCE_GLOBAL         | 单元内力@整体坐标系         |
| ELEM_FORCE_DAMPING_LOCAL  | 单元阻尼力@单元局部坐标系   |
| ELEM_FORCE_DAMPING_GLOBAL | 单元阻尼力@整体坐标系       |
| ELEM_STRESS               | 单元应力                    |
| ELEM_STRAIN               | 单元应变                    |
| ELEM_STRAIN_P             | 单元塑性应变                |
| ELEM_STRESS_NDAVG         | 单元应力/连续化处理         |
| ELEM_STRAIN_NDAVG         | 单元应变/连续化处理         |
| ELEM_STRAIN_P_NDAVG       | 单元塑性应变/连续化处理     |
| CONS_LOCAL                | 约束反力@质点局部坐标系     |
| CONS_GLOBAL               | 约束反力@全局坐标系         |
| CONS_DAMPING_LOCAL        | 约束阻尼反力@质点局部坐标系 |
| CONS_DAMPING_GLOBAL       | 约束阻尼反力@全局坐标系     |
| CONTACT                   | 接触对&接触力               |

## 示例

```c
/OUTPUT_CONTENT/
ELEM_STRESS_NDAVG, ON
ELEM_STRAIN_NDAVG, ON
ELEM_STRAIN_P_NDAVG, ON
    
CONTACT, ON
    
ENERGY, ON
##
```

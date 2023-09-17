# 质点集  `/NODE_SET/`

> /NODE_SET/<br>
> nsetName, `ENUMERATE`, nd1, nd2, nd3, ...  <br>
> nsetName, `GENERATE`, nd1, nd2, inc <br>
> nsetName, `LOC`, comp, vmin, vmax<br>
> nsetName, `DIST`, x_min, x_max, y_min, y_max, z_min, z_max<br>
> nsetName, `SUB_LOC`, nsetName0, comp, vmin, vmax<br>
> ##<br>

**参数说明**

1. 五种定义质点集的方式: <br/>
   (1)直接列出所有质点序号: nd1, nd2, nd3, ... (这种方式对同一质点集, 可以分多行列出) <br/>
   (2)根据初始质点( nd1), 终止质点( nd2), 增量( inc), 生成质点集<br>
   (3)根据坐标范围选择质点 (类似ANSYS), comp 可取: `X`,`Y`,`Z`; 当只给定了vmin时, 即认为 vmax= vmin<br>
   (4)根据三个坐标范围选择质点<br>
   (5)在质点集nsetName0中根据坐标范围选择质点<br>
2.  nsetName : 质点集名称, 不可重名
3. 通过`GENERATE`生成质点集时, 要求nd2> nd1, 且(nd2-nd1)能被inc整除

**前置条件**

- /NODE/已定义

## 示例

```c
/NODE_SET/
nset1, ENUMERATE, 1, 3, 5, 8, 9, 10
nset1, ENUMERATE, 11, 12, 14
nset2, GENERATE, 1, 9, 2
    
nset3, LOC, X, -1, 1
nset3, LOC, X, x_min, x_max
nset3, LOC, X, 1-tol, 1+tol // Support expression !!!
nset4, LOC, Y, 0

nset_slaveNds, DIST, 0, 0, sphere_center_z, sphere_radius - tol, sphere_radius + tol

// -----------------------------------------
nset_tube_all, generate, 1, 13608, 1 // super set
nset_tube_XOY, SUB_LOC, nset_tube_all, Z, -tol, tol // sub set
nset_tube_XOZ, SUB_LOC, nset_tube_all, Y, -tol, tol // sub set
nset_tube_YOZ, SUB_LOC, nset_tube_all, X, -tol, tol // sub set

// -----------------------------------------
nset_tube_XOY, LOC, Z, -tol, tol // nodes: z = 0
nset_tube_Y0_Z0, SUB_LOC, nset_tube_XOY, Y, -tol, tol // nodes: y=0, z=0
nset_tube_X0_Y0_Z0, SUB_LOC, nset_tube_Y0_Z0, X, -tol, tol // nodes: x=0, y=0, z=0
##
```
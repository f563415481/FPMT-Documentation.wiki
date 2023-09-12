# 对象集

可以通过 `/NODE_SET/` 或 `/ELEMENT_SET/` 区块创建质点集或单元集，例如：

```c
/PARTICLE_SET/
set_name, KEYWORD, ...
##

/ELEMENT_SET/
set_name, KEYWORD, ...
##
```

参数 | 说明
-- | --
set_name		| 对象集名称, 自定义, 不能重名     
`KEYWORD`	| 对象集的定义方式，可选枚举方式 [`ENUMERATE`](#枚举方式-enumerate)、生成方式 [`GENERATE`](#生成方式-generate)、坐标范围 `LOC`(#坐标范围方法-loc)、<br/>[三坐标范围 `DIST`](#三坐标范围-dist)、[节点集范围 `SUB_LOC`](#节点集范围-sub_loc)

## 对象集定义

对象集中的对象可通过枚举方式 `ENUMERATE` 、生成方式 `GENERATE` 、坐标范围 `LOC`、三坐标范围 `DIST`或节点集范围 `GENERATE`来定义。
枚举方式 `ENUMERATE` 和生成方式 `GENERATE` 以定义集合内对象的 id 为主，因此对于质点集 `/NODE_SET/` 的定义，需要先完成质点  `/NODE/` 区块的定义；对于单元集 `/ELEMENT_SET/` 的定义，需要先完成单元  `/ELEMENT/` 区块的定义。

### 枚举方式 `ENUMERATE`

枚举方式通过 `ENUMERATE` 关键词，依次列出对象集中的对象 id。当集内对象较多时,可以分为多行列出。

```c
set_name, ENUMERATE, [object_id]
```

参数 | 说明
-- | --
object_id	| 加入集合中的对象 id，对于质点集则为 node_id，对于单元集则为 element_id

```c
// ENUMERATE 方式定义由 id 为 1, 2, 3, 4, 5 组成的集合
node_set_1, ENUMERATE, 1, 3, 5
node_set_1, ENUMERATE, 2, 4
```

### 生成方式 `GENERATE`

当需要加入集合的对象 id 组成等差数列时，可以通过 `GENERATE` 关键词快速生成集合。

```c
set_name, GENERATE, [object_id_start], [object_id_end], [object_id_increment]
```

参数 | 说明
-- | --
object_id_start         | 起始对象 id
object_id_end           | 终止对象 id，object_id_end > object_id_start
object_id_increment | 对象 id 增量

```c
// GENERATE 方式定义由 id 为 1, 2, 3, 4, 5 组成的集合
particle_set_1, GENERATE, 1, 5, 1
```

### 坐标范围方式 `LOC`

坐标范围方式仅对质点集 `/node_SET/` 有效。通过 `LOC` 关键词可以将模型内坐标在一定范围内的质点选入组内。

```c
set_name, LOC, COMP, [value_min], [value_max]
```

参数 | 说明
-- | --
`COMP`         | 应用坐标范围的方向标识，可选 `X`、 `Y` 或 `Z`
value_min   | `COMP` 方向的坐标最小值
value_max   | `COMP` 方向的坐标最大值，value_max >= value_min；若不设置则认为 value_max = value_min

```c
// LOC 方式选取所有 X 坐标满足 [-1.0, 1.0] 的质点
node_set_1, LOC, X, -1.0, 1.0
```

### 三坐标范围 `DIST`
根据三个坐标范围选择节点
```c
set_name, DIST, [x_min], [x_max], [y_min], [y_max], [z_min], [z_max]
```

```c
nset_slaveNds, DIST, 0, 0, sphere_center_z, sphere_radius - tol, sphere_radius + tol
```

### 节点集范围 `SUB_LOC`
根据三个坐标范围选择节点
```c
set_name, SUB_LOC, nsetName0, comp, vmin, vmax
```

```c
nset_tube_XOY, SUB_LOC, nset_tube_all, Z, -tol, tol // sub set
nset_tube_XOZ, SUB_LOC, nset_tube_all, Y, -tol, tol // sub set
nset_tube_YOZ, SUB_LOC, nset_tube_all, X, -tol, tol // sub set
```

### 集合中对象的叠加

同一对象集中的不同对象可以由不同的定义方式叠加生成。例如，需要将 id 为 1, 2, ...20 的质点以及质点 25, 30 放置于同一集合中，可分别使用 `GENERATE` 和 `ENUMERATE` 选取部分质点，例如：

```c
// GENERATE 方式选取 1, 2, ...20 号质点
mixted_set_1, GENERATE, 1, 20, 1
// ENUMERATE 方式选取 25 和 30 号质点
mixted_set_1, ENUMERATE, 25, 30
```

## 示例

```c
/PARTICLE/
1, 0.0, 0.0, -2.0
2, 0.0, 0.0, -1.0
3, 0.0, 0.0, 0.0
4, 0.0, 0.0, 1.0
5, 0.0, 0.0, 2.0
##

/PARTICLE_SET/
// set 1, 2, 3, 4, 5
pset1, ENUMERATE, 1, 3, 5
pset1, ENUMERATE, 2, 4
// set 1, 3, 5
pset2, GENERATE, 1, 5, 2
// set 2, 3, 4
pset3, LOC, Z, -1.0, 1.0
##

/ELEMENT/
1, ...
2, ...
3, ...
4, ...
##

/ELEMENT_SET/
// set 2, 4
eset1, ENUMERATE, 2, 4
// set, 1, 2, 3, 4
eset2, GENERATE, 1, 4, 1
##
```
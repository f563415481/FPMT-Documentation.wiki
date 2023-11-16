##  求解步定义

>  /SPHPARAMETER/<br />
> sphNo,sph_name, TYPE, SPHTEST
> sphNo,sph_name, h, 0.14 						        //h-光滑核函数<br />
> sphNo,sph_name, k, 0.5							//k-压力常数<br />
> sphNo,sph_name, p0, 1.4 						//p0-参考压力<br />
> sphNo,sph_name, e, 0.05							//e-粘性常数<br />
> sphNo,sph_name, s, 0.1							//s-表面张力常数<br />
> sphNo,sph_name, mass, 0.0007		//mass-粒子质量；计划之后为改mass=p0*V/movable_particle_num <br />
> sphNo,sph_name, g, -9.81							//g-重力常数，计划修改与固体同步<br />
> sphNo,sph_name, boundary_damping, 0.3	//boundary_damping-边界阻尼<br />
> sphNo,sph_name, wall_density, 2.9				//wall_density-边界粒子的密度<br />
> sphNo,sph_name,min_box, -1.4, -0.1, -1.5		//min_box-模拟域的第一个角（框位置）(x,y,z)<br />
> sphNo,sph_name, max_box, 5.6, 2.9, 1.5			//max_box-模拟域的第二个角（框位置）(x,y,z)<br />
> sphNo,sph_name, threads_per_group, 128		//之后和固体统一<br />
> sphNo,sph_name, spawn_dist, 0.07						//spawn_dist-模拟粒子之间的初始距离<br />
> sphNo,sph_name, boundary_spawn_dist, 0.03		//boundary_spawn_dist-边界粒子之间的初始距离<br />
> sphNo,sph_name, spawn_off, 0.1, 1.4, -0.07		//spawn_off-模拟粒子的初始生成位置(x,y,z)<br />
> sphNo,sph_name, particle_radius, 0.02				//particle_radius-渲染粒子大小。之后取消。<br />
> sphNo,sph_name, timestep, 0.005						//timestep-时间步。之后统一。<br />
> sphNo,sph_name, integrator, euler						//integrator-积分方式。<br />
> sphNo,sph_name, movable_particle_num, 50545		//movable_particle_num-模拟可移动粒子的数量。之后根据模型自动填充生成。<br />
> ##



**示例**

```
/SPHPARAMETER/
1, sph_1, TYPE, SPHTEST
1, sph_1, MOVABLE_PARTICLE_NUM, 50544
1, sph_1, TIMESTEP, 0.005
1, sph_1, INTEGRATOR, euler
1, sph_1, H, 0.14
1, sph_1, K, 0.5
1, sph_1, P0, 1.4
1, sph_1, E, 0.05
1, sph_1, S, 0.1
1, sph_1, MASS, 0.0007
1, sph_1, G, -9.81
1, sph_1, BOUNDARY_DAMPING, 0.3
1, sph_1, WALL_DENSITY, 2.9
1, sph_1, MIN_BOX, -1.4, -0.1, -1.5
1, sph_1, MAX_BOX, 5.6, 2.9, 1.5
1, sph_1, THREADS_PER_GROUP, 128
1, sph_1, SPAWN_DIST, 0.07
1, sph_1, BOUNDARY_SPAWN_DIST, 0.03
1, sph_1, SPAWN_OFF, 0.1, 1.4, -0.07
1, sph_1, PARTICLE_RADIUS, 0.02
##
```
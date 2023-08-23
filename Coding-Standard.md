# 编写规范与建议

## 字符编码

* 字符编码统一使用 `UTF-8`。

## 注释

注释以 `//` 字符开头，例如：
```c
// this is a comment line
```
**除注释外，不支持中文字符**。为了减少由于编码设置问题所产生的乱码，请尽可能在文档中不要使用中文书写注释；如果使用了中文，请确保文件以 `UTF-8`格式进行存储。

## 对象命名规范

材料名称、截面名称、质点组名称等对象的用户自定义名称，可以使用字母、数字、下划线的组合，且必须以字母开头，例如：
```c
/MATERIAL/
1, material01, TYPE, LE     // 'material01' - acceptable for material name
2, material_1, TYPE, LE     // 'material_1' - acceptable for material name
3, 1_material, TYPE, LE     // '1_material' - unacceptable for material name
4, material*1, TYPE, LE     // 'material*1' - unacceptable for material name
##
```
所有英文字符均不区分大小写。**建议对象类型的关键字使用全大写字母，用户自定义名称使用小写字母**。例如：
```c
/MATERIAL/
1, material01, TYPE, LE     // 'material01' - material name (lower case)
1, material01, DENS, 7850   // 'DENS' 'TYPE' 'LE' - keywords (upper case)
##
```

## 量纲

所有数值均采用无量纲制，用户需自行统一量纲。**建议统一采用国际单位制**。
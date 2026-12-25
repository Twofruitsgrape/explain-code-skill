# MATLAB 示例

## 示例 A：函数体（`mrv_model.m` 第 46-49 行）

输入：

```matlab
function v = getfield_def(s, f, d)
%GETFIELD_DEF  Safe struct field access with a default value.
if isfield(s, f) && ~isempty(s.(f)), v = s.(f); else, v = d; end
end
```

输出：

**直译：**
1. 定义函数 `getfield_def(s, f, d)`：输入参数为 `s`（结构体 struct，以“字段名→值”的形式存放数据）、`f`（字符串 char，要查找的字段名）、`d`（任意类型，找不到字段时使用的默认值）；输出变量为 `v`（类型与 `d` 相同）。
2. 若结构体 `s` 存在字段 `f` 且该字段值非空，则将 `s.(f)` 的值赋给 `v`。
3. 否则将默认值 `d` 赋给 `v`。
4. 返回 `v`。

**小注：**
- `function`：关键字，函数定义关键字
- `v`：输出变量，返回值变量，类型与 `d` 相同
- `getfield_def`：函数名，取自 get field default
- `(s, f, d)`：标点，输入形参列表——`s` 为结构体（struct），`f` 为字段名字符串（char），`d` 为默认值（类型不限）
- `=`：运算符，赋值运算符
- `%`：注释符，本行为帮助文档注释（H1 line）
- `if ... else ... end`：关键字，条件分支语句
- `isfield(s, f)`：内建函数，判定字段 `f` 是否存在于 `s` 中，返回逻辑值（true/false）
- `&&`：运算符，短路逻辑与，两侧均为真才为真
- `~`：运算符，逻辑非
- `isempty(...)`：内建函数，判定输入是否为空数组
- `s.(f)`：运算符，动态字段索引，以 `f` 的字符串值为字段名访问 `s`
- `,`：标点，同行语句分隔符
- `;`：标点，语句终止符（抑制输出）
- `v = s.(f)`：赋值语句，将字段值赋给输出变量 `v`
- `v = d`：赋值语句，将默认值赋给输出变量 `v`
- `end`：关键字，终止 `if` 块或函数体

## 示例 B：函数声明行（`mrv_model.m` 第 1 行）

输入：

```matlab
function varargout = mrv_model(cmd, varargin)
```

输出：

**直译：**
1. 定义函数 `mrv_model(cmd, varargin)`：输入参数为 `cmd`（字符串 char，命令名，由调用处传入，如 `'pack_dyn'`）、`varargin`（cell 数组，可变数量输入参数，接收 `cmd` 之后的所有附加参数）；输出变量为 `varargout`（cell 数组，可变数量返回值）。
2. 本行只声明函数入口，不含执行逻辑。

**小注：**
- `function`：关键字，声明一个函数
- `varargout`：输出变量，cell 数组（元胞数组），用于返回可变数量的结果
- `=`：运算符，在函数声明中连接输出变量与函数名及输入参数（不是赋值）
- `mrv_model`：函数名，与文件名 mrv_model.m 一致
- `(` `)`：标点，圆括号，包裹输入参数列表
- `cmd`：输入变量，char 字符串，命令名
- `,`：标点，逗号，分隔多个输入参数
- `varargin`：输入变量，cell 数组（元胞数组），可变数量输入参数，收集 `cmd` 之后传入的所有实参

## 示例 C：函数调用语句（`mrv_model.m` 第 41 行）

输入：

```matlab
error('mrv_model:cmd', 'Unknown command "%s".', cmd);
```

输出：

**直译：**
1. 调用内建函数 `error`，传入三个参数：`'mrv_model:cmd'`（char 字符串，错误标识符）、`'Unknown command "%s".'`（char 字符串，错误消息模板，`%s` 为占位符）、`cmd`（char 字符串，将替换 `%s` 的命令名）。
2. `error` 抛出错误并终止当前函数，不返回。

**小注：**
- `error(...)`：内建函数，抛出错误并终止当前函数
- `(` `)`：标点，圆括号，包裹函数实参
- `'mrv_model:cmd'`：字符串字面量，char 字符串，错误标识符
- `:`：标点，错误标识符中分隔组件名与错误名的冒号
- `,`：标点，逗号，分隔函数实参
- `'Unknown command "%s".'`：字符串字面量，char 字符串，错误消息模板
- `"`：标点，模板中的双引号，会原样显示在错误消息里
- `%s`：格式占位符，运行时被后面的 `cmd` 替换
- `.`：标点，模板末尾的句点
- `cmd`：输入变量，char 字符串，命令名
- `;`：标点，语句终止符，抑制输出

## 示例 D：一段完整函数（`mrv_model.m` 第 52-63 行）

输入：

```matlab
function sc = local_scenarios(T_re, dyn, re_ratio)
%LOCAL_SCENARIOS  Canonical construction of the two 24 h renewable profiles.
sc(1).name     = 'Fluctuating Wind Day';
sc(1).short    = 'Wind';
sc(1).P_re_raw = T_re.Wind_Fluct_pu * (re_ratio * dyn.W_comp0);
sc(2).name     = 'Cloudy PV-Wind Hybrid Day';
sc(2).short    = 'Hybrid';
sc(2).P_re_raw = T_re.Hybrid_PV_Wind_pu * (re_ratio * dyn.W_comp0);
end
```

输出：

**直译：**
1. 定义函数 `local_scenarios(T_re, dyn, re_ratio)`：输入参数为 `T_re`（结构体，含字段 `Wind_Fluct_pu` 与 `Hybrid_PV_Wind_pu`）、`dyn`（结构体，含字段 `W_comp0`）、`re_ratio`（数值，缩放系数）；输出变量为 `sc`（结构体数组，1×2，字段为 `name`、`short`、`P_re_raw`）。
2. 将 `sc(1).name`、`sc(1).short` 分别赋值为字符串 `'Fluctuating Wind Day'`、`'Wind'`；将 `T_re.Wind_Fluct_pu * (re_ratio * dyn.W_comp0)` 赋给 `sc(1).P_re_raw`。
3. 将 `sc(2).name`、`sc(2).short` 分别赋值为字符串 `'Cloudy PV-Wind Hybrid Day'`、`'Hybrid'`；将 `T_re.Hybrid_PV_Wind_pu * (re_ratio * dyn.W_comp0)` 赋给 `sc(2).P_re_raw`。
4. 返回 `sc`。

**小注：**
- `function`：关键字，定义函数
- `sc`：输出变量，结构体数组，返回给调用方
- `local_scenarios`：函数名，局部函数（定义在 mrv_model.m 文件内）
- `(T_re, dyn, re_ratio)`：标点，输入形参列表——`T_re` 为时间序列数据表（table/struct），`dyn` 为模型动态参数结构体（struct），`re_ratio` 为数值型缩放系数
- `=`：运算符，赋值运算符
- `%`：注释符，本段为帮助文档注释
- `sc(1).name`：运算符，结构体数组第 1 个元素的 `name` 字段，句点 `.` 为字段访问运算符
- `'Fluctuating Wind Day'`、`'Cloudy PV-Wind Hybrid Day'`：字符串字面量，char 字符串（单引号包裹）
- `sc(1).short`、`sc(2).short`：结构体数组元素的 `short` 字段，存放短名字符串
- `sc(1).P_re_raw`、`sc(2).P_re_raw`：结构体数组元素的 `P_re_raw` 字段，存放原始功率时间序列
- `T_re.Wind_Fluct_pu`、`T_re.Hybrid_PV_Wind_pu`：输入结构体 `T_re` 的两个字段，表名分别为波动风电与 PV-风混合的标幺值序列
- `dyn.W_comp0`：输入结构体 `dyn` 的字段，基准功率值
- `*`：运算符，乘法运算符（逐元素相乘）
- `(re_ratio * dyn.W_comp0)`：标点，圆括号，控制运算顺序，先算缩放系数与基准功率的乘积
- `;`：标点，语句终止符（抑制输出）
- `end`：关键字，终止函数体

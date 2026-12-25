# Python 示例

## 示例：函数定义与循环

输入：

```python
def greet(name, times=1):
    msg = "Hello, " + name
    for _ in range(times):
        print(msg)
    return msg
```

输出：

**直译：**
1. 定义函数 `greet(name, times=1)`：输入参数为 `name`（字符串 str，要问候的名字）、`times`（整数 int，默认值 1，打印次数）；输出变量为 `msg`（字符串 str，问候语）。
2. 将 `"Hello, " + name` 拼接后的字符串赋给局部变量 `msg`。
3. 循环 `times` 次：每次调用 `print` 打印 `msg`。
4. 返回 `msg`。

**小注：**
- `def`：关键字，定义函数
- `greet`：函数名
- `(name, times=1)`：标点，圆括号包裹形参列表，`=` 表示默认参数
- `name`：输入变量，字符串 str
- `times`：输入变量，整数 int，默认值为 1
- `:`：标点，冒号，函数头结束、代码块开始
- 缩进：语法，Python 用缩进表示代码块
- `msg`：局部变量，字符串 str
- `=`：运算符，赋值
- `"Hello, "`：字符串字面量，str，双引号包裹
- `+`：运算符，字符串拼接
- `for ... in ...:`：关键字，循环语句
- `_`：局部变量，循环计数变量（约定俗成表示“用不到的变量”）
- `range(times)`：内建函数，生成 `0` 到 `times-1` 的整数序列
- `print(msg)`：内建函数，把 `msg` 输出到屏幕
- `return`：关键字，返回结果并结束函数
- `msg`（第 5 行）：返回的变量，即局部变量 `msg`

## 示例：带条件判断的函数

输入：

```python
def safe_div(a, b, default=0.0):
    if b == 0:
        return default
    return a / b
```

输出：

**直译：**
1. 定义函数 `safe_div(a, b, default=0.0)`：输入参数为 `a`（数值 float，被除数）、`b`（数值 float，除数）、`default`（数值 float，默认值 0.0，除数为 0 时的返回值）；输出变量为函数返回值（数值 float）。
2. 若 `b == 0` 成立，返回 `default`。
3. 否则返回 `a / b`。

**小注：**
- `def`：关键字，定义函数
- `safe_div`：函数名
- `(a, b, default=0.0)`：标点，圆括号包裹形参列表，`=` 表示默认参数
- `a`：输入变量，数值 float，被除数
- `b`：输入变量，数值 float，除数
- `default`：输入变量，数值 float，默认值 0.0
- `:`：标点，冒号，代码块开始
- 缩进：语法，Python 用缩进表示代码块
- `if`：关键字，条件判断
- `==`：运算符，相等比较
- `0`：整数字面量，int
- `return`：关键字，返回结果并结束函数
- `default`（第 3 行）：返回的变量，即形参 `default`
- `/`：运算符，除法
- `a`、`b`（第 4 行）：返回表达式中的被除数与除数

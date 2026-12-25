# explain-code — 让 AI 用“直译 + 小注”讲懂任意代码

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

一个**跨 agent、跨模型、跨语言**的 Agent Skill（`SKILL.md`）：当你选中一段代码说“解释这段”时，AI 会固定输出两部分：

- **直译**：分块编号，一句块一句，把代码的字面意思翻成中文；第 1 块先交代函数名、每个输入参数的名称 / 类型 / 角色、输出变量的名称 / 类型
- **小注**：按代码出现顺序，把里面每一个函数、变量、关键字、运算符、标点、引号、占位符都逐个解释，带类别标签，面向零基础

适合：编程小白、初学者快速入门、跨语言读代码、上手陌生项目。
不挑语言（MATLAB / Python / C / C++ / JavaScript …），不挑 agent（Claude Code、Codex、Gemini CLI、Qwen Code、OpenCode、pi 等），不挑模型。

---

## 效果示例

### 示例 1：MATLAB 函数

**输入**（选中代码，说“解释这段”）：

```matlab
function v = getfield_def(s, f, d)
%GETFIELD_DEF  Safe struct field access with a default value.
if isfield(s, f) && ~isempty(s.(f)), v = s.(f); else, v = d; end
end
```

**输出**：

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

### 示例 2：Python 函数（证明语言无关）

**输入**：

```python
def greet(name, times=1):
    msg = "Hello, " + name
    for _ in range(times):
        print(msg)
    return msg
```

**输出**：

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

更多示例见 [examples/](examples/)。

---

## 安装

把仓库 clone 到对应 agent 的 skills 目录，**目录名用 `explain-code`**：

```bash
# Claude Code
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.claude/skills/explain-code

# Codex
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.codex/skills/explain-code

# Qwen Code
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.qwen/skills/explain-code

# OpenCode
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.config/opencode/skills/explain-code

# pi
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.pi/agent/skills/explain-code

# 通用共享目录（部分 agent 会读取）
git clone https://github.com/Twofruitsgrape/explain-code-skill.git ~/.agents/skills/explain-code
```

Windows 下路径对应 `%USERPROFILE%\.claude\skills\explain-code`、`%USERPROFILE%\.codex\skills\explain-code` 等，在 PowerShell / Git Bash 里把 `~` 换成 `$HOME` 即可。

**不想用 git？** 只复制 `SKILL.md` 到 `<skills 目录>/explain-code/SKILL.md` 也能用。

**不支持 skill 的 agent / 纯聊天窗口**：把 `SKILL.md` 正文（从“## 何时使用”到“## 自检”）整段粘贴到系统提示词或自定义指令里，同样有效。

---

## 使用

1. 在编辑器里**选中**要解释的代码（或引用文件行号）
2. 对 AI 说：**“解释这段”** / “解释这个函数” / “解释这一行” / `explain this`
3. 想要更通俗：说 **“口语版”** / “通俗点”
4. 想要更多背景：说 **“展开”** / “详细讲” / “为什么这样写”

Claude Code 小技巧：选中代码后按 `Alt+Y`（Windows）跳到 Claude 输入框，直接打“解释这段”回车即可。

---

## 它会遵守的规则

1. **先读代码再解释**，不猜、不改代码
2. 输出只有两节：`**直译：**` 和 `**小注：**`
3. 直译**分块编号**：第 1 块交代函数签名、每个输入参数的名称/类型/角色、输出变量的名称/类型；之后每块一个逻辑步骤
4. 小注**逐个覆盖**片段中所有函数、变量、关键字、运算符、标点、引号、占位符，每条带类别标签
5. 禁止上下文推测和设计目的解释（如“负责处理……情况”“位于……分支”“用来提示……”）
6. 术语按代码实际语言使用（Python / C / JS 不套用 MATLAB 术语）
7. 默认学术化版；要求时才切口语版
8. 超过约 15 行按逻辑块分段，每段各自“直译 + 小注”
9. 输出语言跟随提问语言

---

## 仓库结构

```
explain-code-skill/
├── SKILL.md        # skill 本体（Agent Skills 格式，带 YAML frontmatter）
├── README.md
├── LICENSE
└── examples/
    ├── matlab.md   # MATLAB 示例（函数体 / 声明行 / 调用语句）
    └── python.md   # Python 示例
```

---

## English

`explain-code` is a portable Agent Skill that makes any coding agent explain a code snippet in a fixed, beginner-friendly format: a **block-numbered literal translation** (stating every input parameter's name, type and role, plus the output variable and type) followed by a **symbol-by-symbol glossary** covering every function, variable, keyword, operator, punctuation mark and placeholder in the snippet. It works across languages, agents and models, refuses to guess or modify code, and never pads the explanation with context speculation. Install by cloning this repo into your agent's skills directory as `explain-code`.

## License

[MIT](LICENSE)

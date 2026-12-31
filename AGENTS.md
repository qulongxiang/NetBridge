# AGENTS.md —— 本项目默认写法

> 给 AI / 新加入的人：**照这 5 条写**。`src/main.leno` 里有可直接运行的样例。

| 场景 | 用这个 | 不要 |
|---|---|---|
| 数据 | `struct` + `Array[struct]` | `Array[Array[string]]`、下标当字段名 |
| 状态 | `enum { todo = 0 ... }` | 魔法整数、`"0".."5"` 字符串码 |
| 分支 | >=3 个同值比较用 `switch` | 长 `if - else if` 链 |
| 集合变换 | `.map` / `.filter` / `.reduce` | `Array[x] out = []` + `for` + `add` |
| 错误 | 项目内 `Result` struct（`ok` + `error`） | 到处 `throw` 字符串、裸用 `_int` |

已经存在、不要手写的（标准库）：

```leno
strings.pad_start(_str(v), 2, "0")   // 补零（= 以前各项目手写的 pad2）
strings.split(s, ",")                // 切分
strings.lines(s)                     // 按行切（认 \r\n）
strings.fmt_size(1536)               // "1 KB"
arr.sort(func(int a, int b) { return b - a })   // 自定义比较器（稳定）
maths.pow_mod(base, exp, m)          // 模幂
```

自检：`leno run` · `leno run test/smoke.leno`

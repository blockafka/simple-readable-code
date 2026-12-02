# Simple Readable Code

这个 Skill 指导 AI 在**开始编写代码之前**就按简洁、易检查的原则确定实现范围，并在实现过程中保持代码直接清楚。

## 使用方式

安装到 Codex 的 Skills 目录后，可以显式调用：

```text
$simple-readable-code 请帮我实现……
```

也可以在编写代码的请求中说“请遵循简洁代码原则”。Codex 会根据 Skill 的 `description` 判断是否自动加载；需要确定启用时，使用 `$simple-readable-code`。

## 安装

把本仓库作为一个 Skill 安装到：

```text
$CODEX_HOME/skills/simple-readable-code/SKILL.md
```

如果没有设置 `CODEX_HOME`，默认位置是：

```text
~/.codex/skills/simple-readable-code/SKILL.md
```

仅把文件保存在 GitHub 或 Markdown 仓库中不会自动启用它；需要先安装到 Codex 的 Skills 目录。

## 核心原则

- 只实现当前明确需要的功能，不为假设中的未来需求预先扩展。
- 让主流程可以从上到下读懂；简洁不等于压缩行数。关键步骤、数据流和中间结果应容易检查和调试。
- 使用能说明含义的名称和显式控制流；难以阅读或下断点的嵌套表达式应拆开，避免隐藏的状态修改。
- 先选合适的常见格式跑通，再按明确需求增加兼容性。
- 保留必要的校验、错误信息和安全处理。

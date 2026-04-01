# PLAN.md — agent-creator

## 这是什么

一个 skill。不是 agent，不是系统，不是工具集。

和 `skill-creator` 一样——纯提示词。SKILL.md 里写的是方法论，告诉 AI 怎么设计 agent 的系统提示词。

## 核心视角

**提示词工程 = 预测 AI 的失败模式，然后提前约束。**

不是教"什么是好的提示词"，而是堵漏洞。就像 frontend-design skill 那样——它不说"做好设计"，它说"NEVER use Inter, Roboto, Arial"，因为它知道 AI 一定会选这些平庸选项。

## 四个模块

### 1. 什么是好的 agent 提示词（质量标准）

- 单一职责：一个 prompt 模块只管一个行为边界
- 双向约束：纠正行为时约束两端（"不要太 X 也不要太 Y"）
- 可验证：好的提示词应该能判断自己有没有生效
- 最小化干预：只在需要时注入，不是常驻

### 2. 怎么编排提示词（结构设计）

分层架构：
- **身份层**：agent 是谁、核心原则
- **工具层**：工具描述，按可用工具动态组装
- **行为层**：风格约束、行为纠正，按条件注入
- **上下文层**：当前任务相关的临时指令

上层覆盖下层，但不引用下层。类似 CSS 层叠。

### 3. 怎么注入（工程实现）

注入点、条件判断、生命周期管理。
重点不是工具调用，而是**怎么约束 AI 输出的风格**。
注入位置区分"用户可见层"和"模型可见层"。

### 4. 迭代指引（循环优化）

不提供自动化测试工具。
指引：搭建完成 agent 系统后，需要实际调用去观察输出，优化 agent 提示词。

## 目录结构（暂定）

```
agent-creator/
├── SKILL.md              # 主入口，方法论
├── PLAN.md               # 本文件
└── references/
    ├── principles.md     # 好提示词的标准 + 反模式
    ├── architecture.md   # 分层编排详解
    ├── injection.md      # 注入策略详解
    └── iteration.md      # 迭代优化指引
```

## 灵感来源

- Claude Code 泄露源码（2026-03-31）：counterweight 模式、条件注入、双向约束
- frontend-design skill：预测 AI 失败模式然后堵住的设计哲学
- skill-creator：纯提示词 skill 的形态参考

## 待讨论

- [ ] reference 文件的粒度——四块都拆还是合并？
- [ ] 是否需要 real-world examples（Claude Code 的实际 prompt 片段作为案例）
- [ ] SKILL.md 正文的长度控制

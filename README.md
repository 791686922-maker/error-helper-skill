# Error Helper — 错误诊断助手

> 截图报错 → AI 诊断 → 给出修复代码。让 Bug 活不过 5 分钟。

## 这是什么

一个 Claude Code Agent Skill，能分析错误截图、日志、堆栈信息，自动诊断根因并给出可执行的修复方案。

## 使用场景

- 代码报错了，截图错误提示 → 自动分析 + 修复
- 控制台红了，截图日志 → 定位问题代码
- 构建失败，截图 build 输出 → 找到配置问题
- 测试挂了，截图测试报告 → 分析失败原因
- 任何错误信息都可以直接粘贴

## 使用方式

```
截图报错 → 粘贴到 Claude → 说"帮我看看这个错误" → 自动诊断+修复
```

或者直接贴错误文本：

```
这个报错怎么修：

TypeError: Cannot read properties of undefined (reading 'map')
    at UserList.render (UserList.js:15)
```

## 输出格式

每次分析输出：
1. 错误类型 + 严重程度
2. 根因分析
3. 调用链追溯
4. **具体的修复代码**（修改前 vs 修改后）
5. 验证方法
6. 预防建议

## 安装

```bash
cp -r error-helper/ ~/.claude/skills/error-helper/
```

## 依赖

建议搭配 `read-image` 技能使用以支持错误截图识别。

## 许可

MIT

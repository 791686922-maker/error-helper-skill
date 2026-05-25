---
name: error-helper
description: Analyze error screenshots, logs, or messages and provide diagnosis with fix plans. Use when the user shows an error screenshot, error message, crash log, stack trace, failed build output, or any bug report with visual evidence. Triggers on "报错了", "怎么修复", "这个错误什么意思", "帮我排查", "error", "bug", "crash", "fix this", "debug this".
---

# Error Helper — 错误诊断助手

## Overview

When the user encounters an error, take a screenshot or paste the error message. This skill analyzes the error, finds the root cause, and delivers a step-by-step fix plan with actual code changes.

## Workflow

### Phase 1: Capture & Analyze

1. **Get the error** — From screenshot (use `read-image` skill for vision analysis) or pasted text.
2. **Extract key info**:
   - Error type (syntax, runtime, network, build, logical)
   - Error message and stack trace
   - File path and line number
   - Framework/library involved
   - Environment context (browser, Node.js, Python, etc.)
3. **Classify severity**:
   - 🔴 Critical: App crash, cannot run
   - 🟡 Warning: Runs but wrong behavior
   - 🔵 Info: Deprecation notice, best practice

### Phase 2: Diagnose

4. **Check common causes** — Match against known patterns:
   - Import/require errors → missing package, wrong path
   - Syntax errors → typo, bracket mismatch, wrong syntax
   - Type errors → null/undefined, wrong type passed
   - Network errors → CORS, timeout, wrong URL
   - Build errors → config issue, version mismatch
5. **Check the affected file** — If codebase available, read the file at the error location.
6. **Trace the root cause** — Follow the call chain backward to find origin.

### Phase 3: Fix

7. **Provide fix plan** — Numbered steps, each with:
   - What to change
   - Why (root cause explanation)
   - The exact code change (before → after)
8. **Prevention tips** — How to avoid this error in the future.

## Output Format

```markdown
## 错误分析

**错误类型**: [类型]
**严重程度**: 🔴/🟡/🔵
**根因**: [一句话说明]

## 错误详情
[错误消息原文]

## 调用链分析
[从触发点到根因的调用链]

## 修复方案

### 步骤 1: [标题]
**原因**: [解释]
**修改前**:
```[language]
[原代码]
\```
**修改后**:
```[language]
[新代码]
\```

### 步骤 2: ...

## 验证方法
[如何确认修复成功]

## 预防建议
- [建议 1]
- [建议 2]
```

## Tips

- When the error is from a screenshot, use `read-image` skill to OCR the error message first.
- If the codebase is available, always look at the actual source files — don't guess.
- For build/deploy errors, check config files (package.json, webpack.config, etc.) first.
- For runtime errors, check the browser console or server logs for additional context.
- When the user says "It worked before", check recent git changes with `git diff`.

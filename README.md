# depsnap

> **Install note (2026-12-03):** the unscoped name on the public registry belongs to a different project. This repository is not published there. Source version is 0.1.0. Use the GitHub install command below until the scoped package `@zkzwilliamzhou/depsnap` is released.

**Dependency snapshot tool. Capture, compare, and analyze project dependency state over time.**

## 描述

depsnap 通过快照机制捕获项目依赖状态，支持时序分析和依赖漂移检测。

## 功能特性

- **依赖快照**：一键捕获当前依赖树
- **时序分析**：比较不同时间点的依赖变化
- **漂移检测**：自动识别依赖版本漂移
- **冲突分析**：检测潜在的依赖冲突

## 安装

```bash
npm installNone github:zkzWilliamzhou/depsnap -g
# 或
pip install "git+https://github.com/zkzWilliamzhou/depsnap.git"
```

## 使用

```bash
# 创建快照
depsnap snapshot create "initial"

# 查看快照
depsnap snapshot list

# 比较快照
depsnap compare initial production

# 分析冲突
depsnap analyze --conflict
```

## 许可证

MIT
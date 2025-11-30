# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个学习项目的目录集合, 包含多个独立的 git submodule, 用于学习不同的技术领域.

## 项目结构

```
Learn/
├── C-Thread-Pool/           # C 语言线程池实现 (submodule)
├── ThreadPool/              # C++11 线程池学习 (submodule)
├── claude-code-guide/       # Claude Code 使用指南 (submodule)
└── CSAPP/                   # 深入理解计算机系统学习笔记 (submodule)
```

## 子模块说明

### C-Thread-Pool
C 语言 POSIX 线程池库, 包含完整的测试套件.
```bash
# 编译示例
gcc example.c thpool.c -D THPOOL_DEBUG -pthread -o example
# 运行测试 (需在 tests/ 目录下)
cd C-Thread-Pool/tests && ./threadpool.sh
```

### ThreadPool
C++11 header-only 线程池实现, 使用 std::future 返回结果.
```bash
# 编译示例
g++ -std=c++11 -pthread example.cpp -o example
```

### CSAPP
深入理解计算机系统学习笔记, 包含:
- 编译过程/ - GCC 编译4阶段 (预处理 -> 编译 -> 汇编 -> 链接)
- 系统的硬件组成/ - 计算机硬件架构笔记

## 子模块操作

```bash
# 初始化并更新所有子模块
git submodule update --init --recursive

# 进入子模块工作
cd [子模块名]
git pull origin master

# 更新主项目中的子模块引用
git add [子模块名]
git commit -m "update submodule"
```

## 文件编码规范

写入包含中文的文件时:
- 使用英文标点符号而非中文标点
- 避免 Unicode 特殊字符, 使用 ASCII 替代
- 流程图使用 + - | 而非 Unicode 边框字符
- 所有文件使用 UTF-8 编码, 无 BOM

## Git 提交规范

- 提交信息使用中文
- 遵循常规提交格式: feat/fix/docs/refactor 等前缀

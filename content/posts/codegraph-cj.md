---
title: 用仓颉分析仓颉：调用图、死代码，和一次 stdx.syntax 重构
subtitle: codegraph 0.2.0：解析层从 std.ast 换到 cjc 1.2.1 的新 API，顺带填了三个解析坑
date: 2026-12-17 11:00:00
lastmod: 2026-12-17 11:00:00
slug: codegraph-cj
categories:
- 软件
tags:
- 仓颉
- Cangjie
- codegraph
- 静态分析
- stdx.syntax
---

codegraph 是一个用仓颉写的代码静态分析工具。给它一个项目路径，它扫一遍所有 `.cj` 文件，输出类依赖图、方法调用链图、未使用代码标记和一份统计报告，文本和 Graphviz DOT 两种格式。

`cjpm install codegraph-0.2.0` 就能装。仓库在 [atomgit.com/ystyle/codegraph-cj](https://atomgit.com/ystyle/codegraph-cj)。

## 用法

```bash
codegraph .                # 类依赖+调用链
codegraph --stats .        # 附统计
codegraph -e Result.get .  # 指定入口
codegraph --type call-chain . # 调用链
codegraph --output dot --file d.dot .
```

有 `main` 就从 `main` 开始；库项目没有 `main`，所有 `public` 函数都当入口；也可以用 `-e/--entry` 指定入口方法。

![codegraph 的流程：扫描、解析、建图、标记未使用](/img/codegraph/01-pipeline.png)

## 它输出什么

文本格式的调用链大概是这样：

```text
=== 调用链图 ===

└─→ [MAIN] main
      ├─→ Service.init
      │     └─→ Config.load
      └─→ Service.run
            └─→ [未使用] Cache.get
```

未用到的节点带 `[未使用]` 前缀；换成 `--output dot` 之后，它们在 Graphviz 里是红色虚线框。

`--stats` 加一份统计，拿 cjpm-ws 跑出来的节选：

```text
=== 代码图统计报告 ===
总类数: 4
总函数数: 80
未使用类数: 0
未使用函数数: 3
最大调用深度: 7
平均依赖数: 2.0
```

## 怎么判断「没用到」

图上两类节点：类、函数（`main` 单独一类）。两类边：**类型依赖**（类的字段引用了另一个类）和**调用**。建完图，从入口点做一次 BFS，走到的节点标成已使用，走不到的就是未使用。

调用边靠**方法名匹配**：调用处记下简单名（比如 `scan`），再到函数名索引里找所有同名方法连边。这样跨文件、跨类也能连上，代价是同名方法会一起被连到——两个类都有 `scan` 时，调了其中一个，另一个也会算「已使用」。这类工具宁可漏报也别误杀：标成未使用的代码是要给人删的。

README 里列了它抓不到的三种写法：

- **通过 HashMap 注册的回调**：`AddModifier("keys", modKeys)` 这类按名字引用函数，追踪不到；
- **作为函数参数传递的函数**：例如 `all(s, isWhitespace)`；
- **测试文件**：`*_test.cj` 默认排除。

## 0.2.0：解析层换成 stdx.syntax

0.2.0 在 12 月 16 日发布。改动集中在解析层，图构建、未使用判定和渲染都没动。

动因很直接：`std.ast` 这条路得自己读文件、`cangjieLex` 做词法分析、`parseProgram` 再 `traverse(Visitor)`；`stdx.syntax` 提供 `parseFile(path)` 直接解析文件，`ASTVisitor` 的钩子模型也更适合做代码分析。

老流程是：`Scanner` → 读文件 → `cangjieLex` → `parseProgram` → `traverse(Visitor)`。现在换成：

```text
Scanner → parseFile → SourceFile
        → walk(ASTVisitor)
```

`Scanner` 留着：`stdx.syntax` 的 `parsePackage` 只能解析单个包目录，不能递归子包，还会把同目录的 `*_test.cj` 一起读进来；递归扫描和排除规则还是自己来，然后每个文件调一次 `parseFile`。

两套 API 的写法对照：

| std.ast | stdx.syntax |
| --- | --- |
| `class Collector <: Visitor` | `class Collector <: ASTVisitor` |
| `visit(ClassDecl)` + `breakTraverse()` | `preAction(node)` / `postAction(node)` |
| `obj.traverse(this)` | `walk(root)` 自动深度遍历 |
| `Node` / `Program` / `RefExpr` | `SyntaxTreeNode` / `SourceFile` / `SymbolRef` |

进节点时压栈、出节点时弹栈，维护「当前在哪个类、哪个函数里」。旧 API 遇到调用表达式会截断子树遍历，新写法不再截断，嵌套在参数里的调用也能收进来。

## 三个真踩过的坑

**`b'...'` 字节字面量解析不了。** 拿 gjson-cj 验证时，22 个文件里有 16 个被静默跳过——工具照样输出一张看起来正常的图，只是少了大半内容。`stdx.syntax` 不支持 `b'...'` 字节字面量（语言侧也计划移除这个写法），处理办法是解析前先扫一遍源码，把字节字面量替换成等长的 `0` 占位（行列号不变），再喂给 `parseFile`；同时把解析失败的文件记进 `parseErrors`，在 stderr 打警告，不再静默忽略。

**顶层初始化里的调用丢了。** 像 `let _ = {=> addModifier(...)}()` 这种文件顶层的初始化表达式，不在任何函数里，`currentFunc` 是空的，里面的调用和函数引用全丢，于是通过 modifier 注册的函数被误报未使用。现在给它一个合成的 `<module-init>` 节点，并作为默认入口点——模块加载时它必然执行。

**方法和类型的归属。** `StructDecl` / `ExtendDecl` 里的方法按类型名前缀命名（比如 `Result.string`），构造调用 `Foo()` 匹配到 `Foo.init`。另外，字段类型带泛型参数（`ArrayList<Result>`）时的依赖以前漏报，这次把 `CompositeType` 的类型参数也收进来。

## 验证与安装

换完后有 16 个单元测试；构建改成静态链接（`--static`），产物不再依赖 `libstdx.syntax.so` 和 `LD_LIBRARY_PATH`。安装前先切到 cjc 1.2.1 和 stdx 1.2.1 的静态库：

```bash
cjvs use 1.2.1
cjvs stdx use 1.2.1.1 static
eval "$(cjvs env bash)"
eval "$(cjvs stdx-env bash)"
cjpm install codegraph-0.2.0
```

中心仓包名 `codegraph`（[pkg.cangjie-lang.cn/packages/codegraph](https://pkg.cangjie-lang.cn/packages/codegraph)），当前 0.2.0。实现约 1700 行、测试约 700 行。

一个跟工具无关的提醒：机器上如果装过 npm 里同名的 `codegraph`，命令可能先命中它——`which codegraph` 确认一下路径（我这台机器的 PATH 里 npm 的 bin 排在前面，中过一次）。

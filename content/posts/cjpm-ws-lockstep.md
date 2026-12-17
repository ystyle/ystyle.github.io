---
title: 一个工作区一个版本号：cjpm-ws 的 lockstep 版本与批量发布
subtitle: 声明写在 workspace.toml，cjpm ws sync 写回各成员——物化型同步
date: 2026-12-17 11:20:00
lastmod: 2026-12-17 11:20:00
slug: cjpm-ws-lockstep
categories:
- 软件
tags:
- 仓颉
- Cangjie
- cjpm-ws
- 工作区
- 发布
---

cjpm-ws 是 cjpm 工作区（`[workspace]`）的增强工具，通过 cjpm 的命令扩展机制挂在 `cjpm ws` 下面，命令有 `init` / `check` / `sync` / `bump` / `bundle` / `publish` / `tag` 七条。它补的是 cjpm 目前缺的三样东西：**统一的版本号（lockstep）**、**共享依赖对齐**、**按拓扑序批量发布**。当前 0.1.7。

仓库在 [atomgit.com/ystyle/cjpm-ws](https://atomgit.com/ystyle/cjpm-ws)，中心仓包名 `ystyle::cjpm_ws`。

## 为什么需要它

cjpm 的 `[workspace]` 现在只有这些字段：

```text
members / build-members / test-members /
compile-option / override-compile-option /
link-option / target-dir
```

没有 `version`，没有共享依赖表，`cjpm publish` 也没有批量语义。多包产品只能逐个包改版本号、靠人肉保持一致——实测漂移过：`cordis_core 0.1.0`、`cordis_host 0.2.0`、`cordis_xisp 0.1.0` 三档并存。

而且成员目录里依赖是**从 registry 解析**的（不走本地成员），发布只能按拓扑序逐个来，顺序错了会报 `no available version for module 'X' by require 'Y'`。

## 为什么是「物化型」同步

多包工作区统一版本，别的生态有两种做法：

- **继承型**：成员文件里不写版本，解析期从工作区继承。Cargo 的 `[workspace.package] version` 配成员 `version.workspace = true`、`[workspace.dependencies]`，pnpm 的 `catalog:`，.NET 的 `Directory.Packages.props`，Maven 的 `dependencyManagement` 都是这一类。
- **物化型**：把工作区的声明写回各个模块，成员文件里仍然写死版本。Go 的 `go work sync` 是这一类。

实测下来，cjpm **容忍但忽略** `[workspace.package]` 和 `[workspace.dependencies]`——`build`、`check`、`tree` 全过，`tree` 里也不会多出依赖，既不报错也不提供继承。所以 cjpm-ws 只能做物化型：声明写在一个独立的 `workspace.toml` 里（用跟 Cargo 同名的 `[workspace.package]` / `[workspace.dependencies]` 表），`cjpm ws sync` 再把它写进各成员的 `cjpm.toml`。

清单放在独立文件而不是根 `cjpm.toml` 里，是为了避开 cjpm 以后可能引入的同名语义；等官方支持继承之后，这份清单可以 1:1 迁移过去，本工具退役。

![cjpm 只能做物化型同步](/img/cjpm-ws/01-lockstep.png)

## 规则

一个 `[workspace]` 视为**一个产品**：

- 已发布成员共用同一版本号（lockstep）：任一成员有实质变更，整产品推进一个版本，零改动的成员跟着发版；
- 测试 / 示例包（`*_tests` / `*_examples`）不参与、不发布；
- 共享依赖只对齐成员**已经声明**的同键依赖，不替成员新增；
- 跨 workspace 的依赖仍写精确版本号；库一律不用版本区间。

清单长这样（节选自一个真实工作区）：

```toml
[workspace.package]
  version = "0.3.0"

[workspace.dependencies]
  "jsonvalue" = "1.1.1"
  "ystyle::jsonrpc" = "0.7.9"

[workspace.publish]
  members = []
  exclude = []
```

`members` 留空表示自动：workspace 的 members 里除 `*_tests` / `*_examples` 以外的全部参与发布。

## 七条命令

```bash
cjpm ws init  [dir] [-w]   # 生成清单
cjpm ws check [dir]        # 只读校验
cjpm ws sync  [dir] [-w]   # 写回成员
cjpm ws bump  <ver> [dir] [-w]
cjpm ws bundle  [dir] [-n] # 批量打包
cjpm ws publish [dir] [-n] # 批量发布
cjpm ws tag   [dir] [-n]   # 打 tag
```

写文件的三条（`init` / `sync` / `bump`）默认只预览，要 `-w` 才落盘；调 cjpm 的两条（`bundle` / `publish`）默认真执行，要 `-n` 预览。`check` 是只读的，可以当 CI 闸门，`--rounds` 还会给出发布批次。拿一个三成员的 workspace 跑：

```text
清单: ./workspace.toml（产品版本 v0.1.3）

已发布成员（参与统一版本）:
  uhp  v0.1.3   成员依赖: -
  uhp_opencode  v0.1.3   成员依赖: uhp
  uhp_acp  v0.1.3   成员依赖: uhp

发布批次（最少 2 轮）:
  第 1 轮: uhp
  第 2 轮: uhp_acp, uhp_opencode
```

最后一行是 `[通过] 版本一致、成员间依赖一致、共享依赖一致、无环`。

## publish 的两道闸门

`cjpm ws publish` 按拓扑序批量发，但动手之前会先过两道检查。

**目标仓判定。** 官方中心仓（`pkg.cangjie-lang.cn`）无条件拒绝——版本发上去删不掉、覆盖不了。跟 `~/.cjpm/cangjie-repo-office.toml` 里 registry 相同的也拒绝；跟 private 的 registry 相同放行（按命名约定当作预演仓）；回环地址放行；其它内网或自建地址要显式加 `--rehearsal`。理由很直接：能否覆盖同版本是服务端的权限，客户端从 `cangjie-repo.toml` 里读不到，工具不去猜，要么能确认，要么让用户声明。源码里也不写任何具体的内网地址。

**制品检查。** 两层：

1. **静态预检**，读成员 `cjpm.toml` 的 `include` / `exclude`，零成本。`exclude` 里没锚定的目录名（写 `examples` 而不是 `/examples`）会把 `src/examples` 一起挡掉；`docs-site/` 不在 cjpm 的默认排除里（默认只排除 `docs/`、`examples/`、`tests/`），漏挡就会整个打进包。
2. **内容检查**，读 `.cjp`（其实是 gzip 的 tar），看顶层条目里有没有 `docs/`、`docs-site/`、`examples/`、`tests/`、`scripts/`、`AGENTS.md`。用的是自家 `ystyle::tar` 加 `stdx.compress.zlib`，不依赖系统的 `tar`。制品缺失或读取失败时告警并跳过，不假装检查过。

## 为什么写回是「定点改写」

成员的 `cjpm.toml` 是人手维护的，注释里带着告警和出处。用 `tomlcj` 反序列化之后再整体序列化回写，会把注释吃掉、把键重排一遍。所以 `sync` / `bump` 只按行定位要改的字段（`[package].version`、`[dependencies]` 里目标键的版本串），其余字节原样保留。

分析部分没有重写，直接复用了 cjdep 的 public 接口（`loadRoot`、`parsePackageSection`、`parseDepTable` 等），本仓只做三层：清单解析、工作区模型（已发布集合加拓扑序）、定点改写。这样「什么算依赖、版本怎么读」只有一份实现。

## 产品级 tag

`cjpm ws tag` 打的不是某个成员的 tag，而是产品级的，名字由清单版本推导（`v<version>`），不接受手填——手填就会重新出现「tag 和声明不一致」的问题。打之前挡两种脏状态：成员版本没对齐，或者工作树有未提交的改动（`-f` 可跳过）。用的是轻量 tag：`git tag -a` 需要 git 身份，在 CI 或最小环境里会直接失败。默认只建本地 tag，`--push` 才推——推送是发布行为，不该由默认动作代劳。

## 装完必须改个名

```bash
cjpm install ystyle::cjpm_ws-0.1.7
```

这样装出来的是 `~/.cjpm/bin/cjpm_ws`（下划线），因为模块名不能带连字符；而 `cjpm ws` 找的是 `~/.cjpm/bin/cjpm-ws`。不改名的话 `cjpm ws` 跑的仍是**旧版本**，而且不报任何错——0.1.6 到 0.1.7 就这么漏过一次。要么手动改名：

```bash
cp -f ~/.cjpm/bin/cjpm_ws \
  ~/.cjpm/bin/cjpm-ws
cjpm ws -V
```

要么安装时直接指名字：

```bash
cjpm install ystyle::cjpm_ws-0.1.7 \
  --name cjpm-ws
```

`cjpm install` 没有 `-o`，`--name` 是「选取名为 X 的产物」；带连字符的 `cjpm-ws` 是 `build.cj` 的 post-build 钩子复制出来的，顺便设好可执行位。

cjpm-ws 实现 1915 行、测试 845 行（41 个 `@Test`），产物静态链接，不依赖 cjvs 运行时。

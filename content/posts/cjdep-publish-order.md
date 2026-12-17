---
title: 先发谁、谁要升依赖：cjdep 怎么给一堆本地包排发布顺序
subtitle: 依赖图、中心仓状态、本地 git 改动；版本号没变但内容变了，也算「需要发布」
date: 2026-12-17 11:10:00
lastmod: 2026-12-17 11:10:00
slug: cjdep-publish-order
categories:
- 软件
tags:
- 仓颉
- Cangjie
- cjdep
- 依赖分析
- 发布
---

cjdep 是一个仓颉依赖分析与发布顺序工具（当前 1.4.0）：扫描一个目录下的仓颉包（单项目或 `[workspace]`），把本地 `path` 依赖和 `cjpm.toml` 里声明的版本连成一张依赖图，再对照中心仓，回答三个问题——哪些包需要发布、按什么顺序发、哪些依赖的版本旧了。

仓库在 [atomgit.com/ystyle/cjdep](https://atomgit.com/ystyle/cjdep)，中心仓 `ystyle::cjdep`：

```bash
cjpm install ystyle::cjdep-1.4.0
```

## 四条命令

```bash
cjdep plan [root]   # 顺序/未发布/升级
cjdep graph [root]  # 依赖图，--dot
cjdep check [root]  # 校验，退出码非 0
cjdep lint [root]   # 依赖卫生检查
```

`plan` 是默认命令。拿一个成员都发过版的 workspace 跑一遍，输出分几段：

```text
## 二、依赖需升级的包
  （无）
## 四、已发布（无需处理）
  uhp_acp, uhp_opencode, uhp
```

最后一行是汇总：`3 个命中包中 0 需发布（0 版本未发布 + 0 本地有改动），0 项依赖需升级，0 个环`。

## 发布顺序怎么算出来

发布顺序是分六步算出来的：

1. **发现入口包**：root 有 `cjpm.toml` 就解析，是 `[workspace]` 就展开 members；没有就递归扫描子目录里的 `cjpm.toml`。
2. **递归解析 `path` 依赖**：相对路径 → 目标 `cjpm.toml` → 包名、版本、它自己的依赖。
3. **连成有向图**：用包全名（`org::name`）把工作区成员、path 目标、同名的 registry 依赖连在一起。
4. **拓扑排序**：依赖先于依赖者，顺手检出环。
5. **查中心仓**，给每个本地包判状态：`need_publish`（这个版本还没发）、`version_optional`（已发布，但中心仓有更新的版本可选）、`already_exists`（发过了）、`conflict`（同名同版本，但 sha256 对不上）。
6. **看每个依赖**：registry 依赖声明的版本低于中心仓最新 → 提示升级；path 依赖的目标已经发布 → 建议改成显式版本号。

![cjdep 的判断流程](/img/cjdep/01-plan.png)

## 一个补上的盲区：版本号没变，内容变了

上面的判定有个前提——「本地版本号 == 中心仓已有版本」就当作没改动。这个前提在真实开发里被打破过。

一次实际事故：本地修了 `json-rpc` 里 `receiveLoop` 的一个 bug——以前单条消息出错会关掉整个服务——没升版本号，还是 `0.7.1`，git 已经提交；而 `chronomem`、`mcp-cj` 的 `cjpm.toml` 里写的是 registry 依赖 `ystyle::jsonrpc = 0.7.1`。`cjdep plan` 看到本地的 `0.7.1` 和中心仓一致，判定它不需要发布，没把它列进发布顺序。要是照这个顺序去发 `chronomem`，它拿到的还是中心仓里的旧版 jsonrpc，那个修复根本不生效。

修法：给「需要发布」的判定加上**本地 git 改动检测**。最近 tag 之后有 commit，或者工作区有未提交的改动（dirty），也算「需要发布」，并给依赖它的库发联动提示。只统计 `.cj` 源码改动，且排除 `*_test.cj`——改 README、改 `cjpm.toml`、改构建配置不会触发，否则改个文档也要发版。不想查这一项（比如纯离线分析）用 `--no-git` 关掉。

## 发布批次：--rounds

`--rounds` 把还需要发布的包按依赖关系分层，给出最少几轮能发完。同一轮内互相没有依赖，可以同批发：

```text
## 最少轮数：2 轮（共 3 个包）
第 1 轮（1 个包）
    uhp: uhp
第 2 轮（2 个包）
    uhp: uhp_acp, uhp_opencode

## 临界路径（决定轮数的最长链，2 步）
    uhp → uhp_acp
```

默认只对「还需发布」的包分层（已发布的视为已满足，不占轮次）；`--rounds-all` 对全部本地包分层，用来看整张产品发布图的形状。输出还会带一个**交叉点**：被多个产品共同依赖的包。

## 反向影响链：plan -p

`cjdep plan -p <包>` 只看一个包和相关的影响链：直接依赖它的本地包有几个、谁需要升级声明、谁要跟着发版，以及可选的升级版本。比如对已经发完版的 `uhp` 跑：

```text
直接依赖它的本地包: 2 个
  依赖它的 2 个本地包均无需动作
  （声明已覆盖或无需处理）
```

## lint：库别以源码方式依赖 stdx

12 月 4 日加了一个 `lint` 命令，做离线依赖卫生检查。拦的是一种具体写法：**库以源码方式依赖 stdx**。

原因在链接期：cjpm 的 `link-option` 不向下游传递。下游工程只声明你这个包时，拿不到 stdx 的 FFI 链接选项，链接就报 `DYN_*/CJ_* undefined`。库应该改用 `[target.<triple>.bin-dependencies]` 的 `path-option` 引用预编译 stdx，由最终产品统一引入 stdx。

规则名是 `stdx-source-dep`，没问题时输出 `未发现问题（扫描 3 个包）。`，有问题时退出码非 0，可以挂在 CI 里。

## 配置与输出

默认不过滤，分析目录下所有本地包。想只分析自己的组织或仓库，用 `.cjdep.toml`：

```toml
author = ["ystyle"]
repo-prefix = [
  "https://atomgit.com/ystyle/",
]
```

三个位置的文件按顺序读取并合并，后加载的覆盖同名字段：`~/.cjdep.toml` → `{root}/.cjdep.toml` → `./.cjdep.toml`。命令行上的 `--author`、`--repo-prefix`、`--exclude-dir`、`--depth` 优先于配置文件，`--all` 最高，覆盖所有过滤。

除了文本输出，`-j` 给 JSON，`graph --dot` 给 Graphviz DOT，方便脚本和画图用。

cjdep 实现约 5000 行，带 2106 行测试、107 个 `@Test`。发版前跑一下 `cjdep plan`，今天改的包里哪些还没发、谁要跟着升依赖，一眼能看到。

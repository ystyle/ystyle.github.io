---
title: 预编译依赖：把 stdx 的 bin-dependencies 用法搬进普通仓颉项目
subtitle: 库只交 .cjo 和 .a，下游不抄 FFI 链接选项、不装 C 工具链，还能打出单文件静态产物
date: 2026-12-17 16:00:00
lastmod: 2026-12-17 16:00:00
slug: cangjie-prebuilt-bin-dependencies
categories:
- 软件
tags:
- 仓颉
- Cangjie
- cjpm
- stdx
- 依赖管理
- 预编译
---

中心仓现在可以直接写 `stdx = { version = "1.2.0", output-type = "static" }` 了。但拿它给库用，会有个麻烦：库链接时用到的 FFI 库不会传给下游，每个用这个库的产品都得自己抄一份链接选项。

我们实际在用的另一条路是 cjvs 的预编译 stdx，配 `[target.<triple>.bin-dependencies] path-option`。这条路不只对 stdx 成立：一个普通仓颉项目也能把依赖做成预编译的 `.cjo` + `.a` 交出去，下游只列目录。

![两条路：源码依赖 stdx vs 预编译目录](/img/prebuilt-bin-deps/01-two-paths.png "link-option 不向下游传，bin-dependencies 的 path-option 会")

## 源码依赖 stdx，库这一侧的问题

先看直接依赖中心仓源码包的实测结果（cjc/cjpm 1.2.1）：

- 只 import `stdx.encoding.hex`、`base64` 这类纯仓颉包：一行依赖就能编过。
- 用到 `stdx.crypto.digest`、`stdx.encoding.json.stream`：`output-type = "dynamic"` 能编过，运行前要把 `target/release/stdx` 加进 `LD_LIBRARY_PATH`。
- 同样的 import 改成 `output-type = "static"`：链接报 `undefined reference to DYN_SHA256_Init / CJ_ReadString / CJ_JSON_FloatPrint`。要在 `[package]` 的 `compile-option` 里补上 `-lcangjie-dynamicLoader-opensslFFI`、`-lstdx.encoding.json.streamFFI` 等一串库才过；想要真正不依赖 `.so`，还得换成 `-l:libxxxFFI.a` 再加 `--static`。

直接用的产品自己补一遍还凑合。麻烦在库：A 的 `cjpm.toml` 里写 `stdx = { version = "1.2.0", output-type = "static" }`，A 再在 `compile-option` 里补了 FFI，产品 F 只写 `a = { path = "../A" }`。F 的链接失败，报 `undefined reference to DYN_SHA1 / MallocDynMsg / CJ_ReadString / CJ_JSON_FloatPrint`，必须把 A 用到的那串 FFI 库在 F 里再抄一遍。A 以后多用了一个 stdx 包，比如从只用 `crypto.digest` 到也用 `net.tls`，所有下游会一起在链接期报错，而报错信息不会指向 A。

官方在 [Cangjie/UsersForum#3573](https://atomgit.com/Cangjie/UsersForum/issues/3573) 的答复确认了这是当前规格：模块内配置的 `link-option` 只作用于该模块；最终程序 F 通过 A 静态链接 stdx 时，要在 F 里声明实际用到的 FFI 库；A 和 F 对 stdx 的 `output-type` 还必须一致，一边 static 一边 dynamic 会报 `no available artifact of module 'stdx' could match all requirements from these modules`。

另外，走源码构建要把标准库扩展的 C 部分全编一遍：要求 clang 15.x、cmake 4 以下、ninja、openssl 等工具。哪怕只 import `stdx.encoding.hex`，每次 build 也会重编那些 C 库，实测十秒上下；Arch 这类滚动发行版默认的 clang 23 还会在 `-Werror` 上直接失败。这些也都在 [#3574](https://atomgit.com/Cangjie/UsersForum/issues/3574) 里开着。

## bin-dependencies 是什么

cjvs 安装 stdx 时会给你一个预编译目录，`CANGJIE_STDX_PATH` 指向它（输出形如 `~/.config/cjvs/stdx/1.2.1.1/.../static/stdx`，中间省略了平台目录）：

```bash
eval "$(cjvs env zsh)"
eval "$(cjvs stdx-env zsh)"
echo "$CANGJIE_STDX_PATH"
```

目录里是每个包一份 `stdx.*.cjo` 和 `libstdx.*.a`。在工程 `cjpm.toml` 的 `[target.x86_64-unknown-linux-gnu.bin-dependencies]` 段里列上这个目录：

```toml
path-option = ["${CANGJIE_STDX_PATH}"]
```

和 `[dependencies]` 的区别是，cjpm 不会去编译这个目录，只把里面的 `.cjo` 当成已经编好的模块来解析 `import`，链接时把 `-L <目录>` 和对应包的 `-l<包名>` 加到命令里。所以它不要求消费者有 clang/cmake，也不用担心源码 stdx 的 `output-type` 冲突。

还有一个实测确认的区别：**`link-option` 不向下游传，`bin-dependencies` 的 `path-option` 会**。库的 `cjpm.toml` 里声明 `path-option = ["${CANGJIE_STDX_PATH}"]`，另一个可执行工程只写 `greet = { path = "../greet" }`，它的链接命令里自动出现 `-L …/static/stdx` 和 `-lstdx.*`，消费者完全没写 stdx 配置。所以用预编译 stdx 发布库时，下游只写库名就能链上；要单文件，再在消费者的 `compile-option` 里加 `--static`。

## 一个现成的例子：kaf-cj-higo

`kaf-cj-higo` 是鸿蒙版 TXT → EPUB 工具，基于 cjpm-higo 构建。它没有用 `[dependencies]` 引用自己的核心库：

- `entry/cjpm.toml` 的 `[dependencies]` 是空的；
- `target.aarch64-linux-ohos.bin-dependencies` 段的 `path-option` 里列预编译目录，实际只用得上 `kaf_core` 一个：

```toml
path-option = [
  "${AARCH64_LIBS}",
  "${AARCH64_MACRO_LIBS}",
  "${AARCH64_KIT_LIBS}",
  "deps/aarch64-linux-ohos/kaf_core",
]
```

- 目录里是编译产物：`kaf_core/kaf_core.cjo`、`kaf_core/libkaf_core.a`，以及 dynamic 库对应的 `kaf_core/libkaf_core.so`；
- 源码里只写 `import kaf_core.*`，不用在 `[dependencies]` 里声明 `kaf_core`。

仓库里原来的配置还列了 `epub`、`sonyflake`、`zip@ystyle`、`embed`、`mustache` 五个目录。我把 `entry/cjpm.toml` 的副本裁到只剩 `kaf_core` 后重新构建，入口的编译和链接都过了：`kaf_core` 是 dynamic 库，`libkaf_core.so` 里已经带着它依赖的 `epub` 等模块的符号，入口只需要链接 `libkaf_core.so`。那五个目录在当前 entry 的构建里用不上，保留它们不影响结果，只是多列了。

起因是 hvigor 的 `CangjieHapDependency` 扫描 path/git 依赖的传递依赖时，遇到中心仓包会报 `00308018`。把所有依赖换成预编译目录后，这个扫描环节就绕过去了。这部分是鸿蒙工程自己的事，但 `cjpm.toml` 的写法不依赖鸿蒙。

## 搬到普通项目

拿一个普通 x86_64 工程做同样的配置。库 `greet` 有一个根包 `greet` 和一个子包 `greet.fmt`，并且用了 `stdx.crypto.digest.SHA256`，也就是说链接期确实会碰到 stdx：

```cangjie
// greet/src/greet.cj
package greet

import stdx.crypto.digest.SHA256
import stdx.encoding.hex.toHexString
import greet.fmt.bracket

public func sha256Hex(s: String): String {
    let digest = SHA256()
    digest.write(s.toArray())
    toHexString(digest.finish())
}

public func greet(name: String): String {
    "hello " + bracket(name)
}
```

库的 `cjpm.toml` 里 `output-type = "static"`，并按上面写 `path-option = ["${CANGJIE_STDX_PATH}"]`。编译后看产物目录：

```text
greet/target/release/greet/
  greet.cjo
  greet.fmt.cjo
  libgreet.a
  libgreet.fmt.a
```

把 `.cjo` 和 `.a` 拷到一个给消费者用的目录（多平台时在目录名里带上 triple，这里先简化为 `prebuilt/greet`）：

```bash
# 在 greet 目录里 cjpm build 之后，
# 到 demo 根目录执行
mkdir -p prebuilt/greet
cp greet/target/release/greet/*.cjo \
   greet/target/release/greet/*.a \
   prebuilt/greet/
```

`incremental-cache.json` 之类的构建缓存不用带。消费者工程 `app` 的配置：

```toml
[package]
  cjc-version = "1.2.1"
  name = "app"
  output-type = "executable"
  src-dir = "src"
  compile-option = "--static"
  license = ["MIT"]

[dependencies]
```

再在 `[target.x86_64-unknown-linux-gnu.bin-dependencies]` 段里写：

```toml
path-option = [
  "../prebuilt/greet",
  "${CANGJIE_STDX_PATH}",
]
```

`[dependencies]` 故意留空。`compile-option = "--static"` 是给单文件产物用的，让仓颉运行时也静态链进去；注意它不是 `cjpm build --static`（那样跑会报 `can not find the customized key 'static'`）。消费者的源码只 `import greet.*`，不 import stdx：

```cangjie
package app

import greet.*

main(): Int64 {
    println(greet("cangjie"))
    println(sha256Hex("cangjie"))
    return 0
}
```

构建并运行：

```text
hello [cangjie]
5470888265f4518baa58766f7175df14...
```

第二行是 `cangjie` 的 SHA-256（这里截了开头）。`ldd target/release/bin/main` 只剩 `libstdc++`、`libm`、`libc`、`libgcc_s`，`env -i ./target/release/bin/main` 也输出同样的内容。`cjpm test` 在这个配置下跑过 2/2（测试里调用了 `greet` 和 `sha256Hex`）。

`cjpm build -V` 里最终链接命令的关键部分（路径有省略）：

```text
-L .../prebuilt/greet
-L .../static/stdx
-lgreet -lgreet.fmt
-lstdx.encoding.hex
-lstdx.crypto.digest
-lstdx.crypto.common
-lstdx.encoding.base64
--static --output-type=exe -o=main
```

没有 `-l...FFI`。原因在预编译的 stdx 归档里：`nm libstdx.crypto.digest.a` 能看到 `opensslSymbols.c.o` 已经带着 `DYN_SHA256_Init` 这些符号。这也是为什么这条路不需要下游补 FFI 链接选项。

## 缺一个目录会怎样

`greet` 的源码没有直接 import stdx，但 `libgreet.a` 里引用了 `stdx.crypto.digest` 和 `stdx.encoding.hex`。如果消费者的 `path-option` 只写 `prebuilt/greet`、把 `${CANGJIE_STDX_PATH}` 删掉，链接直接报 `undefined reference to ...SHA256.ti`，后面跟着一串 `stdx.crypto.digest` 的符号。

所以直接列预编译目录时，要不要把传递依赖都列出来，取决于库产物的形态。`greet` 是静态库，`libgreet.a` 里只有自己的目标文件，它引用的 stdx 符号要靠 stdx 目录里的归档补上，缺了就链接失败；`kaf_core` 是 dynamic 库，静态依赖已经链进 `libkaf_core.so`，消费者只列它一个目录就够。cjpm 不会从中心仓自动取预编译包，也不会读一个裸预编译目录里的依赖关系。

如果消费者是用源码依赖库（`greet = { path = "../greet" }`），库的 `cjpm.toml` 就在依赖图里，它的 `bin-dependencies` 会被自动带进来，这时下游不用自己再列 stdx 目录。两种接法的区别：

| 下游怎么接 | 下游 cjpm.toml 要写什么 | 适合什么情况 |
| --- | --- | --- |
| 源码依赖库 | `greet = { path = "../greet" }`，不写 stdx | 同工作区开发；库的 `path-option` 会自动传给下游 |
| 只拿预编译目录 | 空的 `[dependencies]`，`path-option` 列出需要的目录；静态库要列全传递依赖，dynamic 库看它自己的 `.so` 是否已含依赖 | 交付预编译产物、构建系统处理不了传递依赖，如 kaf-cj-higo |

还有一种折中：把预编译产物包成一个只含空 `src` 和 `bin-dependencies` 的壳模块，消费者写一条 `path`/`git` 依赖就行。社区里有人给 stdx 做过这种包（单 commit），我在本机验证过 `path` 依赖的消费方式能构建运行。不过中心仓上的 `stdx` 模块名已经被官方占用，加 `organization` 又会让 import 变成 `org::stdx.*`，所以第三方的壳包只能走私有或本地分发。自己的库没有这个撞名问题，但中心仓怎么处理带预编译制品的壳模块，我没有发过，这里不下结论。

## 代价和边界

- **制品和工具链绑定**。`.cjo` / `.a` 是在特定 cjc 版本、目标平台、编译选项下产出的。这个 demo 用的是 cjc/cjpm 1.2.1、x86_64-unknown-linux-gnu、stdx 1.2.1.1。换 cjc 版本就重新编库、重新拷产物，不要混用。
- **多平台要各放一份**。`prebuilt/x86_64-unknown-linux-gnu/greet`、`prebuilt/aarch64-linux-ohos/greet`，并在 `cjpm.toml` 里为每个 triple 各写一个 `[target.<triple>.bin-dependencies]` 块。
- **没有版本号管理**。`path-option` 只是一串目录，没有中心仓的版本解析、`cjpm update` 也不管它。升级靠重新生成并替换目录；路径换了，所有消费者的 `cjpm.toml` 要跟着改。
- **静态还是动态，看目录里放了什么**。如果 `.a` 和 `.so` 放在同一个目录，链接器会优先选 `.so`，运行时就要把目录加进 `LD_LIBRARY_PATH`。要单文件，只放 `.a`（或者用 `-l:libxxx.a`），再加上 `--static`。
- **不是发版机制**。它解决的是“我这台构建机、这个平台上的编译产物怎么交给工程”，不解决“给它发个 1.2.0 到中心仓让任何人拉取”。

## 怎么选

库本身带 FFI/native 代码、或者希望下游完全不碰 stdx 链接选项、或者构建系统处理不了传递源码依赖时，用预编译目录 + `bin-dependencies`。纯仓颉、没有 FFI 的库，下游又是可执行工程，直接用中心仓源码依赖更省事（dynamic 时带上 `LD_LIBRARY_PATH` 即可）。

官方在 [#3574](https://atomgit.com/Cangjie/UsersForum/issues/3574) 跟踪“预编译产物按平台自动匹配”。如果这个能力落地，源码依赖也能做到今天用 `bin-dependencies` 的效果，到时候再迁移。

以上命令和输出都在 cjc/cjpm 1.2.1、stdx 1.2.1.1、x86_64-unknown-linux-gnu 上实测得到。

---
title: "@Page 不是注解，是编译期插了一段代码"
subtitle: 在仓颉宏里手拼 Token，以及三个绕不开的代价
date: 2026-12-01 10:00:00
lastmod: 2026-12-01 10:00:00
slug: cjxt-macros
categories:
- 软件
tags:
- 仓颉
- cjxt
- 宏
- Web
---

cjxt 里最像「魔法」的两个东西是 `@Page` 和 `@importCSS`。写一行 `@Page["/about", "关于我们"]`，路由就注册好了；写一行 `@importCSS("style.css")`，样式就有了作用域。

它们看起来像注解，实际上是**代码生成**——编译期把「你懒得手写的那段代码」拼出来，插在你写的东西后面。

整套宏一共 428 行，在 `src/macros/` 下。这篇讲它怎么拼、为什么要拼、以及拼 Token 的代价。

## @Page 展开成什么

先看结果。你写：

```cangjie
@Page["/about", "关于我们", needLogin]
class AboutPage <: Component { ... }
```

宏在**类定义之后**插入一行等价于：

```cangjie
RouteRegistry.global().register(
    "/about", { => AboutPage() },
    "关于我们", needLogin)
```

也就是说，注册路由这件事被从「手写」变成「编译器替你写」。`RouteRegistry` 是个全局注册表，框架启动时读它建路由表。

那宏怎么知道该填什么？它**解析你写的 attribute**：

| 位置 | 取什么 | 用途 |
| --- | --- | --- |
| 第 1 个字符串 | `"/about"` | 路径 |
| 第 2 个字符串 | `"关于我们"` | 页面标题 |
| 字符串之后的标识符 | `needLogin` | 守卫函数 |
| 再往后一个 | `siteLayout` | 布局函数 |
| 类定义里的类名 | `AboutPage` | 工厂函数 `{ => AboutPage() }` |

注意它**不是按位置硬取**——字符串和标识符分开扫，因为 `@Page` 的四个参数里有俩可选。写成 `@Page["/about", "关于我们"]` 也是合法的，那时守卫和布局就不传。

## 为什么要编译期做

静态语言没有运行时反射，**没法在启动时「扫描所有类、找到标了 @Page 的那些」**。所以这个注册动作只能发生在两个地方：要么你自己手写，要么编译器替你写。

手写的问题很具体：路由一多，注册代码和类定义隔了几百行，加一个页面要改两个地方，忘一个就是 404。

宏把这两件事绑在一起了：**声明路由的地方，就是写页面的地方**。

## @importCSS 也是同一套路

它做的更多：读文件、可选编 SCSS、给类名加内容 hash、生成一张映射表。

展开后大致是：

```cangjie
let css = cssModule([
    ("card", "card_8387104332281640942"),
    ("_css", "…整份 CSS 全文…"),
])
```

所以 `cls("card")` 只是查这张表。这部分细节留到下一篇讲——那里有它自己的取舍。

## 代价一：拼 Token 很难读

宏返回的是 `Tokens`，不是字符串。想把一段代码插进去，得一个 token 一个 token 地拼：

```cangjie
reg = reg + Token(TokenKind.LPAREN)
reg = reg + Token(TokenKind.COMMA)
reg = reg + Token(TokenKind.IDENTIFIER,
                      guard)
```

`@Page` 这个宏里，光是拼那一次 `register(...)` 调用，就有二十多行这样的语句。

**为什么不用字符串拼？** 因为宏的输出必须是 token 流，而且要把用户写的标识符原样带过去——字符串拼的话，`needLogin` 到了生成代码里就是个普通字符串，不再是「引用那个函数」。

代价是可读性。这段代码读起来像汇编，改一个参数位置要数 token。

## 代价二：报错指向生成的代码

宏展开后的代码不是人写的，编译器报错时行号会指到展开结果里。**你写的那行没错，错在宏拼出来的东西**——但错误信息不会这么告诉你。

所以宏本身的逻辑必须自己先兜住：`@Page` 里那些 `if (className == "") { return input }`、`if (path == "") { return input }`，都是在**宁可什么都不做也不要生成半截代码**。生成错了比不生成更难查。

## 代价三：缓存目录不能按 cwd 定位

这条是踩出来的。

`@importCSS` 要编 SCSS、存中间产物，得有个缓存目录。最直觉的写法是按当前工作目录拼 `target/.css-cache/`——**在 workspace 里会漂**。

源码里那段注释写得很直白：

> 宏在同一 cjc 进程里可能被多个包先后展开，按 cwd 相对写会随工作目录漂移（workspace 下尤其明显）。

所以现在改成「按项目目录定位」：先解析出项目根，再拼 `target/.css-cache/`。宏在编译期跑，拿不到运行时的任何上下文，**它能信任的只有自己解析出来的路径**。

## 一个加分的设计：可选依赖不该变硬依赖

`@importCSS` 支持 `.scss`，靠的是调系统 `sass`。但**没装 sass 不该让整个项目编译失败**——SCSS 只是可选增强。

所以执行失败时它降级：把原文当 CSS 直接输出，顺手打一行提示。

```text
sass 执行失败，@importCSS[sass] /
@importCSS(.scss) 将按原文输出
```

这里有个细节容易写错：`executeWithOutput` 在命令不存在时**是抛异常，不是返回非零码**。所以必须用 `try` 兜住，否则「没装 sass」会变成编译错误。

## 什么时候该用宏

这套东西的判据很短：

**「有没有一段代码，每次都要写，而且完全由已有的声明推出来」**——有，就用宏。路由注册是典型：路径、标题、守卫、类名都已经写在那了，注册语句只是搬运。

反过来，**宏里不要放业务逻辑**。它的输出没人读得懂，出错没人查得动。cjxt 的两个宏都只做「搬运 + 生成声明」，一行业务判断都没有。

---

仓库：[atomgit.com/ystyle/cjxt](https://atomgit.com/ystyle/cjxt)，宏在 `src/macros/`（`page_macro.cj` 90 行、`define_css.cj` 256 行）。上一篇讲[组件库](https://ystyle.top/2026/11/30/cjxt-component-library/)，下一篇讲样式隔离。

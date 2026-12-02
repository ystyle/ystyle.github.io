---
title: 类名后面那串数字：把 CSS Modules 搬进仓颉宏
subtitle: 内容 hash 当作用域，以及一条 Element Plus 的例外
date: 2026-12-01 12:00:00
lastmod: 2026-12-01 12:00:00
slug: cjxt-css-scope
categories:
- 软件
tags:
- 仓颉
- cjxt
- CSS
- Web
- 宏
---

写页面时最烦的事之一，是**两个组件用了同一个类名**。`.card` 在 A 组件里是圆角白底，在 B 组件里是虚线框，谁后加载谁赢。

前端生态的解法是 CSS Modules 或 scoped CSS：**编译期给类名加个后缀**，把作用域关进模块里。cjxt 用的是同一招，只不过执行者是仓颉宏。

![源 CSS、编译产物、浏览器里的 class 三者对照](/img/cjxt/08-css-scope.png "整份文件共用一个 hash——这说明作用域是「按文件」算的，不是按类名")

## 类名长什么样

你在 CSS 里写：

```css
.card { border-radius: 4px; }
```

编译之后实际发到浏览器的是：

```css
.card_8387104332281640942 {
    border-radius: 4px;
}
```

而代码里取类名不再手写字符串，改成查表：

```cangjie
let css = @importCSS("style.css")

public func cls(n: String): String {
    css.get(n)
}
```

`cls("card")` 返回的就是 `"card_8387104332281640942"`。写错类名会返回空串——**类名对不上会立刻表现出来**（元素没样式），不会像手写那样「某个页面悄悄套了别人的样式」。

## hash 是怎么来的

不是随机数，是**这份 CSS 的内容 hash**。

这个选择的好处很实际：改了样式，hash 变，类名跟着变，浏览器缓存的旧 CSS 自动失效——不用 manual bump 版本号，也不用在文件名后面加 `?v=3`。

代价也要说清楚：**改一个字符，整份 CSS 的所有类名都会变**。所以在编译产物里 diff 类名是没有意义的。

## 宏具体做了什么

`@importCSS` 在编译期做四件事：

1. 读文件（`.css` 或 `.scss`，后者调 sass）
2. 算内容 hash
3. **逐字符扫描 `.类名`，改写成 `类名_<hash>`**，同时记下「原名 → 新名」的映射
4. 生成一个 `cssModule([...])` 调用，把映射表和 CSS 全文一起交出去

第 3 步有个细节值得说：**按 Rune 遍历，不按字节**。CSS 里允许中文注释，逐字节切会把多字节 UTF-8 拆散，`String.fromUtf8` 会直接抛异常。这个坑有专门的回归测试（`css_rune_test.cj`）。

## 样式怎么送到浏览器

宏产出两份东西：映射表和一个 `_css` 键（整份 CSS 全文）。取全文用：

```cangjie
public func siteCss(): String {
    css.get("_css")
}
```

然后交给 `App.addCSS`。接下来走哪条路，取决于有没有 HTTP 承载：

| 承载方式 | 样式怎么到浏览器 |
| --- | --- |
| 有 HTTP 服务 | 渲染成 `/_cjxt/css/<hash>.css`，由内置路由提供 |
| 无 HTTP（WebView `file://`） | 直接内联进 HTML |

**业务侧只做一件事：把全文交进去。** 两种承载自动都对。

这里有一条明确的反面写法，示例代码的注释里专门警告过：**不要用 `AppConfig(cssBundle:)` + `serveStatic`**。两个原因——那条路只在 HTTP 下成立（`file://` 取不到绝对路径资源），而且宏已经把各模块汇总写过一次 `bundle.css`，再挂一次等于同一份 CSS 跑两套通道。

## 哪些选择器不受影响

改写只认「`.` 加类名」。所以下面这些**原样保留**：

| 写法 | 会被改写吗 |
| --- | --- |
| `.card` | 会 → `card_8387…` |
| `body` / `*` | 不会 |
| `#app` | 不会 |
| `:root` | 不会 |
| `[data-state="open"]` | 不会 |

这不是省事，是**整套方案能工作的前提**。实测演示站的模块 CSS 里，`.` 开头的选择器全变了，而这两行原样出去：

```css
* { margin: 0; padding: 0; }
body { background: #f0f2f5; }
```

同样，EP 的设计变量全挂在 `:root` 上（`--el-color-primary` 那一串），要是被改写，主题体系当场就崩。

**但复合选择器要小心**：`html.dark` 这种写法里，`html` 不动，`.dark` 会被改成 `.dark_8387…`——于是你的暗色规则和别人的对不上。要么把这类全局开关放进不走宏的那份 CSS，要么约定用属性选择器（`[data-theme="dark"]`）。

## 那条例外：Element Plus

组件库前面讲过，样式是**直接把 EP 原始 SCSS 编译出来**的。那份 CSS 走的是另一条路——**不加 hash，保持全局 BEM 类名**。

为什么不能一起 hash 掉？因为那是别人写好的样式，`.el-button`、`.el-input__inner` 这些类名散落在几万行 CSS 和一套 SCSS 变量体系里。给它统一加后缀，等于把 EP 的样式重写一遍。

所以两套并存，各有各的理由：

| | 自己写的组件 | Element Plus |
| --- | --- | --- |
| 类名 | `card_8387…`（hash 后缀） | `el-card`（全局 BEM） |
| 作用域 | 靠 hash 隔离 | 靠 BEM 前缀隔离 |
| 谁来编译 | `@importCSS` 宏 | `build-css.sh` 单独编译后内嵌 |

**BEM 本身也是一种作用域方案**，只不过前缀是人约定的，不是机器保证的。EP 那种规模的库用人工约定足够——它的类名天然带 `el-` 前缀，不可能撞上业务代码。

## 两条边界的总结

**第一，作用域是编译期决定的，不是运行时的。** 所以没有 `<style scoped>` 那种「浏览器里动态加属性」的花样，样式在生产环境就是一份静态 CSS。

**第二，hash 绑内容。** 这让缓存管理白送，但让「类名稳定」变成不可能——任何按类名做的外部引用（比如第三方脚本里写死的 `.card`）都会在下次改样式时失效。

如果你只需要「别串样式」，这一套够用；如果你需要「类名稳定可被外部依赖」，那就该回到 BEM 那种人工约定。

---

仓库：[atomgit.com/ystyle/cjxt](https://atomgit.com/ystyle/cjxt)，宏在 `src/macros/define_css.cj`（256 行），示例里的用法在 `examples/src/showcase/shared.cj`。上一篇讲[宏系统](https://ystyle.top/2026/12/01/cjxt-macros/)。

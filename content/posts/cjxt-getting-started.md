---
title: 一份仓颉代码写完前后端：cjxt 入门
subtitle: 浏览器只负责画和报事件，判断全在服务端
date: 2026-11-30 09:00:00
lastmod: 2026-11-30 09:00:00
slug: cjxt-getting-started
aliases:
- /2026/11/29/cjxt-getting-started/
categories:
- 软件
tags:
- 仓颉
- cjxt
- Web
- 入门
---

cjxt 让你**用仓颉写网页界面**——不写 HTML、不写 JavaScript，也不装 React/Vue。一个页面就是一个仓颉类，`render()` 里拼出 UI，按钮上挂仓颉函数。

如果你用过 **Gradio 或 Streamlit**，那种「用后端语言写界面、完全不碰前端」的感觉就是这个：界面在服务端拼、浏览器只负责显示和回传操作，两边靠一条长连接连着。区别是那两个更像单页数据工具，cjxt 能写带路由、会话、登录的多页面站点。

这类做法有个正式名字叫**服务端驱动 UI**，Web 圈里对应的东西是 Phoenix LiveView、Hotwire。不管叫什么，共同点是**没有接口层**——不用设计 `/api/xxx`，不用手写 JSON，也不用心疼前端状态和后台对不上。

首屏也走 **SSR**：服务端把整棵树渲染好、序列化后直接内联进 HTML，浏览器拿到第一帧就能画，不用等 WebSocket 建连。只是它的 SSR 产物是一棵待接管的树（JSON），不是一段静态 HTML 标签——这一点后面单独说。

这个模型跟「前后端分离」差得比较远，先看一张图。

![浏览器只做三件事，判断都在服务端](/img/cjxt/02-model.png "浏览器负责画 DOM、报事件、换子树；路由、组件树、Signal、事件处理全在服务端")

## 浏览器真的只做三件事

1. **渲染 DOM**——收到一棵序列化好的树就画出来
2. **报事件**——用户点了按钮，把那个按钮的 action ID 发回去
3. **换子树**——服务端说「替换这一块」，它就整块换掉

没有业务判断，没有数据请求，也没有本地状态。**所以这里不存在 API 层**：没有 `/api/users` 这种接口要设计，没有 JSON 要手写，没有请求失败要重试。

代价也在这里：断线等于界面停摆，也做不了「先本地改、再等服务端确认」这种交互。后面单独说。

## 最小的一个例子

一个最小页面长这样——挂一个路由，`render()` 返回一棵 UI 树：

```cangjie
@Page["/"]
class Hello <: Component {
    public func render(): IComponent {
        div(text("你好，cjxt"))
    }
}
```

状态用 `Signal`，读写就三个方法：

```cangjie
var n = Signal<Int64>(0)   // 创建

n.get()                    // 读
n.set(42)                  // 写
n.update(fn: { v => v + 1 })   // 改
```

按钮通过 `.onClick` 接一个函数，函数里改 Signal，然后返回 `PatchResult.ReRender`——框架就知道要把这个组件重渲一遍：

```cangjie
button(text("+")).onClick({ ctx =>
    n.update(fn: { v => v + 1 })
    PatchResult.ReRender
})
```

上面这三段拼起来就是一个能点的计数器。里面出现了四个概念，正好是全部核心：

| 概念 | 在这里是什么 |
| --- | --- |
| `@Page["/"]` | 路由：这个组件挂在根路径上 |
| `Component` | 组件：实现 `render()` 返回一棵 UI 树 |
| `Signal` | 响应式状态：`get` / `set` / `update` |
| `PatchResult` | 事件处理完之后怎么办：`ReRender` 表示重渲这个组件 |

`PatchResult` 有两个值：`ReRender` 和 `Patch(entries)`。前者让框架重渲组件，后者让它只改指定节点——日常写 `ReRender` 就够了。

## 跑起来

```bash
cjpm init
# 在 cjpm.toml 里加依赖后：
cjpm build
./target/release/bin/demo
```

浏览器打开 `http://localhost:8080` 就能看到。

## 前端还剩多少东西

不用 React/Vue，那浏览器里到底下载了什么？**三个文件，全部嵌进了二进制**：

| 文件 | 原始 | gzip |
| --- | ---: | ---: |
| `cangjie-ui.js`（运行时） | 68 KB | 19 KB |
| `floating-ui.js`（定位） | 22 KB | 9 KB |
| `element-plus.css`（样式） | 398 KB | 50 KB |
| **合计** | **477 KB** | **75 KB** |

这三个文件是用 `@EmbedString` 编进可执行文件的，所以**部署就是一个二进制**，没有前端产物目录、没有 nginx 配静态资源、没有 `npm run build`。

样式那 398 KB 是大头，因为它对齐 Element Plus 的视觉——组件库的 Props、Events、样式变量都按 EP 的来。如果你不用 EP 风格的组件，这部分是可以砍的。

## 首屏是怎么来的

第一次打开页面，服务端返回的 HTML 里只有个空壳 `<div id="app"></div>`，加两样东西：

- 前面那三个静态资源
- `window.__CJXT_INITIAL_TREE__`——整棵树序列化后的 JSON，直接内联在页面上

前端那两个 JS（68 KB + 22 KB）拿到这棵树，建出 DOM。所以它和传统 SSR 的差别在这儿：

| | 服务端给浏览器的 | 谁建 DOM |
| --- | --- | --- |
| 传统 SSR | 一段 HTML 标签 | 浏览器自己解析 |
| cjxt | 一棵 JSON 树 + 运行时 | 前端 JS |

好处是首屏不用等一条 WebSocket 往返；代价是**抓取方得执行 JS 才看得到内容**——这也正是它不适合做公开内容站的原因。

## 它省掉的是什么

写一个带交互的页面，前后端分离的做法通常要：

1. 定接口（路径、方法、请求体、响应体）
2. 服务端写 handler
3. 前端写请求、写 loading、写错误处理
4. 前端把数据塞进状态，再渲染

cjxt 里这四步合成了「写一个组件，改它的 Signal」。前面那些环节不是被简化了，是**不存在**。

这也是它跟 tang 的关系：tang 是 HTTP 框架（路由、中间件），cjxt 建在它上面，再往上包了一层 UI 和 WebSocket。想只要 API 服务就用 tang；要连界面一起写，才用 cjxt。

## 什么时候别用它

**强交互的产品。** 拖拽排序、实时协同编辑、丰富的本地预览——这些需要前端自己算，每次操作都等服务端往返一圈会难受。

**要求离线可用的。** 断线就停摆，这是架构决定的，不是缺陷。

**靠搜索引擎吃饭的公开站点。** 首屏虽然内联了整棵树，但那是 JSON 不是 HTML 标签，抓取方看到的仍不是语义化页面。

**已经有一套前端团队的。** 这个模型意味着界面逻辑要写在仓颉里，前端同学要么学仓颉，要么退出这块。

它适合的是：内部系统、后台、工具站——这些地方交互不复杂、用户量不大、但页面很多，省掉接口层和前端工程的收益最明显。

## 入口

- 文档站：<https://ystyle.top/cjxt>（快速开始、基础、组件库、进阶都在上面）
- 仓库：[atomgit.com/ystyle/cjxt](https://atomgit.com/ystyle/cjxt)
- 中心仓：`cjxt` 最新 1.5.2

---

这个框架有意思的部分在实现里：它**没有虚拟 DOM**，靠 Signal 记账只重渲脏组件；还有一轮安全测试修出来的五类问题。两件事各写了一篇：

- [砍掉 diffTree：服务端驱动的 UI，怎么只重渲染脏的那块](https://ystyle.top/2026/11/30/cjxt-no-virtual-dom/)
- [一轮安全测试，一个 UI 框架补了五个洞](https://ystyle.top/2026/11/30/cjxt-security-round/)

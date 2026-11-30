---
title: 把 Element Plus 搬进服务端驱动 UI：67 个组件，四样搬不动
subtitle: Props 和样式能照搬，浏览器才知道的那几件事得重做
date: 2026-11-30 12:00:00
lastmod: 2026-11-30 12:00:00
slug: cjxt-component-library
categories:
- 软件
tags:
- 仓颉
- cjxt
- 组件库
- Web
- Element Plus
---

[cjxt](https://ystyle.top/2026/11/30/cjxt-getting-started/) 的组件库比框架本身还大：`src/components/` 下 67 个文件，示例站的组件目录列了 **77 项、分 8 组**。

它没有自己发明一套设计语言，而是**照着 Element Plus 做**——Props 名字、事件、样式变量都对齐 EP。这么做的好处很直接：会 Vue 的人不用重新学一遍组件怎么用。

但「照着做」到实现层面会撞墙：**有些事只有浏览器知道，服务端推算不出来**。这篇讲哪些能照搬、哪些必须重做。

## 先看它长什么样

![组件库演示站：左侧 8 组目录，右侧示例 + 属性表](/img/cjxt/03-showcase.png "每个组件下面是示例，上面是 Props 表——kind、size、plain、round、onClick 这些名字和 Element Plus 一致")

演示站本身也是用 cjxt 写的（服务端驱动的，所以点左边目录切组件是一次 WS 往返，没有前端路由）。

八个分组：基础 13 项、表单 14 项、数据 12 项、导航 8 项、反馈 6 项、遮罩层 5 项、展示 11 项、高级 8 项。

## 能照搬的三样

**一、Props 的名字。** `kind`（EP 里叫 `type`，但 `type` 在仓颉是关键字）、`size`、`plain`、`round`、`loading`、`disabled`——读者从 Vue 过来直接能用。

**二、事件回调的形状。** EP 是 `@click`，这里是 `.onClick({ ctx => ... })`，返回 `PatchResult`。语义一样：你处理完告诉框架「要不要重渲」。

**三、样式。** 这是最省事的一环：**直接把 Element Plus 的原始 SCSS 编译成一份 CSS**，用 `@EmbedString` 嵌进二进制。所以 398 KB 的 `element-plus.css` 是 EP 原版产物，不是仿写的。按钮的圆角、间距、色调，都跟 EP 一模一样。

代价也在这一条：**398 KB 全量内嵌**，不管用不用得上。前面那篇算过，前端总共 477 KB，其中 82% 是这份样式。

## 泛型是白送的

Vue 里 `el-table` 的列配置是靠对象字面量传的，类型基本靠约定。仓颉这边可以直接用泛型：

![表格组件：斑马纹、排序、多选、展开](/img/cjxt/04-table.png "属性表里 data 收 Signal 包装的泛型列表，add 是链式——行列类型对不上，编译就过不了")

属性表里那几行值得看：

| Props | 类型 | 说明 |
| --- | --- | --- |
| `Table<T>.data` | `Signal<ArrayList<T>>` | 数据源，泛型行类型 |
| `Table<T>.add(TableColumn<T>)` | `Chain` | 加列配置，可链式 |
| `stripe / border / highlight` | `false` | 斑马纹 / 边框 / 高亮当前行 |

`ArrayList<T>` 里塞一个列类型不匹配的 `TableColumn`，**编译期就报错**。这是服务端驱动 + 静态语言凑一块才有的东西：EP 那套运行时校验，在这里前移成了类型检查。

## 搬不动的四样

碰到浏览器才知道的信息，照搬就崩了。四个具体的：

**一、滚动条尺寸。** EP 的 `el-scrollbar` 要算 thumb 的长度和位置，靠的是 `scrollHeight / clientHeight`——这两个数只有浏览器知道。cjxt 的做法是：**服务端只出结构骨架**（`__wrap > __view` + 两条 `__bar > __thumb`），尺寸和位移交给前端那 68 KB 里一个 `attachScrollbar` 去算。

**二、图片的加载态。** EP 的 `el-image` 有 `@load` / `@error`，能自己切加载中、失败。服务端**收不到这两个事件**——图片是浏览器加载的。所以 cjxt 的 `Image` 把加载/失败态**交给调用方显式驱动**，自己只做 `loading="lazy"` 和简化版预览遮罩。

**三、滑块位置。** EP 的 `el-segmented` 用 `ResizeObserver` 监听宽度算滑块。cjxt 改成**服务端几何计算**：等宽分栏下就是 `calc(100%/n)` 加 `translateX`，不需要观察者。

**四、回到顶部。** EP 的 `el-backtop` 监听滚动位置，超过阈值才显示。cjxt 的 dom command 里**没有 `scrollTo`**——所以改成原生 `<a href="#">` 锚点，让浏览器自己滚。同理 `Affix` 用 CSS `position: sticky`，不挂滚动监听。

这四条背后是同一件事：**服务端拿不到「浏览器此刻的状态」**。能改成「浏览器自己算」的就推给 CSS 或前端几行 JS，改不了的（比如图片事件）就把决策权交回给调用方。

## 表单是另一套取舍

表单组件要双向绑定。EP 用 `v-model`，cjxt 用 `Signal` + `.bind()`：

![表单组件：横排/竖排/行内三种布局，必填项带红星](/img/cjxt/05-form.png "FormItem 的 label / required / error 三个 Props，和 EP 的 el-form-item 对得上")

有个坑值得记：**输入框里的草稿文本不能存进组件的内部 Signal**。因为服务端驱动下每次按键都会触发一次重渲（或者一次 bind 往返），内部 Signal 一旦被重渲覆盖，用户正在打的字就丢了。所以 `InputTag` 这类组件的草稿文本是**从 action 的参数里现取**的，不落在组件状态上。

代价是**有一帧延迟**——还没做前端乐观更新。这点在打字快的时候能感觉出来。

## 还没做的

按 EP 文档里面向用户的 80 个组件页对照，已经做了 74 个。剩下的几类：

- `Autocomplete`、`Mention` —— 输入即建议的交互形态，场景偏窄
- `TimeSelect`、`DateTimePicker`、`TreeSelect` —— 组合件，底下的 `Select` / `DatePicker` / `TimePicker` / `Tree` 都就绪了
- EP 的 `SelectV2` / `TableV2` / `TreeV2` —— EP 是用虚拟滚动重写的；cjxt 已有自研的 `VirtualList`，**先看能不能接进现有组件，够用就不盲抄**
- `InfiniteScroll` —— EP 是指令式的 `v-infinite-scroll`，cjxt 没有 `v-` 指令体系，得重新设计

最后一条是这套东西和 Vue 生态最根本的差别：**没有指令（directive）这一层**。Vue 里很多能力是「给 DOM 挂个指令」，服务端驱动下 DOM 不在你手里，只能改成组件 Props 或者干脆推给 CSS。

## 一条经验

搬一个成熟组件库的价值，不在于「省了设计时间」，而在于**它把「一个组件该有哪些 Props」这件事替你定了**。照抄 Props 名字，等于继承了一整套已经磨合过的接口设计。

搬不动的地方反而更有意思：**每一处搬不动，都对应着「浏览器和服务端的边界在哪」**。四次撞墙，四次都逼着你想清楚「这个信息谁有」。

---

仓库：[atomgit.com/ystyle/cjxt](https://atomgit.com/ystyle/cjxt)。组件在 `src/components/`，上面三张图那个演示站在 `examples/` 里——`cd examples && cjpm build`，跑起来就能自己点。

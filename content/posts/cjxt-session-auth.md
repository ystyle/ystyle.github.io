---
title: 服务端驱动 UI 里，鉴权该写在哪
subtitle: 页面守卫、操作级校验，还有刷新时那一下「先当没登录」
date: 2026-11-30 14:00:00
lastmod: 2026-11-30 14:00:00
slug: cjxt-session-auth
categories:
- 软件
tags:
- 仓颉
- cjxt
- Web
- 鉴权
- 会话
---

前后端分离的鉴权套路大家都熟：登录拿 token，接口带 `Authorization`，中间件校验，401 就跳登录页。

服务端驱动 UI 把这些环节**全摊在服务端**，于是问题变成另一种形状：**页面怎么拦、操作怎么拦、刷新怎么恢复**，三件事分别落在不同地方。这篇按 cjxt 的三层来讲。

## 第一层：页面守卫

`@Page` 的第三个参数就是守卫：

```cangjie
@Page["/session/profile",
      "个人中心", requireLogin]
class ProfilePage <: Component {}
```

守卫的类型很朴素——**收会话上下文，返回跳转目标**：

```cangjie
public type GuardFn =
    (HashMap<String, String>)
        -> Option<String>
```

返回 `None` 就放行，返回 `Some("/session/login")` 就跳走。所以「未登录不能进个人中心」是这么写的：

```cangjie
func requireLogin(
    ct: HashMap<String, String>
): Option<String> {
    match (ct.get("uid")) {
        case Some(v) =>
            if (v == "") {
                Some("/login")
            } else {
                None
            }
        case None => Some("/login")
    }
}
```

守卫是一道**页面级**的闸门，它只回答「这个页面能不能看」。

## 第二层：操作级校验

页面能看 ≠ 什么都能干。有人能进管理后台，不代表他能删用户。

这一层**必须写在服务端 handler 里**，而界面上的「藏按钮」只算体验：

![个人中心：按角色裁剪的操作按钮，底下是服务端返回的操作反馈](/img/cjxt/07-profile.png "「用户管理（仅 admin）」对 viewer 不渲染；但真正拦住它的是 handler 里的角色判断")

示例站故意放了一个细节：**「模拟越权调用」按钮对所有角色都可见**，点下去直接调「用户管理」那个 action。它是用来证明一件事的——

> **UI 隐藏按钮不算安全。** 真正的拦截在服务端 handler 里。

代码上就是一行：

```cangjie
func allowAtLeast(
    ctx: ActionContext, need: String
): Bool {
    let mine = roleRank(sessionRole(ctx))
    mine >= roleRank(need)
}
```

每个敏感 action 进来先过这一句，不满足就返回拒绝。前端的按钮藏没藏，跟这条判断无关。

这也解释了为什么服务端驱动在安全上是**有优势**的：界面是服务端生成的，你没法像改前端 JS 那样绕过去改按钮可见性——但反过来也别依赖可见性，因为 action 是能直接调的。

## 第三层：令牌校验

登录成功后会往会话上下文里写一堆东西，外加一个令牌：

```cangjie
func loginAs(ctx: ActionContext,
             u: DemoUser) {
    for ((k, v) in demoContext(u)) {
        ctx.setContext(k, v)
    }
    ctx.setContext("token",
        "demo:${u.username}")
}
```

**框架会自动把 token 同步给前端 `localStorage`**——这是它唯一碰前端存储的地方。刷新页面时，浏览器带着这个令牌重连，框架调你注册的校验钩子：

```cangjie
App().auth({ t => validateDemoToken(t) })
```

钩子收令牌、返回上下文：验签、查库、确认用户存在且启用，都是它的事。示例里为了简单，令牌格式就是 `demo:<用户名>`。

登出就是把上下文清空：

```cangjie
for (k in ["uid", "username",
          "role", "isAdmin",
          "token"]) {
    ctx.setContext(k, "")
}
```

token 一清，框架会通知前端删掉 `localStorage` 里的那份。

切账号就是这两步的组合：**先清空，再写新的**。示例站的「切换账号」按钮没做别的，就是把上下文清掉再登录一遍。中间那一刻渲染出来的是未登录态，所以切换时界面会先闪一下访客样子，再变成新用户——和刷新时闪的是同一个原因。

## 刷新时那一下「先当没登录」

这是整套设计里最不优雅、但也最值得讲的地方。

![登录页：表单提交走一次 WS 往返，没有前端请求](/img/cjxt/06-login.png "登录不调接口——表单 action 直接把上下文写进会话，然后 route.push")

**刷新受保护页面时，会先闪一下未登录的样子。**

原因在时序上：浏览器发 HTTP 请求拿首屏，而令牌在 `localStorage` 里——**HTTP 阶段服务端根本没有凭据**。所以首屏只能按「未登录」渲染。等 WebSocket 连上、令牌校验通过，框架再按新上下文就地重渲一次。

示例站把这个过程直接写在页面上：

> 刷新页面时 HTTP 阶段没有凭据，先渲染登录页占位，WS 带上令牌校验通过后由框架重新渲染本页。

**能不能避免？** 能，把令牌放进 cookie，HTTP 阶段就带着了。但那样要重新处理 CSRF，而且 token 落在 cookie 里之后，之前安全篇里那个「会话接管」的坑就在门口等着了。所以这里选的是「闪一下，但令牌不自动随请求发出去」。

## 一个容易写错的点

读会话状态**必须在 `render()` 里读**，不要在 `onMount` 里存一份快照。

因为上下文是会变的：登录、切账号、登出之后，渲染期读到的应该是新值。存快照的写法一开始能跑，切账号时就会看到「界面还停在上一个用户」。示例代码的注释里专门标了这一条，说明它被踩过。

## 三层的分工

| 层 | 管什么 | 写在哪 |
| --- | --- | --- |
| 页面守卫 | 这个页面能不能看 | `@Page` 第三个参数 |
| 操作级校验 | 这个动作能不能做 | 每个敏感 handler 的第一句 |
| 令牌校验 | 刷新后怎么认回这个人 | `App.auth` 注册的钩子 |

三条加起来才完整。少任何一条都有洞：没守卫等于页面裸奔；没操作级校验等于藏了按钮但 action 能直调；没令牌校验等于刷新即掉登录。

---

仓库：[atomgit.com/ystyle/cjxt](https://atomgit.com/ystyle/cjxt)。上面那些代码在 `examples/src/session.cj`，三个账号（admin / editor / viewer）密码都是 `123456`，`cd examples && cjpm build` 跑起来就能自己试越权。

---
title: 一个即插即用、便携的AI网关：NinoPort
published: 2026-12-09
description: NinoClaw虽然支持调用API，但既不纯净也不灵活，于是就写了个子集：NinoPort。
tags: [子集, 网关, API]
category: 技术与科学
draft: false
---

<style>
    .lnk{
        background: var(--license-block-bg);
        margin: 0.5rem 0px;
        padding: 1.1rem 1.5rem;
        border-radius: var(--radius-large);
        transition-property: all;
        transition-timing-function: cubic-bezier(.4,0,.2,1);
        transition-duration: .15s;
        cursor: pointer;
    }
    .lnk:hover{
        background-color: var(--btn-regular-bg-hover);
    }
    .lnk:active{
        scale: .98;
        background-color: var(--btn-regular-bg-active);
    }
    .hide{
        background-color: black;
        color: black;
    }
    .hide:hover{
        color: white;
    }
</style>

那个时候GPT-6 Astra刚出来便惊艳众人，很多人称之为“与神对话”。

而我肯定是要凑这个热闹的，只可惜到现在了条件也不好[^1]，于是只能用中转站解解馋，恰好中转站也没有在线体验，只能接入API。

我看了四周， [Nino](https://pinpe.top/posts/nino/) 和 [NinoClaw](https://pinpe.top/posts/ninoclaw/) 都是有特殊优化的专项AI，而且API切换也很麻烦，虽然市面上有很多类似的解决方法，但是我觉得自己写一个反而更加省事。

取名为NinoPort，我选择了“网关”这个意象：也许并不是真正意义上的网关，但确实是一座连接着人类与API的桥。

作为Nino和NinoClaw的子集，虽然功能的广度变窄了（只专注于API和基础对话），但是深度变深了，兼容性和标准度都变得更强。

## ⚙️ 技术选型与架构设计

自从在NinoClaw写出了**一坨屎**的架构和代码后，我真的不得不谨慎。

架构和技术栈选择了前两作融合的设计：技术栈选用与Nino一致的Python Flask+jQuery，但架构选用NinoClaw的main+lib，这样兼具了Nino的GUI和NinoClaw的扩展性，而且因为Flask的路由视图和模板代码，不会出现NinoClaw那样界面与功能过耦合的情况。

而哲学方面，与NinoClaw和Nino都不同，NinoPort定位为“小工具、基础设施”，具体一点就是功能上与“Gnome小工具”“Windows附件”差不多，不节外生枝，而且尽可能减少使用门槛，同时优化用户体验，让AI初学者和需要临时应急的工程师都可以安心地、便利地使用。

在代码实现方面，前端和外围（官网/流水线）由仙狐来编写（第一次与Agent共事的项目），而我负责后端之类的核心，我已经尽力用最优雅的架构和写法了。

## ✨ 功能与效果展示

刚弹出pywebview窗口，就可以直接看到你的实例，一个实例就是不同的API配置，相互隔离：

![](images/index/image.png)

点击其中一个实例即可进入相应会话，你可以发送纯文本消息、复制回复和撤回某一轮消息：

![](images/index/image-1.png)

你可以导出或清空上下文，而且可以在任何实例导入任何上下文：

![](images/index/image-2.png)

你可以创建和修改实例，支持三个API类型，而且提供的参数设置足够基础对话，同时可以在不创建/修改实例时测试API可用性：

![](images/index/image-3.png)

![](images/index/image-4.png)

深色模式也是支持的：

![](images/index/image-5.png)

## 安装

你可以在官网上获取更多信息，按照页面或README做即可，这里就不赘述了：

<div class="lnk" onclick="window.open('https://pinpe.github.io/ninoport/', '_blank');">
    <div class="gc-titlebar" style="display: flex;align-items: center;justify-content: space-between;margin-bottom: .5rem;color: var(--tw-prose-headings);font-size: 1.25rem;font-weight: 500;">NonoPort官网
</div>
    <div>一个实例，就是一个对话入口
</div>
</div>

[^1]: 我没有国外的支付渠道，之前在同学的帮助下在淘宝买了Gemini Plus，结果登录时就触发风控，导致帐号报废，钱打水漂。
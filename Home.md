# Welcome to the EasyMockMaster wiki!
### EasyMockMaster
方便大家可以在app上使用大搜车的[easymock](https://github.com/easy-mock/easy-mock/blob/dev/README.zh-CN.md)，提供部分接口mock，以及真实数据录制功能
## 背景

在前端和移动端的开发中，造数据一直是一个非常苦恼的事情，麻烦后端也并不是一个长久之计，为了解决这个问题，在开源环境下产生了大量的mock平台，支持利用moc.js语法随机生成各种mock数据
然而，对于移动端来说，使用这些平台天然有一些弊端要解决：

1. url的动态切换，每次运行中利用mock的网络请求要和真实网络请求得能无缝切换，否则就必须得手动将mock地址的URL改回真实的URL
2. 部分接口的mock依赖真实的数据接口，即进入这个界面进行调试，必须先把前面的接口全部mock掉
##  EasyMockMaster解决了什么问题？
1. 实质的ui界面，操控url动态切换；方便用户可以在真实url和虚假url之间无缝衔接
2. 支持将真实的数据记录下来，重新更新回已有的接口

## Required

1. 项目中使用了OKHttp做为网络请求框架
2. 想尝试使用[easymock](https://github.com/easy-mock/easy-mock/blob/dev/README.zh-CN.md)作为mock工具
3. 最好后端的接口文档为swagger，否则使用EasyMock维护接口不是很友好

## app示例效果

![singlemock](./images/singlemock.gif)


# 一、angular介绍
  ## 1、angular简介
  ## 2、angular 1.x 与 angular 2.x、angular 4.x的区别
  ## 3、angular 与 vue 、react 对比区别
# 二、angular 4.x 环境搭建
  ## 1、一些基本概念
  ### **1）node.js**
  Node.js 就是运行在服务端的 JavaScript。它是一个基于Chrome JavaScript 运行时建立的一个平台。Node.js是一个事件驱动I/O服务端JavaScript环境，基于Google的V8引擎，V8引擎执行Javascript的速度非常快，性能非常好。
  查看是否安装成功node，可以使用命令`$ node -v`
  ### **2）npm、cnpm**
  * npm是随同NodeJS一起安装的包管理工具，能解决NodeJS代码部署上的很多问题。允许用户从NPM服务器下载别人编写的第三方包到本地使用。查看是否安装成功npm可以使用命令`$ npm -v`
  * cnpm是国内服务器（淘宝镜像），安装组件是比较快，可以解决一些被禁npm国外组件。cnpm需要在安装完成npm的基础上安装，安装指令 `$ npm install -g cnpm --registry=https://registry.npm.taobao.org`
  * **npm常用指令**
  * 安装模块 `$ npm install <Module Name>`
  * 查看本地所有模块 `$ npm list` (查看全局模块应带参数 -g，查看指定模块信息 `$ npn list <Module Name>`)
  * 卸载模块 `$ npm uninstall <Module Name>`
  * 更新模块 `$ npm update <Module Name>`
  * 创建初始化一个模块 `$ npm init`
  ### **3）angular-cli**
  ## 2、环境搭建过程
  ## 3、开始angular项目创建
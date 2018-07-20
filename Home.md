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
  * package.json是位于模块的目录下，用于定义包的属性的（`name:包名`;`homepage:包的关网`;`dependencies:包的依赖`;`main:包的主入口文件,require('moduleName')就会加载这个文件，默认值为模块根目录下面的index.js`;`repository:git或svn`）
  * **npm常用指令**
  * 安装模块 `$ npm install <Module Name>` (全局安装加 -g)
  * 安装指定版本模块 `$ npm install <Module Name>@2.2.1`
  * 查看指定模块的所有可安装版本 `$ npm view <Module Name> versions`
  * 查看本地所有模块 `$ npm list` (查看全局模块应带参数 -g，查看指定模块信息 `$ npn list <Module Name>`)
  * 卸载模块 `$ npm uninstall <Module Name>`
  * 更新模块 `$ npm update <Module Name>`
  * 创建初始化一个模块 `$ npm init`
  ### **3）angular-cli**
  *angular CLI是一个命令行接口(Command Line Interface)，angular开发的脚手架，用于实现angular自动化开发工作流程；用于打包项目(默认集成了webpack打包工具)；用于创建angular应用程序 `$ npm install -g @angular/cli` (版本查看 `$ ng -v`)
  ### **4）TypeScript**
  * TypeScript 是 JavaScript 的超集，扩展了 JavaScript 的语法，TypeScript这门语言是由微软和谷歌这两大公司在背后支持
  * TS是ES6规范，是未来js的趋势，但，还有一些浏览器不支持，所在用TS开发的web应用后，需要编译成JS(compiler是就干这个的编译器)
  * TS安装(即compiler编译器的安装)指令 `$ npm install -g typescript` (实际上npm上安装的TS就是node的一个模块，该模块用于把TS代码转为js代码而已)
  * TS编译成js,指令 `$ tsc <fileName.ts>`
  ## 2、开发工具安装及环境搭建过程（Win下安装）
  ### 1）angular-cli搭建angular项目
  1. 安装vs code
   下载地址:[vs code download](https://code.visualstudio.com/docs?start=true)
  2. 安装node.js(npm集成在node中，自动安装) 
   下载地址:[node.js donwload](https://nodejs.org/zh-cn/)
  3. 安装cnpm 
   ```
   $ npm install -g cnpm --registry=https://registry.npm.taobao.org
   ```
  4. 安装TypeScript
   ```
   $ npm install -g typescript
   ```
   (查看ts的编译器compiler版本 `$ tsc -v`)
  5. 安装Angular CLI (webpack默认集成在cli中)
   ```
   $ npm install -g @angular/cli
   ```
   (angular cli是否安装成功 `$ ng -v`)
  6.创建angular项目
  ```
  $ ng new project-name
  ```
  7.运行站点(默认localhost:4200)
  ```
  $ cd project-name
  $ ng server
  ``` 
  (修改服务器运行地址及端口号 `$ ng server --ng server --host 0.0.0.0 --port 4201`)
  ### 2）git下搭建angular项目
  1. 安装git(查看git安装情况 `$ git version`)
  下载地址:[git download](https://git-scm.com/downloads)
  2. 安装node.js(自动安装npm)
  3. 安装cnpm
  4. 安装typescript
  5. Git中克隆quickstart项目
  ```
  $ git clone https://github.com/angular/quickstart <ng4-quickstart>
  ```
  6. 安装项目所需要的依赖
  ```
  $ cd ./ng4-quickstart
  $ npm i
  ```
  7. 验证项目环境是否搭建成功
  ```
  $ npm start
  ```
# 三、angular-CLI的常用辅助开发指令基本
  ## 1、常用命令
  * `ng generate class my-new-class`: 新建 class
  * `ng generate component my-new-component`: 新建组件
  * `ng generate directive my-new-directive:` 新建指令
  * `ng generate enum my-new-enum`: 新建枚举
  * `ng generate module my-new-module`: 新建模块
  * `ng generate pipe my-new-pipe`: 新建管道
  * `ng generate service my-new-service`: 新建服务
  ## 2、命令使用示例
  ### 1）创建一个新类
  ```
  $ ng generate class myTestClass
  ```
  该命令执行后，将在`src/app`目录下创建`my-test-class.ts`文件，该文件导出一个名为`MyTestClass`的空类，该文件代码如下
  ```
  export class MyTestClass {
  }
  ```
  ### 2）创建组件（创建一个选择器为`app-my-test-component`的组件）
  ```
  $ ng generate componet myTestComponent
  ```
  该命令执行后，将在`src/app`目录下创建一个`my-test-component`的目录，该目录包含：
   * CSS样式
   * HTML模板文件
   * TypeScript文件
   * Spec文件，包含组件相关的测试用例
  同时，`MyTestComponentComponent`组件会被自动添加到最近的模块 `@NgModule` 装饰器的 `declarations`属性中
  ### 3) 创建模块
  ```
  $ ng generate module prosel
  ```
  该命令执行后，将在`src/app`目录下创建一个`prosel` 的目录，该目录下，`prosel.module.ts` 文件被创建。文件内容如下：
  ```
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
  imports: [
    CommonModule
  ],
  declarations: []
})
export class ProselModule { }
  ```
  注意，新增的模块默认不会被app引用，如需要在其它模块中导入新增的模块，可以该模块的`@NgModule` 的 `imports` 属性中，设定新增的模块，如下：
```
import { AdminModule } from './admin/admin.module';

@NgModule({
  // ...
  imports: [
    AdminModule
  ]
})
export class AppModule { }
```

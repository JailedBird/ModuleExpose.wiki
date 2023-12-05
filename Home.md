# [ModuleExpose](https://github.com/JailedBird/ModuleExpose)

文档目录：

- [1、模块暴露](https://github.com/JailedBird/ModuleExpose/wiki/1%E3%80%81%E6%A8%A1%E5%9D%97%E6%9A%B4%E9%9C%B2)
- [2、接入方式](https://github.com/JailedBird/ModuleExpose/wiki/2%E3%80%81%E6%8E%A5%E5%85%A5%E6%96%B9%E5%BC%8F)
- [3、依赖注入](https://github.com/JailedBird/ModuleExpose/wiki/3%E3%80%81%E4%BE%9D%E8%B5%96%E6%B3%A8%E5%85%A5)
- [4、性能测试](https://github.com/JailedBird/ModuleExpose/wiki/4%E3%80%81%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95)



**简介**

项目地址：https://github.com/JailedBird/ModuleExpose

Android模块化必须要解决的问题是 *如何实现模块间通信* ？而模块之间通信往往需要获取相同的实体类和接口，造成部分涉及模块通信的接口和实体类被迫下沉到基础模块，导致 基础模块代码膨胀、模块代码分散和不便维护等问题；



ModuleExpose方案使用模块暴露&依赖注入框架Hilt的方式，实现模块间通信：

- 使用模块暴露（模块api化）解决基础模块下沉问题
- 使用依赖注入框架Hilt实现基于接口的模块解耦方案

示例图：

![image-20231205111636714](https://zhaojunchen-1259455842.cos.ap-nanjing.myqcloud.com//imgimage-20231205111636714.png)


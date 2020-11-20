## 简介

Cloud OJ 是一个微服务架构的 Online Judge 系统，基于 Spring Cloud、Vue.js。

- 支持 Docker 一键部署
- 扩展灵活，可以增加判题节点，只要连接到注册中心就行

## 语言支持

Language        | Compiler/Interpreter/Version
----------------|-------------------------------
C               | gcc
C++             | g++ std=14
Java            | OpenJDK 1.8
Python          | 3.5
Bash            |
C#              | Mono
JavaScript      | Node v14
Kotlin          | 1.4.10

## 判题方式

本项目没有直接使用 `ptrace` 和 `seccomp` 来限制系统调用，而是构建一个包含各种语言运行环境的 Docker 镜像，
将测试数据和用户的代码挂载到容器进行编译和判题，以此达到沙盒的效果。
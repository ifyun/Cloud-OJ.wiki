## 简介

Cloud OJ 是一个微服务架构的 Online Judge 系统，基于 Spring Cloud、Docker、Vue.js。

- 支持 Docker 一键部署
- 支持扩展判题节点（需要使用 NFS 存储测试数据）
- 使用 Markdown 编辑题目
- 支持代码高亮
- 支持自定义 Logo 和网站名称

### 预览

![Preview](./assets/preview.png)

### 语言支持

## 支持语言

Language        | Compiler/Interpreter  | Version
----------------|-----------------------|---------------------------
C               | gcc                   | std=c11
C++             | g++                   | std=c++17
Java            | OpenJDK               | 1.8
Python          | -                     | 3.5
Bash            | -                     | -
C#              | Mono                  | 4.6.2 (C# 5.0)
JavaScript      | Node                  | LTS
Kotlin          | -                     | 1.4.10
Go              | -                     | 1.15.7

## 判题方式

本项目没有直接使用 `ptrace` 和 `seccomp` 来限制系统调用，而是构建一个包含各种语言运行环境的 Docker 镜像，将测试数据和用户的代码挂载到容器进行编译和判题，以此达到沙盒的效果。
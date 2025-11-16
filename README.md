Muduo-ClusterChat

高性能集群聊天服务器和客户端源码，基于 Muduo 实现，可在 Nginx TCP 负载均衡环境中运行。
High-performance clustered chat server and client implemented with Muduo, designed to run under Nginx TCP load balancing.
引入 Cuckoo Filter 作为高性能过滤结构，实现在线用户状态 O(1) 查询，同时加速敏感词预判，降低对数据库或复杂字符串匹配的依赖，显著提升消息处理性能；
目录 / Table of Contents

项目简介 / Project Overview

特性 / Features

部署环境 / Deployment

安装与编译 / Installation

快速开始 / Quick Start

架构设计 / Architecture

客户端使用示例 / Client Example

贡献 / Contributing

许可证 / License

项目简介 / Project Overview

Muduo-ClusterChat 是一个高性能、高并发的聊天系统，支持集群部署，可以配合 Nginx TCP 负载均衡实现多节点分发，保证用户消息高可用和低延迟。
Muduo 提供了高效的事件驱动和网络通信能力，使得服务器能承载大量并发连接，同时客户端源码提供简单易用的 API 进行消息发送和接收。

特性 / Features

高性能 / High Performance：基于 Muduo 网络库，实现低延迟和高吞吐量的 TCP 连接

集群支持 / Cluster Support：多服务器节点部署，支持 Nginx TCP 负载均衡

在线用户管理 / User Management：支持用户登录、登出、状态查询

聊天功能 / Chat Features：私聊、群聊、消息广播

模块化设计 / Modular Design：服务器核心、消息路由、客户端 SDK 模块化，可扩展

易于部署 / Easy Deployment：兼容 Nginx TCP 负载均衡，支持多节点水平扩展

部署环境 / Deployment

服务器 OS / Server OS：Linux（Ubuntu / CentOS 等）

网络库 / Network Library：Muduo

负载均衡 / Load Balancer：Nginx TCP 模块

编译工具 / Build Tools：CMake、g++ (>= 8.0)

依赖 / Dependencies：

protobuf（可选，用于消息序列化）

pthread、libevent（Muduo 内置）

安装与编译 / Installation
# 克隆仓库
git clone https://github.com/yourusername/Muduo-ClusterChat.git
cd Muduo-ClusterChat

# 创建编译目录
mkdir build && cd build
cmake ..
make -j


编译后会生成 server 和 client 可执行文件。

快速开始 / Quick Start
启动服务器 / Start Server
# 启动单节点
./server --port 5000

# 多节点可用 Nginx TCP 负载均衡
./server --port 5001
./server --port 5002

配置 Nginx TCP 负载均衡示例
stream {
    upstream chat_backend {
        server 127.0.0.1:5000;
        server 127.0.0.1:5001;
        server 127.0.0.1:5002;
    }

    server {
        listen 6000;
        proxy_pass chat_backend;
    }
}


客户端只需要连接 Nginx 负载均衡端口 6000 即可。

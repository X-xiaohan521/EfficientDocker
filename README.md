# 高效 Docker
> 🚀 本仓库为 “高效 Docker” 系列教程的资料仓库，供大家下载、交流。

## 🎬 B 站视频地址
[【高效 Docker】01 - Docker 设计理念 - Docker 解决的问题、与虚拟机的区别、用途和局限性](https://www.bilibili.com/video/BV124e661EQ2/)

[【高效 Docker】02 - Docker 安装与配置 - client, daemon 与 registry、Engine 与 Desktop、配置镜像源](https://www.bilibili.com/video/BV1Y7aT6dEzm/)

[【高效 Docker】03 - Docker 四件套 - 深入详解 container, volume, image, network](https://www.bilibili.com/video/BV1QwaQ6yELA/)

[【高效 Docker】04 - Docker Compose - compose.yml, portainer stack, gitea astrbot 部署](https://www.bilibili.com/video/BV1hoJm6MEvG/)

[【高效 Docker】05 - Image 镜像 - A Part - 镜像结构、image layer、构建镜像、Dockerfile 详解](https://www.bilibili.com/video/BV1QFxc6pEDs/)

[【高效 Docker】06 - Docker IO: Volume & Network - Volume 详解，命名卷、挂载卷、临时卷](https://www.bilibili.com/video/BV1Y3mfzdEBQ/)

---

## 📂 文件结构描述

```c
/EfficientDocker
├── docs
│   └── command-helper.md   // 教程中需要的命令
├── scripts
│   └── install-docker.sh  // Docker 安装脚本
├── examples
│   ├── astrbot-and-ollama  // astrbot 与 ollama 示例
│   │   └── compose.yml
│   ├── deploy-gitea        // gitea 示例
│   │   └── compose.yml
│   └── hello-web                 // hello-web 示例
│       ├── Dockerfile            // 一段构建 Dockerfile
│       ├── Two-Stages-Dockerfile // 二段构建 Dockerfile
│       ├── hello-web-amd64       // x86_64 架构二进制
│       ├── hello-web-arm64       // arm64 架构二进制
│       └── hello-web.go          // 源码
├── LICENSE
└── README.md
```

---

## ☕ Support Me

如果你喜欢我的教程，可以在 [爱发电](https://ifdian.net/a/unimilk) 上支持我捏，将会有额外资料福利哦~ 你们的支持是我坚持创作的最大动力。

---

## 鸣谢
### The Docker Book
> —— by James Turnbull

一本深入讲解 Docker 使用方法的书，给我制作教程提供了很好的参考。

---

## 📌 结语
### 感谢观看本系列教程！如果你觉得教程帮到了你，可以顺手 Star ⭐ 这个 GitHub 项目，或在视频评论区留言反馈哦~你们的支持是我更新最大的动力

> 如果你对项目有任何疑问，或者有建议和意见，欢迎在 discussions 面板发起讨论、提出 issue 或 创建 PR。

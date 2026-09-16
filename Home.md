# Cloacina

用 Rust 编写的 Linux 清理工具。一个 `cloacina -a` 启用全部清理范围；容器和镜像分别选择 **全部删除 / 逐个确认 / 跳过**。

提供 x86_64、ARM64 静态 musl 二进制，目标机器无需安装 Rust 或 Python。容器清理使用机器上已有的 Podman / Docker，系统清理按需调用 dnf5 / apt-get / journalctl。

## 快速开始

从 [最新 Release](https://github.com/omeyang/Cloacina/releases/latest) 下载对应架构的二进制，按 [[安装与升级]] 校验后放入 `PATH`。

```sh
cloacina -an                 # 预览全部清理项，不修改数据
cloacina -a                  # 完整清理；容器和镜像仍需交互选择
cloacina --containers        # 只处理容器和镜像
```

文件清理按清单直接执行，包含 Bash 配置和 `.venvs`。换机器时先预览，需要保留的路径可用 `--keep` 指定；`~/.cache/gitstatus` 始终保留。详见 [[清理范围与保留规则]]。

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [[安装与升级]] | 下载、校验、安装、升级和跨机器使用 |
| [[使用指南]] | 常用命令、完整参数、保留路径和退出码 |
| [[清理范围与保留规则]] | 家目录、缓存、AI 会话、临时文件、系统日志及保留规则 |
| [[容器与镜像]] | 全部/逐个交互、镜像标签与依赖、本机引擎选择 |
| [[开发与发布]] | 构建、测试、GitHub Actions 和 Wiki 维护 |

## 名字来源

**Cloacina** 是与排水、净化相关的古罗马女神，守护罗马的 Cloaca Maxima。借用这一典故，为 Linux 清走积存的文件、缓存和容器资源。[典故来源：Platner & Ashby《古罗马地形辞典》](https://penelope.uchicago.edu/Thayer/E/Gazetteer/Places/Europe/Italy/Lazio/Roma/Rome/_Texts/PLATOP%2A/Sacrum_Cloacinae.html)

项目名为 **Cloacina**，命令为 `cloacina`；前身为 `cleanup`，从 v0.2.0 起使用新命令。采用 [MIT 许可证](https://github.com/omeyang/Cloacina/blob/main/LICENSE)。

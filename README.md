# Dagger Engine for Lazycat Platform

## 项目简介

Dagger 是一个由图形化管道驱动的现代 DevOps 平台，本项目将社区版 Dagger Engine 的部署配置移植到 Lazycat 平台，帮助团队在 Lazycat 上快速获得可复用、可扩展的构建与交付能力。借助 Lazycat 的一键部署能力，您无需繁琐的 Docker 手动操作即可启用 Dagger，专注于编排自动化流程。

## 主要功能

- ⚙️ **图形化执行管道**：以 DAG 模型描述构建、测试、交付等步骤，实现可观测且可组合的流水线
- 🚀 **跨语言 SDK 支持**：通过 Go、TypeScript、Python 等 SDK 编排 DevOps 工作流
- 🧠 **内置缓存与工件管理**：Engine 维护分布式缓存及工件，显著缩短重复任务耗时
- 🌐 **远程执行与多平台并行**：统一封装 Docker/OCI 容器操作，灵活调度多平台任务
- 🔐 **安全隔离**：以最小权限运行构建任务，并支持自定义 Runner 配置
- 🐾 **Lazycat 优化体验**：打包的配置与脚本已经针对 Lazycat 平台完成适配，可直接发布

## 致谢

- **Dagger 官方团队**：提供强大的 Engine 与 SDK，持续推动“软件交付即代码”理念
- **开源贡献者**：所有提交补丁、改进文档与示例的社区成员
- **Lazycat 平台**：提供云端一键部署与生命周期管理能力，让企业更轻松地托管 Dagger

## 版权说明

- 本仓库中的打包与配置文件使用 [MIT License](LICENSE)
- Dagger 软件本身遵循 [Apache 2.0 License](https://github.com/dagger/dagger/blob/main/LICENSE)

## 相关链接

- Dagger 官方网站：https://dagger.io
- Dagger 源代码仓库：https://github.com/dagger/dagger
- Dagger 文档与指南：https://docs.dagger.io
- Lazycat 平台文档：https://lazycat.app/docs

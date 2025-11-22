# Dagger 快速入门

5 分钟快速上手 Dagger!

## 什么是 Dagger？

Dagger 是一个可编程的 CI/CD 引擎，让你可以用代码（Go、Python、TypeScript）定义构建流水线。

**核心优势：**
- 🔄 在本地和 CI 环境运行完全相同的流水线
- 🐋 基于容器，确保环境一致性
- 🚀 内置缓存，加速构建过程
- 🔌 无缝集成到现有的 CI/CD 系统

## 工作原理

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│  你的代码    │  ────>  │  Dagger Engine   │  ────>  │  构建结果    │
│  (Go/Py/TS) │         │  (远程运行)       │         │  (镜像/文件) │
└─────────────┘         └──────────────────┘         └─────────────┘
      ↓                          ↑
   本地 CLI            通过 TCP 连接到远程 Engine
```

平台已经为你部署好了 Dagger Engine，你只需要：
1. 在本地安装 CLI
2. 配置连接到远程 Engine
3. 编写流水线代码
4. 执行！

## 第 1 步: 安装 Dagger CLI

```bash
# macOS
curl -L https://dl.dagger.io/dagger/install.sh | sh
sudo mv bin/dagger /usr/local/bin/

# 或使用 Homebrew
brew install dagger/tap/dagger

# Linux
curl -fsSL https://dl.dagger.io/dagger/install.sh | BIN_DIR=$HOME/.local/bin sh

# 验证安装
dagger version
```

## 第 2 步: 连接到远程 Engine

配置环境变量，让本地 CLI 连接到平台部署的 Engine：

```bash
# 设置连接地址（替换为你的应用域名）
export _EXPERIMENTAL_DAGGER_RUNNER_HOST=tcp://<你的应用域名>:6060

# 建议添加到 shell 配置文件
echo 'export _EXPERIMENTAL_DAGGER_RUNNER_HOST=tcp://<你的应用域名>:6060' >> ~/.zshrc
# 或 ~/.bashrc
```

**验证连接：**
```bash
dagger version
# 应该能看到 Engine 的版本信息
```

## 第 3 步: 创建第一个项目

### 3.1 初始化项目

```bash
# 创建项目目录
mkdir my-dagger-project
cd my-dagger-project

# 初始化 Dagger 模块（选择你熟悉的语言）
dagger init --name=hello --sdk=go          # Go
# dagger init --name=hello --sdk=python    # Python
# dagger init --name=hello --sdk=typescript # TypeScript
```

### 3.2 查看生成的结构

```bash
tree
# .
# ├── dagger/
# │   ├── main.go      # 你的流水线代码
# │   └── ...
# └── dagger.json      # Dagger 配置文件
```

## 第 4 步: 编写流水线函数

编辑 `dagger/main.go`，添加一些实用函数：

```go
package main

import (
    "context"
)

type Hello struct{}

// ContainerEcho 在容器中执行 echo 命令
func (m *Hello) ContainerEcho(
    ctx context.Context,
    // 要输出的字符串
    stringArg string,
) (string, error) {
    return dag.Container().
        From("alpine:latest").
        WithExec([]string{"echo", stringArg}).
        Stdout(ctx)
}

// BuildGoApp 构建 Go 应用程序
func (m *Hello) BuildGoApp(
    ctx context.Context,
    // Go 项目源码目录
    source *Directory,
) *Container {
    return dag.Container().
        From("golang:1.21-alpine").
        WithDirectory("/src", source).
        WithWorkdir("/src").
        WithExec([]string{"go", "build", "-o", "app", "."})
}

// TestGoProject 运行 Go 项目测试
func (m *Hello) TestGoProject(
    ctx context.Context,
    // Go 项目源码目录
    source *Directory,
) (string, error) {
    return dag.Container().
        From("golang:1.21-alpine").
        WithDirectory("/src", source).
        WithWorkdir("/src").
        WithExec([]string{"go", "test", "-v", "./..."}).
        Stdout(ctx)
}
```

## 第 5 步: 运行流水线

### 5.1 查看可用函数

```bash
dagger functions
# Name                Type       Description
# container-echo      Function   在容器中执行 echo 命令
# build-go-app        Function   构建 Go 应用程序
# test-go-project     Function   运行 Go 项目测试
```

### 5.2 执行简单命令

```bash
# 运行 echo 命令
dagger call container-echo --string-arg="Hello from Dagger"

# 注意：返回的是 Container 对象，要获取输出需要加 stdout
dagger call container-echo --string-arg="Hello Dagger" stdout
```

### 5.3 构建实际项目

```bash
# 创建一个简单的 Go 项目
mkdir test-app
cd test-app

cat > main.go << 'EOF'
package main

import "fmt"

func main() {
    fmt.Println("Hello from Dagger!")
}
EOF

cat > main_test.go << 'EOF'
package main

import "testing"

func TestExample(t *testing.T) {
    if 1+1 != 2 {
        t.Error("Math is broken!")
    }
}
EOF

go mod init example.com/test-app

# 回到 dagger 项目目录
cd ..

# 运行测试
dagger call test-go-project --source=./test-app

# 构建应用
dagger call build-go-app --source=./test-app
```

## 理解 Dagger 的链式调用

Dagger 使用链式 API，每个函数返回一个对象，你可以继续调用该对象的方法：

```bash
# 基础调用：返回 Container 对象
dagger call container-echo --string-arg="test"
# 输出: Container@xxh3:xxxxx

# 链式调用：获取容器的标准输出
dagger call container-echo --string-arg="test" stdout
# 输出: test

# 更复杂的链式调用
dagger call build-go-app --source=./test-app \
    file --path=/src/app \
    export --path=./my-app

# 上面的命令：构建应用 -> 获取二进制文件 -> 导出到本地
```

## 常用命令速查

```bash
# 查看所有函数
dagger functions

# 查看函数帮助
dagger call <function-name> --help

# 查看函数返回对象的可用方法
dagger call <function-name> <args> --help

# 查看版本
dagger version

# 开启详细日志
dagger call <function> --debug
```

## 实用示例

### 示例 1: 在容器中运行任意命令

```bash
dagger call container-echo --string-arg="test" \
    with-exec --args="apk,add,curl" \
    with-exec --args="curl,-V" \
    stdout
```

### 示例 2: 构建并导出 Go 应用

```go
// 在 dagger/main.go 中添加
func (m *Hello) ExportApp(
    ctx context.Context,
    source *Directory,
    outputPath string,
) (string, error) {
    binary := m.BuildGoApp(ctx, source).File("/src/app")
    _, err := binary.Export(ctx, outputPath)
    if err != nil {
        return "", err
    }
    return "App exported to " + outputPath, nil
}
```

```bash
# 使用
dagger call export-app --source=./test-app --output-path=./my-app
```

### 示例 3: 多阶段构建 Docker 镜像

```go
func (m *Hello) BuildDockerImage(
    ctx context.Context,
    source *Directory,
) *Container {
    // 构建阶段
    binary := m.BuildGoApp(ctx, source).File("/src/app")

    // 运行阶段：最小化镜像
    return dag.Container().
        From("alpine:latest").
        WithFile("/app", binary).
        WithEntrypoint([]string{"/app"})
}
```

```bash
# 构建镜像
dagger call build-docker-image --source=./test-app

# 导出镜像
dagger call build-docker-image --source=./test-app \
    export --path=./image.tar
```

## 下一步

**学习更多：**
- 📖 阅读 [GUIDE.md](./GUIDE.md) 了解完整使用指南
- 🌐 访问 [Dagger 官方文档](https://docs.dagger.io/)
- 📚 查看 [示例项目](https://github.com/dagger/dagger/tree/main/docs/current_docs/cookbook)

**集成到 CI/CD：**
- GitHub Actions
- GitLab CI
- Jenkins
- 任何支持容器的 CI 系统

**提示：** 由于 Engine 运行在远程，所有容器操作都在远程执行，本地只需要 CLI 即可！

## 故障排除

### 连接失败

```bash
# 检查网络连接
nc -zv <你的应用域名> 6060

# 确认环境变量设置
echo $_EXPERIMENTAL_DAGGER_RUNNER_HOST
```

### 初始化很慢

第一次运行会下载必要的镜像，这是正常的。后续运行会利用缓存，速度会快很多。

### 查看详细日志

```bash
dagger call <function> --debug
```

## 需要帮助？

- 官方文档: https://docs.dagger.io/
- GitHub Issues: https://github.com/dagger/dagger/issues
- Discord 社区: https://discord.gg/dagger-io

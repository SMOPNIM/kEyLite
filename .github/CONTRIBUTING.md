# 贡献指南

感谢你有兴趣为 kEyLite 做贡献！

## 开发环境

- **操作系统**：Windows 10 或更高版本
- **SDK**：[.NET 9.0 SDK](https://dotnet.microsoft.com/zh-cn/download/dotnet/9.0)
- **IDE**：Visual Studio 2022 或 JetBrains Rider（推荐）

## 如何贡献

### 报告 Bug

1. 在 [Issues](https://github.com/Solaris-Startorch-Academy/kEyLite/issues) 中搜索是否已有相同问题
2. 如果没有，新建 Issue，包含：
   - 清晰的标题和描述
   - 复现步骤
   - 期望行为与实际行为
   - 环境信息（Windows 版本、.NET 版本等）
   - 截图（如适用）

### 提交功能建议

在 Issues 中新建，标题以 `[Feature]` 开头，描述你希望的功能和使用场景。

### 提交代码

1. Fork 本仓库
2. 从 `main` 创建你的分支：`git checkout -b feature/你的功能名` 或 `fix/你的修复名`
3. 编写代码并确保能编译通过：`dotnet build`
4. 提交变更，遵循[约定式提交](https://www.conventionalcommits.org/zh-hans/)格式：

   ```
   <类型>: <描述>

   [可选正文]

   [可选脚注]
   ```

   **类型**：
   | 类型 | 说明 |
   |------|------|
   | `feat` | 新功能 |
   | `fix` | 修复 Bug |
   | `chore` | 构建、工具、文档等维护性工作 |
   | `refactor` | 重构（不改变外部行为） |
   | `docs` | 仅文档变更 |
   | `style` | 代码格式（不影响逻辑） |
   | `perf` | 性能优化 |
   | `test` | 添加或修改测试 |

   **示例**：
   - `feat: 支持 SHA256 算法的 TOTP 密钥`
   - `fix: 修正 otpauth URI 中 %2B 解码错误`
   - `chore: 添加 .gitignore 并清理构建产物`

5. 推送到你的 Fork：`git push origin 你的分支名`
6. 在 GitHub 上创建 Pull Request 到 `Solaris-Startorch-Academy/kEyLite` 的 `main` 分支

## 代码规范

- 遵循项目现有的代码风格（命名、缩进、花括号位置等）
- 使用中文编写注释和文档（与项目保持一致）
- 不要在代码中硬编码密钥、密码等敏感信息
- 确保 `obj/` 和 `bin/` 目录不被提交（已在 `.gitignore` 中配置）

## Pull Request 要求

- 标题简洁明了，说明改了什么
- 描述中说明改动内容、原因和测试方式
- 一次 PR 只做一件事，不要混合多个不相关的改动
- 确保 `dotnet build` 无错误

## 许可证

提交的所有代码将按 GPL-3.0 许可证授权。

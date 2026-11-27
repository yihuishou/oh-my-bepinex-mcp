# IL2CPP 插件构建指南（中文）

> 本文根据 `plugins/README.IL2CPP.md` 翻译整理。对应插件为 `BepInExMCP.IL2CPP/`，面向 **BepInEx 6 / Unity IL2CPP** 桥接，提供与 Mono 插件相同的 HTTP API。由于加载器和类型系统不同，它是一个独立的二进制文件。

本项目固定使用：

- **BepInEx Unity IL2CPP `6.0.0-be.785`**
- **.NET 6**

## 构建前提

与 Mono 插件不同，本项目**不能仅靠 NuGet 还原完成构建**。MSBuild 需要一个已经安装 BepInEx 6 IL2CPP、并且至少启动过一次的游戏，用于生成互操作程序集。

需要准备以下内容：

| 项目 | 位置或说明 |
|------|-----------|
| 游戏根目录 | 例如 Steam 的 `...\common\YourGame` |
| `GameAssembly.dll` | 位于游戏根目录 |
| `BepInEx/interop/` | 游戏首次运行后生成，其中应包含 `assembly-hash.txt` |

**不需要**把游戏的 `Assembly-CSharp.dll`（或等价的程序集）添加到本仓库。相关类型会在运行时从该游戏的 interop 中解析。

## 构建步骤

1. 将 [BepInEx 6 Unity IL2CPP](https://github.com/BepInEx/BepInEx) 安装到游戏根目录。选择与 `win-x64` 及所用 BepInEx 构建匹配的压缩包，最好使用 `6.0.0-be.785`。

2. 启动游戏一次，直到 `BepInEx/interop/assembly-hash.txt` 生成，并确认日志看起来正常。

3. 在 `plugins/` 目录下执行 PowerShell 命令：

   ```powershell
   .\Build-Il2Cpp.ps1 -GameDir "D:\path\to\game" -Configuration Release -Deploy
   ```

   其中 `-GameDir` 指向游戏根目录。该脚本会把 `BepInEx/interop` 传给构建过程；使用 `-Deploy` 时，还会把插件及其 Roslyn 依赖复制到游戏的：

   ```text
   BepInEx/plugins/BepInExMCP.IL2CPP/
   ```

## 不使用构建脚本时

也可以直接调用 `dotnet build`：

```powershell
dotnet build .\BepInExMCP.IL2CPP\BepInExMCP.IL2CPP.csproj -c Release `
  -p:Il2CppInteropDir="D:\path\to\game\BepInEx\interop"
```

注意：这种方式**不会自动部署**，需要手动把构建产物放到游戏的 `BepInEx/plugins/BepInExMCP.IL2CPP/` 目录。

## 安装后使用

启动已加载该插件的游戏，然后按照仓库根目录文档运行 MCP 服务，例如 `mcp/ModdersHelperApp.py`。

桥接地址默认为：

```text
http://localhost:8141/mcp
```

## IL2CPP 专属注意事项

- 动态补丁仅支持 **`prefix` / `postfix`**；不支持 transpiler/finalizer——它们在 IL2CPP 下并不等同于 Mono 中的语义。
- 被裁剪（stripped）、混淆的方法以及特殊的原生签名会给出明确错误；不要期待所有 Mono 工作流都能直接套用。
- 监听地址默认为 localhost；不要在不信任的网络环境中绑定 `*`。

## 简要总结

生成 IL2CPP 插件的核心流程是：**先在游戏根目录安装 BepInEx 6 IL2CPP，启动游戏生成 `BepInEx/interop`，再从 `plugins/` 运行 `Build-Il2Cpp.ps1` 并指定游戏目录进行构建与部署。**

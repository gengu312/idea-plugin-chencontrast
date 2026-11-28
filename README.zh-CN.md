# idea-plugin-chencontrast

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/Docs-English-64748B?style=flat-square" alt="English" /></a>
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2563EB?style=flat-square" alt="简体中文" /></a>
</p>

IntelliJ IDEA 中英文对照辅助插件源码。

## 技术栈与目标平台

- **构建脚本**：Gradle Kotlin DSL（`build.gradle.kts`）
- **语言与编译目标**：Kotlin `1.9.25`，目标字节码版本 Java `17`
- **IntelliJ 构建插件**：`org.jetbrains.intellij` `1.17.4`
- **目标 IDE**：IntelliJ IDEA Community `2024.1.7`（`IC`）
- **源码目录**：`src/`

## 构建与运行

启动带插件的沙盒 IDE 进行本地调试：

```bash
./gradlew runIde
```

打包构建插件分发包：

```bash
./gradlew buildPlugin
```

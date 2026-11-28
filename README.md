# idea-plugin-chencontrast

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/Docs-English-2563EB?style=flat-square" alt="English" /></a>
  <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-64748B?style=flat-square" alt="简体中文" /></a>
</p>

Source code for an IntelliJ IDEA Chinese-English contrast assistant plugin.

## Tech Stack & Target Platform

- **Build System**: Gradle Kotlin DSL (`build.gradle.kts`)
- **Language & Toolchain**: Kotlin `1.9.25`, targeting Java `17`
- **IntelliJ Gradle Plugin**: `org.jetbrains.intellij` `1.17.4`
- **Target IDE**: IntelliJ IDEA Community `2024.1.7` (`IC`)
- **Source Directory**: `src/`

## Build & Run

Launch a sandboxed IntelliJ IDEA instance with the plugin loaded:

```bash
./gradlew runIde
```

Build the distributable plugin package:

```bash
./gradlew buildPlugin
```

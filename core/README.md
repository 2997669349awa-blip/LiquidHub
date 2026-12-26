# core 目录状态说明

本目录是一次未完成的多平台（Kotlin Multiplatform）迁移实验，目标是让 provider 层脱离 Android 依赖，供 desktop 与 cli 复用。

当前状态：

- 未在 `settings.gradle.kts` 中 `include(":core")`，不参与任何构建，也不产生任何产物。
- 实际参与构建并被 `app` 依赖的 provider 实现仍在 `ai` 模块。
- 本目录代码停留在迁移中途，与 `ai` 模块不同步，存在已知缺口：
  - `ProviderManager` 尚未注册 ChatGPT 与 Grok，而 `getProviderByType` 已包含这两个分支。
  - `ProviderSetting` 把可组合描述与模型编辑方法下沉到子类，签名与 `ai` 模块不一致。
  - 上游新增的配额查询、凭据托管等能力尚未移植。
- 2026-12-26 同步上游 3.4.1 时，仅清理了上一次合并遗留的冲突标记，使文本恢复可读，未对功能做任何补全，也未验证可编译。

若要继续这条迁移路线，应以 `ai` 模块为基准重新对齐，再接入 `settings.gradle.kts` 并补齐测试。在此之前，修改 provider 行为请改 `ai` 模块，不要改这里。

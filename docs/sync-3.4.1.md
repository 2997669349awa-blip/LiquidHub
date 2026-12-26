# 上游同步记录：RikkaHub 3.4.1

日期：2026-12-26

## 同步范围

- 同步前基准：上游 `496c6311`（3.3.4 之后），本地 123 个二创提交。
- 同步目标：上游 `d1398671`（3.4.1），共 55 个提交。
- 合并提交：`683d277a chore: sync upstream RikkaHub 3.4.1`。
- 回退分支：`backup/pre-sync-3.3.4`，指向同步前的 master。

上游本次主要变化：

- 工作区：文件页新建文件夹与多选导入，proot 升级到 5.1.107.105，修复 /tmp 缺少粘滞位。
- 聊天：新增 IM 模式首页、对话地图左滑开关、思考链文本样式、导出图片跟随聊天字体字号、用量详情改为底部 Sheet。
- 搜索：新增 Kimi 搜索服务，修复大段 Custom JS 编辑卡死。
- 网络：新增强制 HTTP/1.1 选项，OpenRouter 余额核实 429 自动重试。
- 悬浮窗：上游改用自研 OverlayWindow，替换 FloatingX。
- 数据库：报损坏时不再直接删除库文件，FTS 索引损坏只重建索引；修复落单代理字符导致会话打不开。
- 其它：S3 备份自定义路径、安全模式报错可复制、TalkBack 英文标签本地化、发布版不再把对话写进 logcat。

## 冲突处理

| 文件 | 处理 |
|---|---|
| README.md | 保留本地 LiquidHub 介绍，不采用上游赞助商版本 |
| gradle/libs.versions.toml | Kotlin 升到 2.5.0、haze 升到 2.2.0；保留本地 barcodeScanning、cameraCore、jlatexmath、composeMultiplatform、floatingx、shizuku |
| app/build.gradle.kts | versionCode 203，versionName 继续读取 version.txt |
| ChatMessageTools.kt | 保留本地只显示工具名的行为，同时接入上游 alwaysShowContent，审批、拒绝、图片输出直接展开 |
| WorkspaceDetailPage.kt | showSaveTemplateDialog 与 showCreateFolderDialog 并存 |
| WorkspaceDetailVM.kt | 两个 import 都保留 |
| RootfsPatcher.kt | 保留本地 MAX_DNS_SERVERS = 4，接入上游 TEMP_DIR_MODE 粘滞位修复 |

其余 33 个双方改动的文件由 Git 自动合并。

## 合并后额外修复

- 恢复被合并误删的 `app/.../ui/components/ui/FloatingWindow.kt`，并在 app 模块补回 floatingx 三个依赖，否则该文件引用的 `com.petterp.floatingx` 无法解析。
- 去除 app 模块重复依赖：quickjs、media3 exoplayer、media3 ui。
- 清理 core 目录三个文件中上一次合并遗留的冲突标记（ProviderManager、ProviderSetting、ClaudeProvider），并新增 core/README.md 说明该目录未接入构建。

## emoji 清理（Rd.md 规则 1）

- 界面文案：语言列表国旗、问候语手势、供应商名称与描述中的符号、系统提示词入口的编辑符号、连接测试勾号改为文字。
- 关于页：移除表情喷发彩蛋，保留 logo 形变与音效；应用名改用 app_name 资源。
- 调试页：头像示例改用 Avatar.Dummy。
- 文档与脚本：README、web-ui、tools/i18n、CI 发布说明、desktop 关闭按钮、permission 说明文档。
- 测试与注释：emoji 字面量改为 Unicode 转义，保持原有测试语义不变。

边界说明：`app/src/main/assets/emoji/categories.with.modifiers.min.json` 是助手头像的用户自选数据，属于用户内容而非应用自带文案，本次保留。若要彻底移除 emoji 头像能力，需要改 Avatar 数据模型并迁移已有数据，需单独确认。

## 已知问题与限制

- FloatingX 与上游自研 OverlayWindow 当前并存：本地悬浮窗实现仍走 FloatingX，上游聊天悬浮窗走自研实现。编译可用，但是否出现重复悬浮窗需要实机确认。
- core、desktop、cli 等目录未接入 settings.gradle.kts，不参与构建，功能完整性未验证。
- 合并后的 IM 模式首页、对话地图、工作区新功能与本地二创交互未逐屏人工复核。
- 本次验证以编译与打包为准，未做真机运行验证。

## 本机构建命令

```bash
python3 tools/ensure-google-services.py app/google-services.json
./gradlew assembleGithubDebug --no-daemon --no-parallel --max-workers=1 \
  -Dorg.gradle.jvmargs="-Xmx2048m -Dfile.encoding=UTF-8" \
  -Pkotlin.compiler.execution.strategy=in-process
```

低内存机器（4 GB 以下）建议保持单 worker 与 in-process Kotlin 编译，否则容易在 DEX 合并阶段被系统终止。

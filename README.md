# Trudido 中文版 · 折叠屏优化

> [!IMPORTANT]
> **协作者和 AI 请先读完本节，再分析或修改代码。** 当前版本为 **V0.8（+34）**，输入法弹出时仍有卡顿，已登记、暂缓处理。**根目录 `lib/` 不是最终中文版源码**，请先按下方步骤还原。下方英文 README 是上游介绍，不代表本分支的构建方式或进度。

## 开发交接｜先读这里

基于 [Trudido](https://github.com/dominikmuellr/trudido) 1.3.5 的 Android Flutter 中文分支。目标是让折叠屏展开后更适合查看和编辑待办、日程；外屏保持单栏。优先保证数据可靠、操作简洁，避免无关重构。

**已核对的 V0.8 基线**：[503d7ea](https://github.com/caisagiri/trudido-zh/commit/503d7ea93638a50f2e877b5d31055dd6aac9f512) · [构建流程](.github/workflows/build.yml) · [最新增量](v08.patch) · [Actions 记录](https://github.com/caisagiri/trudido-zh/actions)。接手时先比对当前 main 与最近一次成功构建；文档提交不一定触发出包。

### 进度与已确认的设计

| 版本 | 已落地的内容 |
| --- | --- |
| V0.3 | 简体中文及 Android 中文分支基础配置。 |
| V0.4～0.4.1 | 展开首页四象限：待办、近期日程、最近笔记、快捷分类。支持点击标题或空白创建、紧凑列表和内部滚动，底部导航缩短居中。 |
| V0.5～0.5.1 | 展开第二页左 45% 月历和快捷视图、右 55% 当日安排。首页保留今天的日程至本地换日，即使已经结束。修复待办及日程编辑保存、选项弹窗溢出。 |
| V0.6～0.6.1 | 合入月历蓝绿标记：蓝为日程、绿为有日期的未完成待办。展开待办编辑器左侧备注/分类/标签，右侧快捷属性；精修卡片和分段选择器。 |
| V0.7 | 展开日程编辑器左侧编辑、右侧月历及已有安排。保留跨天、重复及草稿。以最终修复版 [b299baa](https://github.com/caisagiri/trudido-zh/commit/b299baa02f3a8da34cde3dbd982a66598bf87e1a) 为准。 |
| V0.8 | 待办和日程编辑器共用键盘避让：固定卡片外框和顶部保存区，只调整栏内可滚动区域，保持光标可见。已实机体验，流畅度未完全达标。 |

### 未解决问题及路线图

- **IME-01｜暂缓，不算已解决。** 展开时，待办、日程输入法升起瞬间仍有卡顿，弹出后基本正常。尚无真机帧数据证明根因。不要默认是月历重建、键盘本身或 Debug 模式，也不要用固定延迟或遮住输入框来绕过。
- **恢复排查时**：在 Actions 手动运行 `Trudido ZH 0.8`，勾选 `profile_compare`，取同一轮的 `Trudido-ZH-07-Profile` 与 `Trudido-ZH-08-Profile`。同一测试机、输入法、刷新率、数据下分别测首次/重复唤起、标题/底部备注、收起和切换焦点。记录 Flutter UI、Raster 慢帧和最长帧耗时，区分转场、布局及系统输入法，再决定改动。模拟键盘高度测试不能代替真机测量。
- **V0.9（计划，未实施）**：评估 Release 体积、ARM64 资源精简、固定签名及升级迁移路径。先确认数据备份和恢复；签名密钥只通过受控密钥管理保管，不进仓库、补丁或日志。
- **V1.0（计划）**：验收覆盖安装、数据完整性、提醒/系统日历、深浅色和折叠切换，复核遗留性能问题后再决定发布。路线图不是自动开工授权。

### 接手和提交步骤

1. **先还原，再阅读实现。** 获取完整 Git 历史，按 [build.yml](.github/workflows/build.yml) 的固定提交、目录层级和校验步骤还原。V0.8 的流程从已发布历史版本恢复 V0.5.1，再依次合入 [月历标记](v051-calendar-markers.patch) → [V0.6](v06.patch) → [V0.6.1](v061.patch) → [V0.7](v07.patch) → [V0.8](v08.patch)。这是逻辑顺序，**不是在 main 根目录直接逐个打补丁**。保留各阶段元数据更新，勿重复汉化或绕过 SHA-256 校验。
2. **定位源码。** 以下为还原后的相对路径：`lib/screens/task_editor_screen.dart`（待办）、`lib/screens/event_editor_screen.dart` 和 `lib/screens/expanded_event_editor.dart`（日程）、`lib/widgets/editor_ime_viewport.dart`（键盘避让）、`lib/providers/app_providers.dart`（数据加载）。只改本次明确范围，保留已有筛选、保存、提醒、外屏及包名 `com.trudido.app.zhcn03`。
3. **本地编写，云端编译。** 在还原好的工程上生成独立增量补丁，包含新增文件。新版本将补丁放仓库根目录，同次提交更新唯一工作流 `.github/workflows/build.yml` 的固定基线、哈希、触发路径、版本号、测试及产物名。不要再创建第二份自动构建工作流。优先提 PR，写明基线、范围、验证和未测项。
4. **验证。** V0.8 使用 Flutter 3.44.9、JDK 17，普通构建为 fdroid ARM64 Debug，产物 `Trudido-ZH-08`。按工作流运行分析和发布测试，不删断言。重点保留 `test/v051_editor_persistence_test.dart` 的真实 Hive 重开及写失败保护、`test/v08_editor_ime_test.dart` 的键盘避让回归。此前本地分批发布测试 52 项通过；全量另有已在 V0.7 复现的 `Current folder` 旧英文断言失败，不应写成全量通过。
5. **实机交接。** 验证新建、编辑、重开不丢失不重复；检查折叠切换、深浅色、底部输入及保存。先备份，跨构建临时签名不保证相同，签名冲突不要直接卸载。每次交付同步更新本节，分别写清已实现、已构建、已实测、遗留问题。勿提交含真实个人数据的截图或日志。

---

## 上游项目说明 · Upstream README

以下保留原项目介绍和来源。中文版开发请以本页顶部交接和本仓库工作流为准。

<p align="center">
  <img src="assets/icon/2.png" alt="App Icon" width="200" height="200">
</p>

<h1 align="center">Simple tasks. Secure notes. Made in Europe.</h1>

<p align="center">
  <a href="https://github.com/dominikmuellr/trudido/commits/main">
    <img src="https://img.shields.io/github/last-commit/dominikmuellr/trudido?style=for-the-badge&color=green" alt="Last Commit"></a>
  <a href="https://github.com/dominikmuellr/trudido/stargazers">
    <img src="https://img.shields.io/github/stars/dominikmuellr/trudido?style=for-the-badge&color=yellow" alt="Stars"></a>
  <a href="https://github.com/dominikmuellr/trudido/issues">
    <img src="https://img.shields.io/github/issues/dominikmuellr/trudido?style=for-the-badge&color=red" alt="Open Issues"></a>
  <a href="https://github.com/dominikmuellr/trudido/releases">
    <img src="https://img.shields.io/github/downloads/dominikmuellr/trudido/total?style=for-the-badge&color=blueviolet&label=Downloads" alt="Downloads"></a>
  <a href="https://github.com/dominikmuellr/trudido/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/dominikmuellr/trudido?style=for-the-badge&color=blue" alt="License"></a>
</p>


<p align="center">
  <table align="center" border="0">
    <tr>
      <td align="center" style="vertical-align: middle;">
        <a href="https://f-droid.org/packages/com.trudido.app/">
          <img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" alt="Get it on F-Droid" height="75">
        </a>
      </td>
      <td align="center" style="vertical-align: middle;">
        <a href="https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://add/https://github.com/dominikmuellr/trudido">
          <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="55">
        </a>
      </td>
<td align="center" style="vertical-align: middle;">
      <a href="https://play.google.com/store/apps/details?id=com.trudido.app">
        <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80">
      </a>
    </td>
    </tr>
  </table>
</p>

<p align="center">
  <strong>Love Trudido? Support its development</strong><br><br>
  <a href="https://ko-fi.com/dominikmuellr">
    <img src="https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white" height="35" alt="Ko-fi"></a>
  &nbsp;
  <a href="https://liberapay.com/dominikmuellr/donate">
    <img src="https://img.shields.io/liberapay/patrons/dominikmuellr.svg?style=for-the-badge&color=yellow&logo=liberapay" height="35" alt="Liberapay"></a>
</p>

## Official Sources
The links above are the only trusted sources of Trudido. Any other websites or listings are not affiliated with me or this project.

## 📍 Table of Contents
- [📋 Task Management](#-task-management)
- [📝 Notes](#-notes)
- [🔐 Vault (Encrypted Notes)](#-vault-encrypted-notes)
- [🗂️ Folder Templates](#️-folder-templates)
- [💾 Backup & Data Ownership](#-backup--data-ownership)
- [📅 Calendar Sync](#-calendar-sync)
- [🎨 Design & Customization](#-design--customization)
- [🔒 Privacy](#-privacy)
- [📸 Screenshots](#-screenshots)
- [🧩 License](#-license)
- [💬 Contributing](#-contributing)


## 📋 Task Management
- Smart task creation: title, notes, due date & time, and priority
- Organize tasks into folders (with colors/icons)
- Recurring tasks: daily/weekly/monthly + custom patterns (e.g. every 2 weeks, specific weekdays) with optional end date
- Multi-day tasks (start date → due date)
- Reminders with multiple reminder times (native Android scheduling)
- Multiple views: list + calendar (month / 2 weeks / week / day)
- Advanced filtering, sorting, and search
- Quick actions: swipe actions, multi-select, and batch operations
- Progress insights: completion stats + streak tracking
  
## 📝 Notes
- Markdown notes with live preview + formatting helpers
- Rich-text editor (WYSIWYG) with support for media (images / audio / video)
- Pin important notes, move notes between folders, and manage note collections
- Export notes (e.g. PDF / Markdown)

## 🔐 Vault (Encrypted Notes)
- Lock note folders as an AES-256 encrypted Vault
- Secure access with password/PIN and optional biometric unlock
- Vault content stays local and encrypted on-device
  
## 🗂️ Folder Templates
- Built-in templates to instantly create task folders with pre-filled workflows
- Create your own templates (or generate one from an existing folder)
- Template suggestions when creating a new folder
  
## 💾 Backup & Data Ownership
- Export/import full app data (JSON)
- Export everything to a single PDF (tasks + notes)
- Import/export notes as Markdown
- Automatic backups on a schedule (Android) + restore from auto backups
  
## 📅 Calendar Sync
- Optional sync with your device calendars (import and/or export)
- Calendar diagnostics and per-calendar selection
  
## 🎨 Design & Customization
- Material 3 interface
- Dynamic color (Material You, Android 12+)
- Light/Dark modes + custom accent themes
- Compact density + high-contrast option
- UI preferences like swipe behavior, FAB position, and layout tweaks

## 🔒 Privacy
- 100% offline by default — your data stays on your device
- No tracking, ads, or analytics
- Full control over your data with import/export and backups
- Lock the whole app with PIN and optional biometric unlock

### Your tasks and notes stay with you.

## 📸 Screenshots

<div align="center">
  <img src="assets/imagefiles/1.png" width="200">
  <img src="assets/imagefiles/2.png" width="200">
  <img src="assets/imagefiles/3.png" width="200">
  <img src="assets/imagefiles/4.png" width="200">
  <br>
  <img src="assets/imagefiles/5.png" width="200">
  <img src="assets/imagefiles/6.png" width="200">
 
</div>

## 🧩 License
Licensed under the **GNU General Public License v3.0 (GPL-3.0)**.  
You are free to use, modify, and distribute this software under the same license.  
See the [LICENSE](LICENSE) file for details.


## 💬 Contributing
Pull requests are welcome.  
For major changes, please open an issue first to discuss what you’d like to modify.



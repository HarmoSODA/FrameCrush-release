**简体中文** · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

# 心动帧 FrameCrush

**在手机上整理饭拍、收藏喜欢的瞬间，跟着视频练舞。**

心动帧是一款 Android 本地视频播放器。一段演唱会视频可以同时放进团体、场次和成员分类。想重看一个眼神，点「心动一刻」就能跳回那一秒。想练副歌的八拍，可以把动作设成循环，隔天接着练。

**Android 8.0 及以上** · 中文界面 · 支持离线播放

[查看发布版本](https://github.com/HarmoSODA/FrameCrush-release/releases) · [反馈问题](https://github.com/HarmoSODA/FrameCrush-release/issues) · [HyperVideo](https://github.com/HarmoSODA/HyperVideo-release)

<p align="center">
  <img src="assets/frame.jpg" width="30%" alt="心动帧首页的轮播封面、分类入口与悬浮底栏">
  &nbsp;
  <img src="assets/shelf.jpg" width="30%" alt="片库中按团体整理的视频和新建分类入口">
  &nbsp;
  <img src="assets/moments.jpg" width="30%" alt="心动一刻中的缩略图、时间点与备注">
</p>

## v2.2.011 操作指南

截图使用演示视频。点首页或片库右上角的 **＋** 导入，点悬浮底栏右侧的放大镜搜索。片库里左右切换分类时，选中的标签会自动移入视野。

[查看更新说明](release-notes/v2.2.011.md)

## 获取应用

请在 [Releases](https://github.com/HarmoSODA/FrameCrush-release/releases) 选择带有 APK 的版本，在 **Assets** 下载并打开 `.apk` 文件。如果列表中还没有安装包，说明暂未公开下载。仓库的 **Download ZIP** 只包含文档和图片。

在「设置 → 关于 → 手动查看新版本」中，可通过外部应用打开 GitHub。心动帧不会自行联网检查、下载或安装更新。

## 第一次使用

1. **添加视频。** 首次打开可选「暂不导入」，再点首页右上角的 **＋**，选择「导入单个或多个视频」或「导入本地文件夹」。也可以选「导入全部相册视频」，由系统授权决定可读取的范围。
2. **找到刚导入的视频。** 打开「片库 → 相册与本地文件夹」，切换「相册与导入」或「本地文件夹」，点视频开始播放。
3. **建立分类。** 长按视频卡片，点「加入分类」，新建或勾选分类后点「保存」。例如，同一段饭拍可以同时归到「团体」「线下场」「成员直拍」和「扒舞」，无需复制原视频。

长按分类封面可以改名或更换封面。「批量改名」只修改心动帧内显示的标题，手机里的原文件名保持不变。

## 收藏和重看「心动一刻」

- 播放时轻点画面，点顶部的星光图标 **「收藏心动一刻」**。应用会保存当前时间点和画面缩略图。
- 在首页「心动一刻」点缩略图，回到原视频对应位置。长按卡片可以编辑备注、保存高清壁纸、定位所属视频或删除这条标记。
- 如果提示「这一刻已收藏」，说明同一视频中前后 **1.5 秒以内**已有标记。想再存一张，请把播放位置移到相距超过 1.5 秒的地方。

## 用 A–B 循环练舞

1. 点播放器顶部的齿轮，打开「播放设置 → 扒舞模式」。画面切换为 **0.5 倍速和左右镜像**，可按一帧或 0.1 秒前后微调。
2. 在动作开始时点 **A-B** 设起点，再在结束时点同一按钮设终点。比如在 00:12 和 00:20 各点一次，就会循环播放这 8 秒。区间至少为 1 秒。
3. 想下次继续练，保留区间并返回首页。有可恢复的区间时，点「继续扒舞」即可回到起点。
4. 循环中再点 **A-B** 可清除已保存的区间。「退出扒舞」会恢复进入前的速度和镜像设置。

## 本地数据与常见问题

- **视频怎么打不开了？** 请确认原文件仍在，且心动帧仍有读取权限。文件夹失去授权时，点「重新授权」并选回原文件夹。心动一刻只保存标记和缩略图，不备份整段视频。
- **壁纸存在哪儿？** Android 10 及以上默认保存到 `Pictures/FrameCrush`。Android 8 和 9 通过系统文件选择器指定位置。
- **换手机后记录会同步吗？** 分类、备注、播放进度和练习区间保存在本机，不提供云同步。清除应用数据会移除这些记录。
- **和 HyperVideo 有什么关系？** 两款应用共用播放引擎，可同时安装。HyperVideo 面向日常本地播放，心动帧增加了饭拍分类、时间点收藏和练舞工具。两个应用分别管理授权与记录。

## 从源码构建

此公开仓库用于发布说明和使用指南，**不包含应用源码**。以下步骤适用于已取得完整源码的开发者。

1. 在 Android Studio 打开包含 `settings.gradle.kts` 和 Gradle Wrapper 的工程根目录。保留 `:framecrush`、`:core` 和 `:shared-ui` 等模块。
2. 安装 Android SDK Platform 37.2，配置 SDK 路径。工程使用 Gradle Wrapper 9.6.0，Gradle 守护进程指定 JDK 25。首次同步需要联网下载未缓存的依赖。
3. 在工程根目录执行下列命令。第一条生成调试包，第二条运行单元测试与 Android Lint。

**Windows PowerShell**

```powershell
.\gradlew.bat :framecrush:assembleDebug
.\gradlew.bat :framecrush:testDebugUnitTest :framecrush:lintDebug
```

**macOS / Linux**

```sh
sh ./gradlew :framecrush:assembleDebug
sh ./gradlew :framecrush:testDebugUnitTest :framecrush:lintDebug
```

生成的 APK 位于 `framecrush/build/outputs/apk/debug/framecrush-debug.apk`，调试版应用 ID 为 `com.nswer.framecrush.debug`。如需安装到已授权并开启 USB 调试的设备，可将构建任务换成 `:framecrush:installDebug`。

## 反馈与延伸阅读

请在 [Issues](https://github.com/HarmoSODA/FrameCrush-release/issues) 附上应用版本、机型、Android 版本、复现步骤及预期和实际结果。可从「设置 → 关于 → 导出运行日志」获取日志，公开前请检查并隐去个人信息。

想了解「心动一刻」为什么把相距 1.5 秒的标记算作重复，可以阅读 [Vibe Coding 开发笔记 · 两次点击，算一次收藏吗？](CASE-STUDY.md)。

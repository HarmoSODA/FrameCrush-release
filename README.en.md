[简体中文](README.md) · **English** · [한국어](README.ko.md) · [日本語](README.ja.md)

# FrameCrush · 心动帧

**Organize your fancams, bookmark a favorite moment, and practice choreography on your phone.**

FrameCrush is a local video player for Android. File a concert clip under both the show and the performer, tap a thumbnail to replay a favorite expression, or loop eight counts of a chorus and pick up where you left off tomorrow.

**Android 8.0 or later** · Offline playback · The app interface is in Simplified Chinese. Chinese labels in this guide match the controls on screen.

[Releases](https://github.com/HarmoSODA/FrameCrush-release/releases) · [Report an issue](https://github.com/HarmoSODA/FrameCrush-release/issues) · [HyperVideo](https://github.com/HarmoSODA/HyperVideo-release)

<p align="center">
  <img src="assets/frame.jpg" width="30%" alt="FrameCrush home with the spotlight carousel and floating navigation">
  &nbsp;
  <img src="assets/shelf.jpg" width="30%" alt="Library showing group albums and the new category button">
  &nbsp;
  <img src="assets/moments.jpg" width="30%" alt="Saved moments with timestamps and notes">
</p>

## Using v2.2.011

The screenshots use demo clips. Tap **＋** at the top right of Home or Library to import videos. Tap the magnifying glass beside the floating navigation bar to search. Swipe between Library categories and the selected tab scrolls into view.

[Release notes in Chinese](release-notes/v2.2.011.md)

## Get the app

Open [Releases](https://github.com/HarmoSODA/FrameCrush-release/releases) and look for an `.apk` under **Assets**. Download it and open it on your Android device. If no APK is listed, a public build is not yet available. **Download ZIP** contains only documentation and images.

To check for updates, choose **设置 → 关于 → 手动查看新版本**. This opens GitHub in an external app. FrameCrush does not check for, download or install updates itself.

## Add and organize videos

1. **Choose what to import.** On first launch, tap **暂不导入** (Skip for now). Tap **＋** at the top right of the home screen to choose one or more videos (**导入单个或多个视频**) or a folder (**导入本地文件夹**). You can also select **导入全部相册视频** to browse all videos Android lets the app access.
2. **Find a clip.** Go to **片库 → 相册与本地文件夹** (Library → Gallery and local folders). Choose **相册与导入** (Gallery and imports) or **本地文件夹** (Local folders), then tap a video to play it.
3. **Add categories.** Press and hold a video card, tap **加入分类**, create or select categories, then tap **保存** (Save). You can file the same video under Group (团体), Live event (线下场), Member fancam (成员直拍), and Dance practice (扒舞) without making extra copies.

Press and hold a category cover to rename it or change its image. Batch rename (批量改名) changes the titles shown in FrameCrush and leaves the original filenames intact.

## Bookmark a moment

- Tap the video to show the controls. Tap the **sparkle icon** at the top (收藏心动一刻) to save the current timestamp and a thumbnail.
- On the home screen, tap a thumbnail under **心动一刻** (Moments) to jump back to that point. Press and hold the card to edit a note, save a wallpaper, locate the original video, or delete the bookmark.
- **这一刻已收藏** means a bookmark already exists within **1.5 seconds** of this position in the same video. Move more than 1.5 seconds away from the existing bookmark to save another.

## Practice with an A–B loop

1. Tap the gear at the top of the player, then turn on **扒舞模式** (Dance practice). Playback switches to **0.5× speed with horizontal mirroring**. Step forward or back by one frame or 0.1 seconds.
2. Tap **A-B** at the start of a move and tap the same control at the end. Try 00:12 and 00:20 for an eight-second loop. The minimum interval is one second.
3. To practice again later, leave the loop set and return home. Tap **继续扒舞** (Resume practice) when the card appears to start again at A.
4. Tap **A-B** again during a loop to clear the saved interval. **退出扒舞** (Exit practice) restores your previous speed and mirroring settings.

## Local data and troubleshooting

- **A video won’t open.** Check that the original file is still available and that FrameCrush has permission to read it. For a folder, tap **重新授权** and select the original folder again. Bookmarks store timestamps and thumbnails, so you still need the video to play it.
- **Where are wallpapers saved?** On Android 10 and later, look in `Pictures/FrameCrush`. On Android 8 and 9, choose a destination in the system file picker.
- **Do my records sync?** Categories, notes, playback progress, and loops stay on this device. There is no cloud sync. Clearing app data removes these records.
- **How does it relate to HyperVideo?** Both apps use the same playback engine and can be installed side by side. HyperVideo is a general local player. FrameCrush adds fancam categories, moment bookmarks, and dance tools. Each app maintains its own permissions and records.

## Build from source

This public repository contains documentation and release information. **The application source is private.** These steps require access to the complete source project.

1. Open the project root containing `settings.gradle.kts` and the Gradle Wrapper in Android Studio. Keep the full project, including `:framecrush`, `:core`, and `:shared-ui`.
2. Install Android SDK Platform 37.2 and configure the SDK path. The project uses Gradle Wrapper 9.6.0 and specifies JDK 25 for the Gradle daemon. The first sync needs internet access for any uncached dependencies.
3. From the project root, run the first command to build a debug APK. The second runs unit tests and Android Lint.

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

The output is `framecrush/build/outputs/apk/debug/framecrush-debug.apk`. The debug application ID is `com.nswer.framecrush.debug`. To install on an authorized device with USB debugging enabled, replace the build task with `:framecrush:installDebug`.

## Feedback

In [Issues](https://github.com/HarmoSODA/FrameCrush-release/issues), include the app version, device model, Android version, steps to reproduce, and expected and actual results. To export a log, go to **设置 → 关于 → 导出运行日志** (Settings → About → Export logs). Remove personal information before sharing.

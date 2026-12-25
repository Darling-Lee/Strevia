<div align="center">
  <img src="docs/assets/icon.png" width="96" alt="Strevia" />
  <h1>Strevia</h1>
  <p><b>片源、播放、下载、投屏，都在一个应用里。</b></p>
  <p>
    <img src="https://img.shields.io/badge/version-0.2.0-1f6feb?style=flat-square" alt="version" />
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-2ea043?style=flat-square" alt="platforms" />
    <img src="https://img.shields.io/badge/Android-arm64-3ddc84?style=flat-square" alt="android" />
  </p>
  <p>
    <a href="https://github.com/Darling-Lee/Strevia/releases/latest"><b>⬇ 下载最新版</b></a>
    &nbsp;·&nbsp;
    <a href="#english">English</a>
  </p>
</div>

---

## 这是什么

Strevia 是一个使用 Rust + Tauri2 开发的影视聚合播放器。

把你常看的几个站点配进来，就能在同一个地方浏览、搜索、播放；看到想留的，直接下载；想放到大屏上看，一键投到电视。

不用在浏览器、播放器、下载工具之间来回搬地址，也不用为了投个屏再去装一个专门的投屏软件。

> 片源由你自己配置，Strevia 不提供任何内容。

## 亮点

**一个窗口，从找片到投到电视**<br>
浏览、详情、选集、播放、下载、投屏，都在同一个应用里完成。

**搜索不用等慢源**<br>
跨源搜索并行进行，哪个源先查到就先显示结果，慢源不挡路；同一关键词 5 分钟内复用上次结果。

**五套皮肤，整套重做**<br>
深色、浅色、深海、松林、樱雾。换肤是整套界面一起换，不是局部换个颜色；也可以跟随系统自动切换。

**手机不是"另一个 App"**<br>
安卓版和桌面版是同一套界面、同一套功能。皮肤一样，投屏一样，下载引擎也一样。

**手机播放不轻易被打断**<br>
切到后台不会被系统立刻回收，回来接着播；屏幕常亮可开，横屏时左上角返回键先回到竖屏，竖屏才是退出播放。

**手机播放换成网页内核**<br>
安卓版改用增强版艺术播放器（WebView 解码），不再依赖内嵌 mpv 的原生上屏链路；部分机型的有声无画、闪屏、画面顿挫随之消失。画面五项、旋转、翻转、长宽比和四线程预取都照常可用。

**投屏之后可以走开**<br>
只要设备与电视保持在同一个局域网内：投屏守护会替你盯着电视，播到哪了、下一集有没有就绪，随时能看；切集、暂停、继续，随时能动手。就算把播放页关掉，投屏也不会断。

**下一集提前备好**<br>
推送的那一刻起，整部剧每一集的播放地址就开始准备。电视播完自动接上，不用临时解析。

**弹幕能挂上，也能调**<br>
点播可以挂弹幕：内置公共服务、自建的兼容接口、本地文件三种来源；字号、颜色、速度、显示区域、屏蔽词都能改。桌面直接渲染进画面，手机走独立覆盖层，两边效果一致。

**直播有节目单，也能回看**<br>
频道按天拉节目表，正在播什么、播到哪一段一目了然；节目结束的点一下就回看，不用等重播。

**老 Mac 也能打开**<br>
最低支持 macOS 12，Intel 和 Apple 芯片共用一个安装包。

**下载不用装任何外部工具**<br>
内置下载引擎，装好就能下。不依赖 ffmpeg，也不需要命令行工具。

## 界面

<div align="center">
  <img src="docs/assets/main.jpg" width="880" alt="Strevia 主界面" />
  <p><sub>五套皮肤与手机版：左列为桌面版，右列为手机版</sub></p>
</div>

## 功能

### 找片与浏览

- 支持标准苹果CMS接口片源，可同时配置多个站点
- 分类浏览、关键词搜索、详情页与选集
- 跨源并行搜索：多个源同时查，谁先返回就先显示谁的结果；同关键词 5 分钟内复用结果
- 无分类名的 JSON 接口源：按源站真实分类 ID 生成分类，每个分类独立翻页；确实取不到分类时回退「最新」
- 侧栏源站搜索框即时过滤；影视列表缓存 3 小时、直播 24 小时，点「刷新」主动更新，改/删源立即失效
- 收藏与观看历史，跨会话保留
- **解析配置**：可维护多个解析源（名称、接口、代理、序号），影视源解析接口直接下拉选择；解析走解析源自己的代理方向，失败自动反向回退

### 播放

- 桌面端内嵌 mpv 播放器：解码能力更强，流媒体格式支持更广（HLS、DASH、直链与直播流）
- 安卓端使用增强版艺术播放器（WebView + hls.js），不再打包内嵌 mpv，设备兼容性更好
- 音频五段 EQ（桌面 mpv）与画面调节（亮度、对比度、饱和度、色调、伽马），支持画面旋转、水平/垂直翻转与长宽比；手机版同样可调画面五项、旋转、翻转与长宽比
- 四线程预取：桌面 mpv 与艺术播放器（含手机版）都把后续分片提前缓存到本地，网络波动时也不容易卡；艺术播放器开启「预载下一集」时还会提前为下一集预取，切集直接命中本地缓存
- 待播缓存与回拖缓存可按秒调整（桌面版还可设定预取缓存大小，手机版固定 4 线程 / 128 MiB）
- 手机版支持自动进入全屏（横屏）
- 倍速 0.75×–3×，会记住你上次选的档位
- 画质下拉：首项固定「自动」，同分辨率多码率自动补带宽后缀；只有真正多码率清单才出现该控件
- 播放窗最小 960×646（画面严格 16:9），侧页固定宽度并列，不再挤压或错位
- 手机版播放后台驻留 + 屏幕常亮，切后台不被回收，回来续播；横屏左上角返回键先回到竖屏
- 手势控制与键盘快捷键
- 跳过片头片尾，可分别设置时长
- 自动连播：一集结束自动接下一集
- 回拖缓存：往回拖进度条不断声

### 弹幕

- 点播播放时自动拉取该片的弹幕，按时间点滚动、顶部、底部三类分别显示
- 三种来源：内置公共服务（只读）、自建 `danmu_api` / 弹弹play 兼容接口、本地文件；可先测连通性再启用
- 内置服务按 WJ（默认）→ DMFL → SYEM → HHHT → DECOTV 顺序逐个回退，先直连后代理
- 自动匹配不准时，可以手选剧名、手选分集
- 可调：字号、统一着色、不透明度、滚动速度、时间偏移、显示区域
- 滚动 / 顶部 / 底部三类可单独关掉，支持最大行数与屏蔽词（每行一条，包含即屏蔽）
- 桌面端由内嵌 mpv 直接渲染进画面；安卓端随艺术播放器在独立覆盖层渲染，两边效果一致
- 只对点播生效，直播不挂弹幕

### 五套皮肤

| 皮肤 | 气质 | 适合 |
| --- | --- | --- |
| 深色 | 纯黑底、低亮度 | 关灯看片 |
| 浅色 | 白底、克制描边 | 白天、办公环境 |
| 深海 | 深蓝调、冷色点缀 | 喜欢冷色的人 |
| 松林 | 墨绿调、柔和层次 | 长时间观看 |
| 樱雾 | 浅粉调、低饱和 | 喜欢浅色但嫌纯白太刺眼 |

主窗口、播放窗口、侧页、弹窗共用同一套配色规则，换肤不会出现"一半新一半旧"。

### 投屏到电视

- 同一局域网内自动发现电视、盒子，不用输 IP
- **只推原始直链**：电脑不中转、不转码，电视拿到的是源站原画，也不额外占用电脑带宽
- **投屏守护**：独立面板显示电视端状态、播放进度和整部剧的地址准备情况；可直接切集、暂停、继续、退出
- **自动连播**：推送时就把整部剧每一集的地址准备好，电视播完自动接下一集
- **排他推送**：推送前先停掉同一台电视上的其它投屏，避免被家里另一台设备顶掉

<div align="center">
  <img src="docs/assets/cast.jpg" width="880" alt="投屏面板" />
  <p><sub>播放页侧边的投屏面板；右列为手机端，设备会自动出现</sub></p>
</div>

<div align="center">
  <img src="docs/assets/cast-guard.jpg" width="880" alt="投屏守护面板" />
  <p><sub>左：桌面端守护面板；右：手机端同一面板</sub></p>
</div>

### 下载

- 内置下载引擎，支持 HLS、DASH、Smooth Streaming（ISM）与直链，不需要安装任何外部工具
- DASH 音视频分离的流按双轨下载后合流，不再一律拒绝
- 多任务同时下载，可自行调整同时下载的任务数
- 单个任务可分片并行，档位可调到很高；网络不好时调低更稳
- 断点续传、失败自动重试、限速、自定义请求头
- 任务实时落盘：被强杀、崩溃或直接退出后重开，任务仍在列表里，从已下载分片继续，不会从头再来
- 签名地址过期会自动重取，鉴权头随任务下发，不会出现「新地址配旧头」
- TS 转 MP4 覆盖 HEVC 与 AV1，这两类片源不必再回退成 `.ts`
- 自动挑选最合适的轨道
- **异常片段处理**：能识别多初始化段、中途换分辨率、时长断裂这类问题。默认全部保留（无损优先）；开启"自动跳过异常片段"后，异常总时长不超过 20% 时丢弃并输出 MP4，超过 20% 时全部保留、改输出 TS，宁可文件大一点也不误删内容

<div align="center">
  <img src="docs/assets/download.jpg" width="760" alt="下载引擎设置" />
  <p><sub>下载设置：并发、重试、超时、限速、异常片段处理全部开放</sub></p>
</div>

### 智能去广

- 分片级 URL 形态识别：源站完全不写广告标记时，开头贴片也能认出来并跳过
- 判定要叠加多条独立证据，同时受总丢弃比例上限约束；超出上限整层作废 —— 宁可不跳，也不错删正片
- 播放与下载共用同一套判据；开启「自动跳过异常片段」时同样生效，任务详情会区分按形态判定出的广告分片数

### 直播

- 导入直播源，按分组浏览频道
- 频道测速与线路标记，挑快的看
- 频道表与测速结果会本地留存，切走再回来不必重新测；也可手动重新获取频道
- **回看校验**：回看是否真的成功由服务端判定，源站忽略回看参数、实际仍在直播时会明确提示并自动重试一次，不误报成功
- **节目单**：按频道拉取 EPG 节目表，默认接口已内置，也可以直接填 XMLTV 地址；拉不到会明确提示过期或失败，不会静默空着
- **回看**：每条节目标注「正在播 / 可回看」，点一下即回看；要求频道地址自带 `catchup` 参数，不支持的频道置灰并说明原因
- 频道名里的画质后缀（HD / FHD / 4K 之类）自动剥离，节目单与选台列表都按干净名字显示；台标缺失时用名称派生色占位
- 直播同样能开设置侧页调画面（桌面端内嵌 mpv 还可调 EQ），影视专属的跳过片头、去广、连播不会混进来

### 语言与外观

- 简体中文、繁體中文、English
- 浅色 / 深色跟随系统
- 侧页打开时控制栏不会自己消失，关掉再重新计时
- 手机版播放窗控件点按切换：点一下画面收起按钮与侧页，再点一下唤回

## 系统要求

| 平台 | 要求 |
| --- | --- |
| Windows | Windows 10 及以上，x64 或 arm64 |
| macOS | macOS 12.0 及以上，Intel / Apple 芯片通用 |
| Linux | x86_64 |
| Android | 9.0 及以上，arm64-v8a |

## 下载

全部安装包都在 [Releases](https://github.com/Darling-Lee/Strevia/releases/latest) 页面。

| 平台 | 文件 |
| --- | --- |
| macOS | `Strevia-0.2.0-MacOS-Universal-Installer.pkg` |
| Windows x64 | `Strevia-0.2.0-Windows-x64-Installer.exe` |
| Windows arm64 | `Strevia-0.2.0-Windows-arm64-Installer.exe` |
| Linux x86_64 | `Strevia-0.2.0-Linux-x86_64-Installer` |
| Android | `Strevia-0.2.0-Android-Phone-arm64-v8a-Installer.apk` |

## 安装

**macOS**<br>
双击 pkg 安装。安装包没有购买开发者签名，首次打开如果被系统拦下，右键点击应用图标选择「打开」，或在「系统设置 → 隐私与安全性」里允许一次即可。
投屏需要访问本地网络，首次投屏时系统会询问，请选择允许。

**Windows**<br>
按机型选 x64 或 arm64，不要混用。运行安装程序按提示完成。

**Linux**<br>
给安装器加执行权限后直接运行：

```bash
chmod +x Strevia-0.2.0-Linux-x86_64-Installer
./Strevia-0.2.0-Linux-x86_64-Installer
```

**Android**<br>
安装前需要在系统里允许安装未知来源应用。

## 常见问题

**投屏搜不到电视？**<br>
确认手机或电脑与电视在同一个局域网内；访客网络和开启了"AP 隔离"的路由器会让设备互相看不见；部分路由器会过滤组播，可以稍等几秒让应用换一种方式再找一次。投屏全程都要求设备与电视保持在同一局域网，中途换网或断开，投屏会中断。

**下载速度上不去？**<br>
先看限速是不是设了上限；网络不稳时把分片并发调低反而更快；失败重试次数过高会让慢速源拖很久。

**数据存在哪里？**<br>
片源配置、收藏、历史、下载任务都保存在本机，不上传任何服务器。换机时可以按类别（影视 / 直播 / 解析 / 历史 / 收藏 / 设置）导出、备份与恢复；缓存与已下载的文件不参与。

**支持哪些片源？**<br>
标准苹果CMS接口的站点。片源需要你自己准备和配置。

**支持哪些直播源？**<br>
M3U / TXT 格式的频道清单，支持远程地址、本地文件和直接粘贴文本三种方式；带 `#EXTINF` 的标准 M3U 与常见的 TXT 频道列表都能解析，频道分组、台标和回看参数会一并识别。直播源同样需要你自己准备，Strevia 不内置任何频道。

## 反馈

遇到问题或有建议，欢迎提 [Issue](https://github.com/Darling-Lee/Strevia/issues)。

---

<div id="english"></div>

# English

<div align="center">
  <p><b>Your sources, player, downloads and casting — in one app.</b></p>
</div>

## What is Strevia

Strevia is a media aggregation player built with Rust and Tauri 2, for the sources you configure yourself.

Add the sites you already use, then browse, search and play them in one place. Keep what you want with the built-in downloader. Send it to your TV with one click — no extra casting app required.

> Strevia ships no content. You bring your own sources.

## Screenshots

<div align="center">
  <img src="docs/assets/main.jpg" width="880" alt="Strevia main window" />
  <p><sub>Five themes and the phone app: desktop on the left, mobile on the right</sub></p>
</div>

## Highlights

**One window, from browsing to the TV**<br>
Browse, pick an episode, play, download and cast without bouncing between a browser, a player and a download tool.

**Search doesn't wait for slow sources**<br>
Sources are searched in parallel: results appear as soon as each one answers, and identical queries are reused for five minutes.

**Five themes, fully redrawn**<br>
Dark, Light, Ocean, Forest and Sakura. Switching a theme repaints the whole interface — main window and player together — or just follow the system.

**The phone app is not a different app**<br>
Android and desktop share the same interface and the same features: same themes, same casting, same download engine.

**Playback on the phone survives the background**<br>
Switching away no longer kills playback — come back and it resumes. Keep the screen on if you like; in landscape, the top-left back button returns to portrait first.

**Phone playback moves to the WebView kernel**<br>
Android now runs the enhanced ArtPlayer (WebView decoding) and no longer relies on the embedded mpv surface path, so audio-without-picture, flicker and stutter on some phones are gone. Picture controls, rotation, flip, aspect ratio and four-thread prefetch all carry over.

**Walk away while it casts**<br>
As long as your device and the TV stay on the same local network, the cast guard keeps an eye on the TV: progress, the next episode, and controls for switching, pausing or stopping. Close the player page — casting keeps running. Switching networks or dropping off the LAN interrupts the cast.

**The next episode is already prepared**<br>
From the moment you start casting, playback addresses for every episode are prepared in the background. When one ends, the next one is ready to go.

**Danmaku you can actually tune**<br>
On-demand playback can pull danmaku from a built-in public service, your own compatible endpoint, or a local file — with font size, colour, speed, display area and block rules all adjustable. Desktop draws them straight into the video; Android uses a dedicated overlay so both sides look the same.

**Live TV with a schedule and catch-up**<br>
Pull a channel's EPG for the day, see what's on and how far in it is, then jump into catch-up with one click.

**Runs on older Macs**<br>
macOS 12 and up, with a single universal build for Intel and Apple silicon.

**No external tools needed for downloads**<br>
The download engine is built in. No ffmpeg, no command-line utilities.

## Features

### Browsing

- Standard Apple CMS (v10) sources, multiple sites at once
- Category browsing, search, details and episode lists
- Parallel cross-source search: results appear as each source answers; identical queries are reused for five minutes
- JSON APIs with no category names: real category IDs become categories, each with its own pagination; falls back to "Latest" when no category info exists
- A search box in the source sidebar filters sites instantly; film lists are cached for three hours and live lists for 24 hours, with manual refresh and instant invalidation when sources change
- Favorites and watch history, kept between sessions
- **Parse sources**: keep several endpoints (name, API, proxy, order) and pick one per film source from a dropdown; each parse source uses its own proxy direction and falls back the other way when it fails

### Playback

- Built-in player: HLS, DASH, direct links and live streams
- Desktop runs the embedded mpv engine for stronger decoding and broader streaming-format support
- Android runs the enhanced ArtPlayer (WebView + hls.js) and no longer bundles embedded mpv
- Five-band audio EQ (desktop mpv) and picture controls (brightness, contrast, saturation, hue, gamma), plus rotation, horizontal/vertical flip and aspect ratio — all adjustable on the phone too
- Four-thread prefetch: desktop mpv and ArtPlayer (including the phone) cache upcoming segments ahead of playback, so network hiccups don't interrupt viewing; with "preload next episode" on, ArtPlayer also prefetches the next episode so switching starts from local cache
- Wait and back buffer adjustable in seconds (desktop can also set the prefetch cache size; the phone uses a fixed 4 threads / 128 MiB)
- Auto fullscreen (landscape) on the phone
- Playback speed from 0.75× to 3×, remembered for next time
- Quality menu with a fixed "Auto" entry; same-resolution variants get a bitrate suffix, and it only appears for genuinely multi-bitrate playlists
- Minimum player window 960×646 (16:9 video area); side panels keep a fixed width instead of squeezing the video
- On Android, playback stays alive in the background with optional screen-on; in landscape, the top-left back button returns to portrait first
- Touch gestures and keyboard shortcuts
- Skip intro and outro, with adjustable durations
- Auto-play next episode
- Backward seeking with a proper back buffer

### Danmaku

- Danmaku for on-demand titles, drawn as scrolling, top and bottom tracks
- Three sources: a built-in public service (read-only), your own `danmu_api` / danmaku-compatible endpoint, or a local file — test connectivity before enabling
- Built-in services are tried in order (WJ → DMFL → SYEM → HHHT → DECOTV), direct first and then through the proxy
- Pick the title or the episode by hand when automatic matching misses
- Adjustable font size, colour override, opacity, scroll speed, time offset and display area
- Scrolling, top and bottom tracks can each be turned off, with a row limit and a block-word list (one per line, case-insensitive)
- Desktop renders them inside the video through embedded mpv; Android renders them in the ArtPlayer overlay so both sides look the same
- On-demand only — live streams carry no danmaku

### Casting to a TV

- Automatic discovery of TVs and boxes on the same local network
- **Direct links only**: nothing is relayed or transcoded, so the TV gets the original stream and your computer's bandwidth stays free
- **Cast guard**: a panel with the TV's state, playback position and address readiness; switch episodes, pause, resume or stop from there
- **Auto next**: every episode's address is prepared up front, so the next one starts right after the current one ends
- **Exclusive push**: stops other casters on the same TV first, so nothing gets hijacked

<div align="center">
  <img src="docs/assets/cast.jpg" width="880" alt="Cast panel" />
  <p><sub>The cast panel beside the player; the phone app is on the right</sub></p>
</div>

<div align="center">
  <img src="docs/assets/cast-guard.jpg" width="880" alt="Cast guard panel" />
  <p><sub>Left: cast guard on desktop. Right: the same panel on mobile</sub></p>
</div>

### Downloads

- Built-in engine for HLS, DASH, Smooth Streaming (ISM) and direct links — no external binaries
- Split audio/video DASH streams are downloaded on two tracks and muxed instead of being refused
- Several downloads at once, with an adjustable task limit
- Per-task parallel segments, adjustable from conservative to aggressive
- Resume, automatic retries, speed limiting and custom request headers
- Tasks are persisted as they run: after a force-quit or a crash, the task is still listed and resumes from the segments already on disk
- Expired signed URLs are re-resolved and auth headers travel with the task, so a fresh URL never meets stale headers
- TS-to-MP4 covers HEVC and AV1, so those streams no longer fall back to `.ts`
- Automatic selection of the best track
- **Handling broken streams**: detects multiple init segments, mid-stream resolution changes and duration gaps. By default everything is kept; with "skip abnormal segments" enabled, abnormal groups under 20% of total duration are dropped and the result is an MP4, while anything above 20% keeps every segment and falls back to TS — never silently deleting content

<div align="center">
  <img src="docs/assets/download.jpg" width="760" alt="Download engine settings" />
  <p><sub>Download settings: concurrency, retries, timeouts, speed limit and broken-stream handling</sub></p>
</div>

### Ad skipping

- Segment-level URL pattern detection: even when a source writes no ad markers at all, an opening ad is still recognised and skipped
- A verdict needs several independent signals plus a cap on the total share that may be dropped; past the cap the whole layer is discarded — better to keep an ad than to cut real content
- Playback and downloads share the same rules, and "skip abnormal segments" applies them too; task details separate ads found by pattern

### Live TV

- Import live source lists and browse by group
- Channel speed tests and route markers
- Lists and test results are cached locally, so switching away and back is instant, and channels can be re-fetched on demand
- **Catch-up verification**: whether catch-up really took effect is confirmed server-side; when a source ignores the catch-up parameter and keeps streaming live, you get a clear notice and one automatic retry instead of a false success
- **EPG**: pull a channel's schedule; a default endpoint is built in and plain XMLTV URLs work too — outdated or failed loads are reported instead of leaving the list empty
- **Catch-up**: every programme is marked playing or replayable and can be opened with one click; it needs a `catchup` parameter in the channel URL, and channels without one are greyed out with a reason
- Quality suffixes in channel names (HD / FHD / 4K and friends) are stripped, so schedules and the channel list show clean names; missing logos fall back to a colour derived from the name
- Live playback also gets the settings panel for picture (plus EQ on desktop mpv); on-demand-only options such as skip intro, ad skipping and auto-next stay out of it

### Languages and appearance

- Simplified Chinese, Traditional Chinese and English
- Light and dark follow the system
- The control bar stays put while side panels are open
- On Android, player controls toggle by tap: one tap hides the buttons and side panels, another brings them back

## Requirements

| Platform | Requirement |
| --- | --- |
| Windows | Windows 10 or later, x64 or arm64 |
| macOS | macOS 12.0 or later, universal build |
| Linux | x86_64 |
| Android | Android 9.0 or later, arm64-v8a |

## Download

All installers are on the [Releases](https://github.com/Darling-Lee/Strevia/releases/latest) page.

| Platform | File |
| --- | --- |
| macOS | `Strevia-0.2.0-MacOS-Universal-Installer.pkg` |
| Windows x64 | `Strevia-0.2.0-Windows-x64-Installer.exe` |
| Windows arm64 | `Strevia-0.2.0-Windows-arm64-Installer.exe` |
| Linux x86_64 | `Strevia-0.2.0-Linux-x86_64-Installer` |
| Android | `Strevia-0.2.0-Android-Phone-arm64-v8a-Installer.apk` |

## Installation

**macOS** — Open the pkg and install. The build is not notarized, so if macOS blocks the first launch, right-click the app and choose *Open*, or allow it once in *System Settings → Privacy & Security*. Casting needs local network access; allow it when prompted.

**Windows** — Pick x64 or arm64 for your machine and run the installer.

**Linux** — Make the installer executable and run it:

```bash
chmod +x Strevia-0.2.0-Linux-x86_64-Installer
./Strevia-0.2.0-Linux-x86_64-Installer
```

**Android** — Allow installing apps from unknown sources before installing the APK.

## FAQ

**The TV doesn't show up.** Make sure your phone or computer and the TV are on the same local network. Guest networks and AP isolation hide devices from each other, and some routers filter multicast — give it a few seconds to try another discovery method. Casting requires both devices to remain on the same LAN throughout; switching networks or leaving the LAN interrupts the cast.

**Downloads are slow.** Check the speed limit first. Lowering segment concurrency often helps on unstable networks, and very high retry counts can make a slow source drag on.

**Where is my data?** Sources, favorites, history and download tasks stay on your device. Nothing is uploaded. When switching machines you can export, back up and restore them by category (film / live / parse / history / favorites / settings); caches and downloaded files are left out.

**Which sources are supported?** Standard Apple CMS (v10) APIs. You provide and configure the sources yourself.

**Which live sources are supported?** M3U / TXT channel playlists, from a remote URL, a local file, or text pasted directly. Standard M3U lists with `#EXTINF` and common TXT channel lists are both parsed, along with groups, logos and catch-up parameters. You bring your own live sources — Strevia ships no channels.

## Feedback

Issues and suggestions are welcome in [Issues](https://github.com/Darling-Lee/Strevia/issues).

---

<p align="center"><sub>Strevia 0.2.0 · Windows · macOS · Linux · Android</sub></p>

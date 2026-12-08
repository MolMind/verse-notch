# VerseNotch

[English](README.en.md)

VerseNotch 是一款原生 macOS 菜单栏音乐播放器。音乐在应用内播放，同步歌词显示在屏幕顶部。

[官网](https://versenotch.com/) · [下载 Beta](https://versenotch.com/download?utm_source=github) · [快速开始](#快速开始) · [主要功能](#主要功能) · [示例](#示例) · [制作插件](#制作插件)

![VerseNotch 的歌词浮窗，显示专辑封面、播放进度和同步歌词](assets/verse-notch-cover.png)

## 概览

做着自己喜欢的事，耳边放着喜欢的歌，抬眼就能看见唱到的那一句。偶尔跟着哼两声，平常的一天也会多一点幸福。

VerseNotch 把同步歌词放在屏幕顶部，并默认让浮窗点击穿透，不打断当前工作。带逐字时间的歌词会随演唱逐字点亮，只有逐行时间的歌词则按句切换；支持的主题还可以切换为桌面全息歌词，无刘海的显示器也能在菜单栏下方显示。

音乐可以来自本地文件夹、自建 Navidrome，也可以通过插件接入网易云音乐、QQ 音乐和酷狗音乐。歌词样式、浮窗材质、前奏等待、音乐共振、歌库布局和界面语言都能按需安装和更换。

## 快速开始

1. 确认 Mac 运行 **macOS 14 或更高版本**，在[官网下载 0.5.0 Beta](https://versenotch.com/download?utm_source=github)。0.5.0 Beta 为 macOS 免费公开版，无需注册 VerseNotch 账号。
2. 打开 VerseNotch（首次启动会准备默认插件），在「唱机与歌单」中导入本地音乐、连接 Navidrome，或登录已启用的音乐平台账号，然后选一首歌播放。
3. 打开「外观」选择歌词样式、浮窗尺寸和材质。关闭主窗口后，仍可通过菜单栏的波形图标控制播放。

## 主要功能

### 歌词与浮窗

| 功能 | 说明 |
| --- | --- |
| 同步歌词 | 带逐字时间的歌词随演唱点亮，普通 LRC 按句切换；暂停或拖动进度后，高亮仍停在正确位置。 |
| 灵动浮窗 | 歌词浮在所有窗口上方，默认点击穿透，不抢当前应用的焦点；指针移入浮窗即可使用切歌等控件。 |
| 桌面全息歌词 | 支持全息的主题可以把歌词铺到桌面；无刘海显示器也能在菜单栏下方显示，也可以让外接显示器显示歌词浮窗。 |
| 外观组合 | 520 / 640 / 740 pt 三档宽度，高度、材质、前奏等待和音乐共振分别可调；开启「减少动态效果」后，歌词照常更新。 |
| 本地歌词与校准 | 为当前曲目绑定 UTF-8 LRC 或 VerseNotch v1 JSON，并按曲目微调时间；可用全局快捷键切换灵动 / 全息。 |

### 音乐与歌库

| 功能 | 说明 |
| --- | --- |
| 本地音乐 | 拖入文件夹递归导入，按目录自动生成歌单，读取内嵌封面和歌词；文件移动后可重新定位，不丢歌单与歌词绑定。 |
| 自建 Navidrome | 连接自己的 Navidrome，同步曲库并直接流播原始音频，不把整首歌复制进应用目录。 |
| 在线音乐平台 | 通过插件接入网易云音乐、QQ 音乐和酷狗音乐，登录后可浏览歌单、搜索并播放。 |
| 播放与队列 | 顺序、随机、列表循环和单曲循环；支持上一首 / 下一首、拖动进度、系统媒体键和菜单栏控制。 |
| 搜索与歌库布局 | 按歌曲、歌手或专辑搜索当前来源；除默认歌库外，还可安装封面墙等歌库样式。 |
| 在线补全 | 安装在线补全插件后，可为本地与 Navidrome 曲库补全缺失的歌词和封面，并保留手工绑定和内嵌资料。 |
| 缓存管理 | 分别清理网络图片和在线补全数据，保留账号登录、曲库和手动导入的歌词。 |

### 插件与个性化

| 功能 | 说明 |
| --- | --- |
| 共创库 | 从共创中心、`.vnplugin` 文件或分享 Key 安装；支持预览、更新和卸载。 |
| 歌词与浮窗插件 | 更换歌词样式、浮窗材质、前奏等待和音乐共振，也可以用浮窗样式插件一次套用一组浮窗设置。 |
| 歌库与语言插件 | 安装封面墙等歌库布局；客户端内置简体中文和 English，也可导入第三方语言包。 |

## 示例

### 歌词样式

#### 星海游鱼

![星海游鱼主题在 Mac 刘海浮窗中展示游鱼和逐字歌词](assets/examples/star-sea.gif)

<sub>星海游鱼主题在 Mac 刘海浮窗中展示游鱼和逐字歌词</sub>

#### 跃字

![跃字主题随播放进度让歌词逐字跃起](assets/examples/leaping.gif)

<sub>跃字主题随播放进度让歌词逐字跃起</sub>

#### 歌词漫游

![歌词漫游用镜头移动串起错落排列的歌词](assets/examples/lyric-drift.gif)

<sub>歌词漫游用镜头移动串起错落排列的歌词</sub>

### 歌库样式

#### 封面墙

![封面墙的官网插件封面](assets/examples/cover-wall.webp)

<sub>专辑封面铺成可滚动的曲库墙。</sub>

## 制作插件

用[歌词样式制作技能](https://github.com/MolMind/verse-notch-skills/tree/lyric-style-v1.0.0/skills/versenotch-lyric-style)制作、校验和打包 `.vnplugin`。从[官网歌词样式文档](https://versenotch.com/docs/plugins/lyric-style)查看制作规则、兼容版本和本地验证方法。公开技能目录还提供平台登录、歌词与封面获取、浮窗样式、播放顺序和音质调节的设计技能。 [VerseNotch 插件技能](https://github.com/MolMind/verse-notch-skills)

要翻译客户端界面，可用语言插件制作技能生成 `.vnplugin`，安装后在共创库启用。 [语言插件制作技能](https://github.com/MolMind/verse-notch-skills/tree/main/skills/versenotch-language) · [语言插件文档](https://versenotch.com/docs/plugins/language)

## 版本与发行

VerseNotch 由 [MolMind](https://github.com/MolMind) 制作。产品介绍和使用文档见 [VerseNotch 官网](https://versenotch.com/)。Mac 版请从[官网下载 0.5.0 Beta](https://versenotch.com/download?utm_source=github)安装；有新版本时，也回到官网下载更新。

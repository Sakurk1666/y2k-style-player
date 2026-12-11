# 千禧年 Y2K 风格播放器（LUNAK Media Player）

一个走「千禧年 / Y2K」复古视觉路线的本地音乐播放器：LCD 数码管式的紧凑窗口、会自己旋转的黑胶唱片、LRC 歌词与专辑封面同屏展示。纯本地运行，不上传任何数据。

> 作者：[Sakurk1666](https://github.com/Sakurk1666)

## 功能特性

- **Y2K / LCD 复古界面**：灰阶机身 + 数码管文字 + 唱片转盘，窗口可无边框拖拽、停靠屏幕右下角。
- **旋转唱片动效**：播放时黑胶唱片自动旋转，封面居中嵌在唱片上。
- **歌词**：解析 `.lrc` 同步歌词（自动识别 UTF-8 / GBK），无歌词文件时回退读取音频内嵌标签；无时间轴的纯文本歌词整段滚动显示。
- **专辑封面**：读取 MP3 / FLAC / M4A 等内嵌封面，没有封面时使用内置 Y2K 占位图。
- **播放模式**：顺序播放 / 单曲循环 / 随机播放。
- **队列管理**：按标题 / 艺术家 / 专辑排序、删除单曲、清空队列、拖拽追加（按路径去重）。
- **切歌淡入淡出**：自动续播，切换时音量淡入淡出，无爆音。
- **多格式支持**：原生解码 MP3 / FLAC / WAV / OGG / OPUS / M4A / AAC；APE / ALAC / WMA / AIFF 通过 ffmpeg 转码为 PCM 缓存后播放。
- **拖拽导入**：把文件或文件夹直接拖进窗口即可导入（后端解析真实路径，避免 pywebview 拖拽路径丢失）。
- **原生文件对话框**：用 Win32 `ctypes` 实现，规避 pywebview 跨线程死锁问题。

## 技术栈

| 层 | 技术 |
| --- | --- |
| 桌面壳 | Python + [pywebview](https://pywebview.flowrl.com/)（Windows WebView2 / EdgeChromium） |
| 播放内核 | [just_playback](https://github.com/cheofusi/just_playback)（miniaudio） |
| 音频元数据 | [mutagen](https://mutagen.readthedocs.io/) |
| 转码兜底 | ffmpeg |
| 前端 | 原生 HTML / CSS / JavaScript（单页） |
| 打包 | PyInstaller（`lunak.spec`） |

## 项目结构

```
.
├── main.py             # 程序入口（仅负责启动）
├── app_core.py         # 播放内核 PlayerCore + 前后端桥 Api + ffmpeg 转码 + 拖拽
├── metadata.py         # 音频元数据/内嵌封面/内嵌歌词读取（mutagen）
├── lrc_parser.py       # LRC 歌词解析器（UTF-8/GBK 自动识别）
├── native_dialog.py    # Win32 原生文件/文件夹对话框（ctypes）
├── lunak.spec          # PyInstaller 打包脚本
├── requirements.txt    # Python 依赖
├── web/
│   ├── index.html      # Y2K 前端界面（单页）
│   └── assets/         # 内置封面占位图
└── docs/
    └── 技术报告.md      # 详细技术报告
```

## 运行（源码）

```powershell
# 1. 创建虚拟环境并安装依赖
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 2. 运行
python main.py
```

> 说明：播放 APE / ALAC / WMA / AIFF 需要 ffmpeg。把 `ffmpeg.exe` 放到项目 `bin\` 目录，或保证 `ffmpeg` 在系统 `PATH` 中即可（其它格式不依赖 ffmpeg）。

## 打包 EXE

```powershell
python -m PyInstaller --noconfirm lunak.spec
# 产物：dist\LUNAK播放器-全功能版.exe（单文件）
```

## 使用说明

1. 点击「文件 → 导入文件夹」，或直接把音乐文件/文件夹拖进窗口。
2. 双击队列中的歌曲播放；底部控制条支持播放/暂停、上一首/下一首、进度、音量。
3. 「播放」菜单切换顺序 / 单曲循环 / 随机。
4. 右侧歌词区随播放高亮；无同步歌词时整段滚动。

## 许可

仅供学习交流使用。

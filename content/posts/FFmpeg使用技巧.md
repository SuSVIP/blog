---
title: FFmpeg使用技巧
date: 2026-12-01T22:22:52+08:00
draft: false
categories:
  - 技术分享
tags:
  - FFmpeg
---

# 截取从0秒开始到2分32秒片段视频

```bash
# 直接复制流，速度快，不重新编码，保持原画质
ffmpeg -ss 00:00:00 -to 00:02:32 -i 01.wmv -c copy 01_clip.wmv
```

- `-ss 00:00:00`：从 0 秒开始
- `-to 00:02:32`：截止到 2 分 32 秒
- `-c copy`：直接复制流，速度快，不重新编码，保持原画质



如果出现起点不准、或者结尾有问题，用重新编码精确裁剪版本：

```bash
# 默认画质，模糊
ffmpeg -ss 00:00:00 -i 01.wmv -to 00:02:32 -c:v wmv1 -c:a wmav2 01_clip.wmv
```

```bash
# 精确裁剪，就显式给足视频码率，不要用默认值
ffmpeg -ss 00:00:02 -i 01.wmv -to 00:12:00 -c:v wmv1 -b:v 1500k -c:a wmav2 -b:a 128k 01_clip.wmv
```



转成 MP4（更通用）：

```
ffmpeg -ss 00:00:00 -to 00:02:32 -i 01.wmv -c:v libx264 -c:a aac 01_clip.mp4
```

> 注意：`-to` 写在 `-i` 前面是输入侧时间；写在 `-i` 后面是输出侧。这里推荐用上面第一种写法，简单稳定。



# 查看视频时长（最常用）

用 `ffprobe`，只输出纯数字秒数：

```bash
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 input.mp4
```

查看完整信息（时长、分辨率、编码、帧率、音频）：

```bash
ffmpeg -i input.mp4
```

或者：

```bash
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4
```



# 截取视频片段

快速无损剪切（关键帧对齐，速度快，可能起点不准）：

```bash
ffmpeg -ss 00:01:00 -to 00:02:30 -i input.mp4 -c copy output.mp4
```



精确帧剪切（重新编码，慢，时间点精准）：

```bash
ffmpeg -ss 00:01:00 -i input.mp4 -to 00:02:30 -c:v libx264 -c:a aac output.mp4
```



从第 30 秒开始，截取 15 秒：

```bash
ffmpeg -ss 30 -t 15 -i input.mp4 -c copy output.mp4
```

参数说明：

- `-ss`：起始时间（放 `-i` 前面是快速跳转）
- `-to`：结束时间
- `-t`：持续时长
- `-c copy`：不重新编码，直接复制流



# 转格式 / 压缩

```bash
ffmpeg -i input.mkv -c:v libx264 -crf 28 -c:a aac output.mp4
```

`-crf` 数值越大体积越小、画质越差，常用 23~30。



# 调整分辨率

```bash
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4
```



# 截图

```bash
ffmpeg -i input.mp4 -ss 00:00:10 -vframes 1 cover.jpg
```



# 提取音频

```bash
ffmpeg -i input.mp4 -vn -c:a aac output.m4a
```



# 合并多个视频

新建 `list.txt`：

```bash
file 'clip1.mp4'
file 'clip2.mp4'
```

执行：

```bash
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```



# 视频转 GIF

```bash
ffmpeg -ss 00:00:05 -t 5 -i input.mp4 -vf "fps=10,scale=480:-1" output.gif
```



# 4. 快速自测

```bash
ffmpeg -version
ffprobe -version
```

能打印版本号就说明环境配置成功。
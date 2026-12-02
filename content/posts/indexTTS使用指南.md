---
title: IndexTTS使用指南
date: 2026-12-02T23:37:18+08:00
draft: false
categories:
  - 技术分享
tags:
  - indexTTS
---

## 一、IndexTTS 是什么

IndexTTS 是 Index SpeechTeam 开源的工业级零样本 TTS（文本转语音），基于 XTTS 改进，主打：

- **零样本声音克隆**：不需要训练，上传一段几秒的干净人声，就能复刻音色。
- **情绪可控**：音色和情绪解耦，可以单独控制喜怒哀乐。
- **多语言**：2.5 支持中文、英文、日语、西班牙语、阿拉伯语，支持跨语言克隆。
- **中文优化**：字 + 拼音混合建模，多音字、生僻词更容易纠音。
- **时长 / 语速控制**：`duration_factor` 调语速，适合配音、口型对齐。
- **开源 MIT**，可本地离线部署，也有在线 Demo。

版本区别：

- **IndexTTS 1.x**：初代，中文英文。
- **IndexTTS2**：情绪解耦、时长控制、中英混合。
- **IndexTTS 2.5**：多语种、推理更快、语义码率减半、BF16 默认，推荐现在用。

硬件参考：

- NVIDIA GPU 8G 显存可跑，12G 更从容；内存 16G+。
- 也有 ONNX、量化、ComfyUI 节点、Windows 懒人包等方案。

## 二、下载与安装（官方本地版）

### 1. 前置环境

- Git + Git LFS
- Python 3.10（官方推荐用 `uv` 管理，不要裸 pip/conda 硬装）
- NVIDIA CUDA（Windows/Linux），FFmpeg

### 2. 克隆仓库

```
git lfs install
git clone https://github.com/index-tts/index-tts.git
cd index-tts
```

### 3. 安装依赖（uv 官方推荐）

```
pip install -U uv
uv sync --all-extras
```

### 4. 下载模型（2.5）

```
hf download IndexTeam/IndexTTS-2.5 --local-dir=checkpoints
```

辅助模型（w2v-bert-2.0、MaskGCT、CAMPPlus、BigVGAN）首次运行会自动下载。

> 国内网络：可以先配 HF 镜像，或用 ModelScope 镜像下载，避免超时。

### 5. 启动 WebUI

```
uv run webui.py
```

浏览器打开：`http://127.0.0.1:7860`

### 6. CLI 命令行推理（2.5）

```
PYTHONPATH="$PYTHONPATH:." uv run indextts/infer_v2_5.py \
  --cfg_path checkpoints/config.yaml \
  --model_dir checkpoints \
  --text "你好，这是一段测试语音。" \
  --lang ZH
```

### 其他获取方式

- **在线版**：直接网页上传参考音频，不用装环境，适合先试效果。
- **Windows 懒人包**：解压到纯英文路径，一键启动，适合不想折腾环境。
- **ComfyUI**：安装社区自定义节点（如 BSAI_ComfyUI_IndexTTS-2.5），把 TTS 接到工作流里。
- **ONNX 版**：`index-tts-2.5-onnx`，可 CPU /onnxruntime-gpu 跑。

## 三、WebUI 基本使用流程

1. **上传参考音频**：3–10 秒单人干声，无 BGM、无混响、无噪音。
2. **输入文本**：粘贴要合成的稿子。
3. **选择语言**：ZH / EN / JA / ES / AR。
4. **选择情绪模式**：
   - 跟随参考音频情绪
   - 情绪参考音频
   - 8 维情绪向量
   - 情感描述文本（2.5）
5. **调语速、情绪强度**。
6. **生成 → 试听 → 下载 WAV**。
7. 不满意就换参考音频、改文本标点、调参数，重新生成。

## 四、参考音频准备（最影响像不像）

- **时长**：3–10 秒最佳，本地版可到 20 秒。
- **内容**：一句完整、自然的话，正常说话，不要大喊 / 耳语。
- **音质**：干声，无背景音乐、无房间回声、无鼠标声、无大喘气。
- **剪辑**：剪掉首尾静音和杂音；不要混入第二个人说话。
- **格式**：优先 WAV；MP3/M4A 可以，但别用重度压缩。
- **情绪样本分开**：要特定情绪，单独准备一段对应情绪的参考音频。

## 五、文本写法技巧

- **长文分段**：按完整句子切，单次不要塞太长；`max_text_tokens_per_segment` 一般 80–200。
- **标点控停顿**：逗号短停，句号长停，省略号拖音，破折号转折。
- **数字 / 缩写 / 生僻词写成读音**：`2026` → “二零二六”，`CPU` → “C P U”。
- **多音字**：容易读错就换写法，或用拼音纠音。
- **少用特殊符号**：表情、乱码符号会导致停顿怪异。
- **结尾加句号**：避免尾音被截断。

## 六、核心参数调优

表格

| 参数                 | 作用                 | 推荐范围                                 |
| :------------------- | :------------------- | :--------------------------------------- |
| `temperature`        | 随机性，越低越稳     | 播报 0.5–0.6；故事 0.7–0.8；朗诵 0.8–0.9 |
| `top_p`              | 采样截断             | 0.7–0.9                                  |
| `repetition_penalty` | 防重复卡字           | 10–12，播报可到 12                       |
| `num_beams`          | 束搜索，越高越稳越慢 | 3 平衡；质量 4–5；极速 1 + do_sample     |
| `duration_factor`    | 语速，1.0 正常       | 0.85 稍慢，1.1 稍快，范围 0.5–2.0        |
| `emo_weight`         | 情绪强度             | 0.6–0.8，太高盖掉音色                    |
| `cfm_steps`          | CFM 步数             | 25 最高质量；15 是听感下限，更快         |

### 情绪向量（2.5）

顺序：`[happy, angry, sad, afraid, disgusted, melancholic, surprised, calm]`

- 向量总和建议 ≤ 0.8，剩余权重留给原声。
- `emotion_strength` 整体缩放情绪。
- 情感描述文本：写直白的话，比如 “悲伤地说”“平静叙述”，会转成 8 维情绪。

### 三套起步配置

- **新闻 / 口播**：`temperature=0.55, top_p=0.7, repetition_penalty=12, num_beams=3, duration_factor=1.0`
- **故事 / 解说**：`temperature=0.75, top_p=0.8, repetition_penalty=10, num_beams=3`
- **情感朗诵**：`temperature=0.85, top_p=0.85, repetition_penalty=8, emo_weight=0.7`

## 七、长文本 / 多人对话

- 长稿按段落分别生成，再用 FFmpeg / Audacity 拼接，统一响度。
- 多人剧本：每个角色用独立参考音色，分段生成，避免音色串。
- 拼接后做音量归一化，防止段落忽大忽小。

## 八、提速 & 省显存

- 2.5 默认 BF16，比 FP32 省显存、几乎无损。
- 首次冷启动慢：先做一次 warmup 预热，后续首句不卡。
- 低显存：降低 `num_beams`、减小分段 token、`cfm_steps` 降到 15。
- 量化版（windextts W4A16）：速度明显提升，轻微有损，日常够用。
- 模型放 SSD，机械盘加载会明显变慢。

## 九、常见问题排查

| 问题               | 原因                  | 解决                                          |
| :----------------- | :-------------------- | :-------------------------------------------- |
| 不像本人           | 参考音频有杂音 / 混响 | 换干净干声，重新剪辑                          |
| 卡字、重复、吞字   | 随机性高、文本太长    | 提高 repetition_penalty，降 temperature，分段 |
| 停顿怪、语速怪     | 标点乱、文本过长      | 规范标点，调 duration_factor                  |
| 情绪过头、不像原人 | emo_weight 太高       | 调低情绪权重，向量总和别太大                  |
| 结尾截断           | 句子没收完            | 末尾加句号，不要半句结尾                      |
| 下载模型超时       | 网络问题              | 配 HF 镜像 / ModelScope / 断点续传            |
| 显存不足           | 模型太大              | 用 BF16、降 beams、降 cfm_steps               |

## 十、合规提醒

声音克隆只能使用你本人或已获得明确授权的声音，不要未经授权复刻他人声音，也不要用于诈骗、伪造、误导性内容。

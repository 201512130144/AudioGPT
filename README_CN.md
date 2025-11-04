# AudioGPT: 理解和生成语音、音乐、声音和虚拟人

[![arXiv](https://img.shields.io/badge/arXiv-Paper-<COLOR>.svg)](https://arxiv.org/abs/2304.12995)
[![GitHub Stars](https://img.shields.io/github/stars/AIGC-Audio/AudioGPT?style=social)](https://github.com/AIGC-Audio/AudioGPT)
![visitors](https://visitor-badge.glitch.me/badge?page_id=AIGC-Audio.AudioGPT)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-blue)](https://huggingface.co/spaces/AIGC-Audio/AudioGPT)

[English](README.md) | 简体中文

## 项目介绍

AudioGPT 是一个强大的音频对话助手工具，能够理解和生成多种类型的音频内容，包括语音、音乐、声音效果和虚拟人。本项目将大型语言模型（LLM）与各种音频基础模型相结合，通过自然语言交互的方式，为用户提供全面的音频处理能力。

### 主要特点

- **多模态音频理解**：能够识别、分析和描述各种音频内容
- **智能音频生成**：根据文本、图像或其他音频生成高质量的音频内容
- **对话式交互**：通过自然语言与用户交互，无需复杂的技术操作
- **多任务支持**：支持20多种音频相关任务，涵盖语音、歌唱、音效和虚拟人等领域
- **模块化架构**：集成多个先进的音频基础模型，易于扩展和定制

### 核心技术

AudioGPT 采用了基于 LangChain 的智能代理架构，通过 OpenAI 的 GPT 模型作为大脑，协调调用各种专业的音频处理工具。系统能够：

1. 理解用户的自然语言指令
2. 自动选择合适的工具链
3. 按顺序执行多个音频处理任务
4. 返回处理结果和相关说明

## 快速开始

### 环境配置

```bash
# 创建新的 conda 环境
conda create -n audiogpt python=3.8

# 安装依赖包
pip install -r requirements.txt

# 下载所需的基础模型
bash download.sh

# 配置 OpenAI API 密钥
export OPENAI_API_KEY={Your_Private_Openai_Key}

# 启动 AudioGPT
python audio-chatgpt.py
```

更多详细信息请参考 [run.md](run.md)

## 功能介绍

AudioGPT 目前支持以下功能，更多模型和任务正在持续开发中。提示词示例请参考 [assets](assets/README.md)。

### 语音处理

|            任务            |   支持的基础模型   | 状态 |
|:--------------------------:|:-------------------------------:|:------:|
|       文本转语音       | [FastSpeech](https://github.com/ming024/FastSpeech2), [SyntaSpeech](https://github.com/yerfor/SyntaSpeech), [VITS](https://github.com/jaywalnut310/vits) |  是（开发中）   |
|       语音风格迁移       |         [GenerSpeech](https://github.com/Rongjiehuang/GenerSpeech)         |  是   |
|     语音识别     |           [whisper](https://github.com/openai/whisper), [Conformer](https://github.com/sooftware/conformer)           |  是   |
|     语音增强     |          [ConvTasNet]()         |  是（开发中）   |
|     语音分离      |          [TF-GridNet](https://arxiv.org/pdf/2211.12433.pdf)         |  是（开发中）   |
|     语音翻译     |          [Multi-decoder](https://arxiv.org/pdf/2109.12804.pdf)      |  开发中   |
|      单声道转双声道      |          [NeuralWarp](https://github.com/fdarmon/NeuralWarp)         |  是   |

### 歌唱合成

|           任务            |   支持的基础模型   | 状态 |
|:-------------------------:|:-------------------------------:|:------:|
|       文本转歌声        |         [DiffSinger](https://github.com/MoonInTheRiver/DiffSinger), [VISinger](https://github.com/jerryuhoo/VISinger)          |  是（开发中）   |

### 音频生成与处理

|          任务          | 支持的基础模型 | 状态 |
|:----------------------:|:---------------------------:|:------:|
|     文本转音频      |      [Make-An-Audio]()      |  是   |
|    音频修复    |      [Make-An-Audio]()      |  是   |
|     图像转音频     |      [Make-An-Audio]()      |  是   |
|    声音检测     |    [Audio-transformer](https://github.com/RetroCirce/HTS-Audio-Transformer)    | 是    |
| 目标声音检测 |    [TSDNet](https://github.com/gy65896/TSDNet)    |  是   |
|    声音提取    |    [LASSNet](https://github.com/liuxubo717/LASS)    |  是   |

### 虚拟人生成

|           任务            |   支持的基础模型   |   状态   |
|:-------------------------:|:-------------------------------:|:----------:|
|  虚拟人合成   |          [GeneFace](https://github.com/yerfor/GeneFace)           | 是（开发中）  |

## 使用场景

AudioGPT 可以应用于多种场景：

1. **内容创作**：为视频、游戏、播客等创作音频内容
2. **辅助工具**：帮助视听障人士进行音频内容的理解和生成
3. **教育培训**：语音合成、音乐教学等教育应用
4. **娱乐应用**：个性化语音助手、虚拟主播等
5. **研究开发**：音频算法研究、模型评测等

## 项目结构

```
AudioGPT/
├── audio-chatgpt.py        # 主程序入口
├── requirements.txt         # Python 依赖包
├── download.sh             # 模型下载脚本
├── README.md               # 英文说明文档
├── README_CN.md            # 中文说明文档
├── run.md                  # 运行指南
├── assets/                 # 示例资源和文档
├── audio_detection/        # 音频检测模块
├── audio_to_text/          # 音频转文本模块
├── text_to_audio/          # 文本转音频模块
├── sound_extraction/       # 声音提取模块
├── mono2binaural/          # 单声道转双声道模块
└── NeuralSeq/              # 神经序列处理模块
```

## 开源贡献

我们在此仓库中提供了实现代码和预训练模型。欢迎社区贡献和反馈！

## 致谢

感谢以下开源项目的支持：

[ESPNet](https://github.com/espnet/espnet) &#8194;
[NATSpeech](https://github.com/NATSpeech/NATSpeech) &#8194;
[Visual ChatGPT](https://github.com/microsoft/visual-chatgpt) &#8194;
[Hugging Face](https://github.com/huggingface) &#8194;
[LangChain](https://github.com/hwchase17/langchain) &#8194;
[Stable Diffusion](https://github.com/CompVis/stable-diffusion) &#8194;

## 引用

如果您在研究中使用了 AudioGPT，请引用我们的论文：

```bibtex
@article{audiogpt2023,
  title={AudioGPT: Understanding and Generating Speech, Music, Sound, and Talking Head},
  author={...},
  journal={arXiv preprint arXiv:2304.12995},
  year={2023}
}
```

## 许可证

本项目采用开源许可证。具体信息请查看 [LICENSE](LICENSE) 文件。

## 联系方式

- **项目主页**：[https://github.com/AIGC-Audio/AudioGPT](https://github.com/AIGC-Audio/AudioGPT)
- **在线演示**：[Hugging Face Space](https://huggingface.co/spaces/AIGC-Audio/AudioGPT)
- **论文**：[arXiv:2304.12995](https://arxiv.org/abs/2304.12995)

欢迎通过 Issue 和 Pull Request 参与项目！

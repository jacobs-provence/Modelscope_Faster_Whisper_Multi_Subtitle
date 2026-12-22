<div align="center">

<h1>Modelscope_Faster_Whisper_Multi_Subtitle</h1>

<h2>基于Faster-whisper和modelscope一键生成双语字幕，双语字幕生成器,基于离线大模型</h2>

<h2>Generate bilingual subtitles with one click based on Faster-whisper and modelscope. Off-line large model</h2>

<br><br>


</div>

------

> 如暂不在本地配置 Conda、CUDA 版 PyTorch、FFmpeg 与模型目录，可直接[在线运行双语字幕生成器（支持中英、英中、日中、韩中双语字幕）](https://socialistic.ai/zh/skill/modelscope-faster-whisper-multi-subtitle-64b76f?utm_source=github&utm_medium=readme&utm_campaign=20261209-audio-transcription&utm_content=hyperlink)；需要整目录批处理、本地 Ollama 或配音合成请按下方步骤离线部署。

### Quick Install with Conda

```bash
conda create -n venv python=3.9
conda activate venv
```
### Install Manually
#### Make sure you have the distutils for python3 installed

```bash
sudo apt-get install python3.9-distutils
```

#### Pip Packages

```bash
pip install -r requirements.txt
```

```bash

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118 
```


#### FFmpeg

##### Conda Users
```bash
conda install ffmpeg
```

##### Ubuntu/Debian Users

```bash
sudo apt install ffmpeg
sudo apt install libsox-dev
conda install -c conda-forge 'ffmpeg<7'
```

##### MacOS Users

```bash
brew install ffmpeg
```

##### Windows Users

```bash
winget install ffmpeg
```

or

```
choco install ffmpeg
```
## 下载 whisper-large-v3-turbo

```
python3 download_model.py
```

## 基于 Ollama 的对话式大模型翻译

```
ollama run qwen2:7b
```

```
ollama serve
```

## how to use

```
python3 app.py
```


## 目前支持双语字幕类型：中英、英中、日中、韩中

![avatar](./img/sample.png)

## Credits

Special thanks to the following projects and contributors:

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [Csanmt](https://modelscope.cn/models/iic/)



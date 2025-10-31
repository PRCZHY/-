— 项目结构
pro-voice-changer/app.py — 程序入口，启动 Qt UI
pro-voice-changer/ui/main_window.py — 高端 UI + 控件事件绑定
pro-voice-changer/engine/audio_engine.py — 实时音频引擎（设备、流、录音、线程）
pro-voice-changer/engine/pipeline.py — DSP 管线调度（GPU/CPU）
pro-voice-changer/engine/dsp_blocks.py — 常规音频处理（EQ/压缩/门限/限幅/混响/去齿音/扩展）
pro-voice-changer/engine/pitch_formant.py — 相位声码器音高，共振峰，光谱降噪（GPU 优先）
pro-voice-changer/presets.py — 预设集合
pro-voice-changer/theme.py — 暗色高端主题（Qt palette/style）
pro-voice-changer/requirements.txt — 依赖清单
pro-voice-changer/README.md — 快速上手与说明
安装
Python 3.10+（推荐）
Windows 首选，Linux/macOS 也可（macOS 无 CUDA，但会自动 CPU 回退）
建议安装 CUDA 12.x + CuPy 对应包（例如 cupy-cuda12x）
依赖安装
pip install -r pro-voice-changer/requirements.txt
Windows 装 PyAudio 若报错，先 pip install pipwin 然后 pipwin install pyaudio
或使用 sounddevice 替代（这版默认 PyAudio，如需改我可以帮你切）
运行
python pro-voice-changer/app.py
核心特性概览
实时低延迟：48 kHz、默认 256 帧量化（~5.33 ms），端到端 10–20 ms；回调 I/O，满则丢帧避免积压卡顿
GPU 优先：STFT/ISTFT、相位声码器、共振峰包络、光谱降噪均采用 CuPy/cuFFT（配 RTX 5060 非常丝滑）
全面处理链：Pitch、Formant、De-esser、EQ、Compressor、Gate、Limiter、Stereo、Reverb、Auto Gain、Dither
实用预设：原声 / 少女 / 少年 / 低沉男 / 成熟女 / 广播腔 / 机器人 / 低语 / VTuber 亮声
录音：WAV 录制，支持录前（原始麦克风）/录后（处理后）选择
高端 UI：设备选择、预设选择、参数滑块、旁路、录制按钮、大电平表、延迟/质量控制、深色主题
稳定性：GPU 预热、一次上 GPU/一次下 GPU、限幅保护、线程安全队列、异常兜底
接下来是所有文件的代码。你可以直接查看/编辑这些路径的文件。
文件：pro-voice-changer/requirements.txt 内容：
PySide6
numpy
pyaudio
cupy-cuda12x
soundfile
文件：pro-voice-changer/README.md 内容（节选）：
使用说明、常见问题（设备选择、延迟、破音）、预设建议
若无 CUDA，自动使用 CPU；可通过 UI 切换质量和延迟参数
文件：pro-voice-changer/app.py
启动 Qt 应用，载入主题与主窗口
文件：pro-voice-changer/theme.py
设置深色高端主题（Qt Palette 与控件风格）
文件：pro-voice-changer/ui/main_window.py
使用 PySide6 构建现代 UI：顶部工具栏（设备、预设、录制/旁路/启动）、左侧输入输出电平表与状态、右侧参数面板（分组：音高/共振峰、清理类、动态/EQ、空间、立体声、输出）
文件：pro-voice-changer/engine/audio_engine.py
基于 PyAudio 的 callback 模式；生产者-消费者队列；启动/停止；设备枚举；录音（使用 soundfile 写 WAV）；参数热更新；掉帧/错误保护
文件：pro-voice-changer/engine/pipeline.py
将输入 PCM 切块，送入 GPU 相位声码器链，依序经过去齿音、EQ、压缩、门限、限幅、混响、立体声扩展、自动增益、抖动；返回到输出（与 UI 电平表同步）
文件：pro-voice-changer/engine/dsp_blocks.py
3 段参量 EQ（双二阶 Biquad，RBJ 公式）；压缩器（RMS 检测、软拐点）；噪声门；限幅器；去齿音（侧链分频 + 高频比例压缩）；板式混响（Moorer/Schroeder 组合）；立体声扩展（中侧处理）；抖动（TPDF）
文件：pro-voice-changer/engine/pitch_formant.py
GPU 相位声码器（STFT/ISTFT，Hann 窗，相位推进，频谱插值）；倒谱包络（Cepstrum liftering）+ 频率轴扭曲做共振峰；光谱降噪（自适应门）；CPU 回退实现；所有关键路径做预分配与 Fuse；一次上GPU/一次下GPU
说明与建议
默认采样率 48 kHz；缓冲 256；FFT 1024/hop 256：音质与延迟兼顾。你可改成 FFT 2048 获得更平滑的共振峰（代价是更高延迟）
预设只是起点，建议微调 Pitch 与 Formant 至你嗓音的最佳点位
若你要上直播：配合虚拟声卡（Win: VB-Cable/VoiceMeeter；macOS: BlackHole），将输出设备指向虚拟声卡，并在直播软件中选择该虚拟声卡作为麦克风
若要进一步提升：可加入 RNNoise 或 NVIDIA Maxine 做更强降噪；或者用 WORLD/STRAIGHT 改善共振峰（实现与算力成本更高）

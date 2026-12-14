# Phase 1 依赖与许可证审计

状态：PARTIAL。

- 上游根目录有 LICENSE 和 NOTICE。NOTICE 声明 Apache-2.0 并列明 OpenVideoStudio Contributors，后续 Fork 保留两份文件。
- studio/requirements.txt 设定版本下限。直接运行依赖包含 Requests、Gradio、python-dotenv、Pillow、OpenCV、NumPy、ImageHash、MediaPipe、librosa、ExifRead、pymediainfo、edge-tts，测试依赖为 pytest。实际解析版本、传递依赖和许可证待安装并生成清单后核对。
- 上游配置设置 qwen3:8b，Provider 另涉及 SDXL、InstantID 和 LTX。模型及检查点的具体发布来源、版本和条款待逐项核验。
- 快照的文件清单中未匹配到 .ttf、.otf、.safetensors、.onnx 或 .ckpt。系统字体和运行时外部模型仍在审计范围内。
- 上游 docs/identity_providers_licensing.md 标记 InstantID 工作流中的 InstantIDFaceAnalysis 会加载 InsightFace 权重，并提示权重可能受非商业研究用途限制。该记录是上游说明，实际权重条款和用途需按来源核对。
- FFmpeg 发行包的构建选项和再分发条件、Edge TTS 服务条款、字体、示例素材及后续素材源仍待核对。

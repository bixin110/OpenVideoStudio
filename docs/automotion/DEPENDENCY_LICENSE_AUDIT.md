# Phase 1 依赖与许可证审计

状态：PARTIAL。

- 上游根目录有 LICENSE 和 NOTICE。NOTICE 声明 Apache-2.0 并列明 OpenVideoStudio Contributors，后续 Fork 保留两份文件。
- studio/requirements.txt 设定版本下限。Windows 环境安装成功，106 个发行包（包含环境自带 pip）的版本和 wheel 许可声明见 PYTHON_LICENSE_INVENTORY.md。OpenCV 与 MediaPipe 的传递依赖同时引入 opencv-python 和 opencv-contrib-python，两者共享 cv2 命名空间。本轮测试通过，发布前仍需核对并固定依赖。
- Ollama 的 qwen3:8b 本次查询显示模型标识 500a1f067a9f，关联许可证为 Apache-2.0。将来实际部署时记录已拉取模型的标识。 [Ollama 模型详情](https://ollama.com/library/qwen3:8b)
- 上游 SDXL 工作流指定 RealVisXL_V5.0_Lightning_fp16.safetensors，发布页标注 OpenRAIL++。部署时应保存权重哈希和对应条款。 [RealVisXL 模型卡](https://huggingface.co/SG161222/RealVisXL_V5.0_Lightning)
- InstantID 模型卡标注 Apache-2.0，并列出 Adapter 和 ControlNet 权重文件。该工作流另有独立的 InsightFace 权重许可要求。 [InstantID 模型卡](https://huggingface.co/InstantX/InstantID)
- 历史 LTX 链路指定 ltxv-2b-0.9.8-distilled-fp8.safetensors，当前发布页的许可证字段为 other。配套 t5xxl_fp8_e4m3fn.safetensors 的发布仓标注 Apache-2.0。新生产流程排除这套 LTX 链路。 [LTX-Video 模型卡](https://huggingface.co/Lightricks/LTX-Video) · [T5 编码器发布仓](https://huggingface.co/comfyanonymous/flux_text_encoders)
- 快照的文件清单中未匹配到 .ttf、.otf、.safetensors、.onnx 或 .ckpt。系统字体和运行时外部模型仍在审计范围内。
- 上游 docs/identity_providers_licensing.md 标记 InstantID 工作流中的 InstantIDFaceAnalysis 会加载 InsightFace 权重。InsightFace 官方将代码列为 MIT，将官方预训练权重限制为非商业研究用途。实际使用的权重包仍需核对。 [InsightFace 官方许可](https://github.com/deepinsight/insightface#license)
- Media Remix 的 MediaPipe 检测器从上游安装文档指定的 Google 存储下载。文件 SHA-256 为 B4578F35940BF5A1A655214A1CCE5CAB13EBA73C1297CD78E1A04C2380B0152F。该模型的再分发条款待核实。 [上游安装文档](https://github.com/mne03005-png/OpenVideoStudio/blob/175da9960411fbe740932b0a08d57e32a4a36a18/docs/INSTALL.md)
- Windows GPU 验证使用 Gyan FFmpeg 9.0.2 Essentials。Windows 安装包如需捆绑 FFmpeg，需按最终采用的构建核对 GPL 及其分发义务。 [Gyan Windows 构建](https://www.gyan.dev/ffmpeg/builds/)
- edge-tts 依赖连接 Microsoft Edge 在线语音服务。Python 包的代码许可已列入依赖清单，服务条款、语音输出用途及商用授权待确认。 [edge-tts 项目](https://github.com/rany2/edge-tts)
- 标题滤镜使用系统路径 C:/Windows/Fonts/msyh.ttc，字体捆绑授权待确认。Hero Demo 预览已有上游生成记录，独立素材授权待确认。 [Hero Demo 来源记录](https://github.com/mne03005-png/OpenVideoStudio/blob/175da9960411fbe740932b0a08d57e32a4a36a18/examples/hero_demo/README.md)

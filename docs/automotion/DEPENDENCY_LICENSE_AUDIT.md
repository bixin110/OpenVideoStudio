# Phase 1 依赖与许可证审计

状态：PARTIAL。

- 上游根目录有 LICENSE 和 NOTICE。NOTICE 声明 Apache-2.0 并列明 OpenVideoStudio Contributors，后续 Fork 保留两份文件。
- studio/requirements.txt 设定版本下限。Windows 环境安装成功，106 个发行包（包含环境自带 pip）的版本和 wheel 许可声明见 PYTHON_LICENSE_INVENTORY.md。OpenCV 与 MediaPipe 的传递依赖同时引入 opencv-python 和 opencv-contrib-python，两者共享 cv2 命名空间。本轮测试通过，发布前仍需核对并固定依赖。
- 上游配置设置 qwen3:8b，Provider 另涉及 SDXL、InstantID 和 LTX。模型及检查点的具体发布来源、版本和条款待逐项核验。
- 快照的文件清单中未匹配到 .ttf、.otf、.safetensors、.onnx 或 .ckpt。系统字体和运行时外部模型仍在审计范围内。
- 上游 docs/identity_providers_licensing.md 标记 InstantID 工作流中的 InstantIDFaceAnalysis 会加载 InsightFace 权重。InsightFace 官方将代码列为 MIT，将官方预训练权重限制为非商业研究用途。实际使用的权重包仍需核对。 [InsightFace 官方许可](https://github.com/deepinsight/insightface#license)
- Media Remix 的 MediaPipe 检测器从上游安装文档指定的 Google 存储下载。文件 SHA-256 为 B4578F35940BF5A1A655214A1CCE5CAB13EBA73C1297CD78E1A04C2380B0152F。该模型的再分发条款待核实。 [上游安装文档](https://github.com/mne03005-png/OpenVideoStudio/blob/175da9960411fbe740932b0a08d57e32a4a36a18/docs/INSTALL.md)
- FFmpeg 发行包的构建选项和再分发条件、Edge TTS 服务条款、字体、示例素材及后续素材源仍待核对。

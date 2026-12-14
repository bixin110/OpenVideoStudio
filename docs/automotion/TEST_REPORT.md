# Phase 1 基线验证

日期：2026-12-14。上游提交：175da9960411fbe740932b0a08d57e32a4a36a18。

| 检查 | 结果 |
|---|---|
| Git HTTPS 浅克隆 | 失败，连接 github.com:443 超时 |
| Fork 克隆复测 | 使用 Git HTTP/1.1 重新克隆成功。完成全历史抓取，origin 和 upstream 已配置，本地 main 和 develop 关联远端 |
| 固定 SHA 源码归档下载及解压 | 成功，目录为 OpenVideoStudio-source |
| Python 3.13.1 使用 ast.parse 解析 studio 下的 Python 文件 | 成功，共 43 个文件 |
| FFmpeg 和 ffprobe | 从 npm Windows 归档分段下载并校验 SHA-512。FFmpeg 为 N-92722-gf22fcd4483，ffprobe 为 2023-02-13-git-2296078397。仅用于本轮 Windows 基线验证 |
| Python 依赖安装 | 初次下载 Gradio wheel 超时。按 PyPI 元数据分段下载并核对 SHA-256 后，使用 `python -m pip install --no-index --find-links <wheelhouse> -r OpenVideoStudio-source/studio/requirements.txt` 在 Python 3.13.1 独立环境完成安装。`pip check` 通过 |
| Windows 测试子集 | 在 studio 下使用现有 Python 3.13.1 和 pytest 9.2.0 执行 `python -m pytest tests/test_config_utils.py tests/test_identity.py -q -p no:cacheprovider`，20 项通过 |
| Windows 全量测试 | 依赖安装前出现 8 组导入错误。完成安装并加入媒体工具路径后，在 studio 下执行 `python -m pytest tests/ -q -p no:cacheprovider`，101 项通过，用时 15.98 秒 |
| FFmpeg 工具验证 | 用 testsrc2 和 sine 生成 MP4。ffprobe 核实 H.264 320×180、AAC、时长 2.000 秒。产物 SHA-256 为 B77082B41D6A130B01CB05B99AEDAF6A86C1E3691CF89BE19DC75683CB0FF30B |
| Windows 界面启动 | 从 studio 执行 `python app.py`。本机回环地址返回 HTTP 200，响应 76,925 字节 |
| 原版 Media Remix 渲染 | 执行 `python core/render.py <plan> --work-dir <dir> --out <mp4> --render-json <json> --config <toml>`。默认 h264_nvenc/p5 在本次取得的 2018 年 FFmpeg 上无法解析预设。改用单独的 TOML，设置 codec 为 libx264、preset 为 fast，原版代码完成视频转码和合成。ffprobe 确认 H.264 1920×1080、AAC、时长 1.040 秒。产物 SHA-256 为 58867CB122A261C322075418DCA3BD378F2818471135F503A4E107F3E8626994 |
| 默认 NVENC 渲染复测 | 复用本机已有的 Gyan FFmpeg/ffprobe 9.0.2 Essentials，搭配 RTX 5080 Laptop GPU 和驱动 617.42。用原版默认配置 h264_nvenc/p5 转码及合成成功。ffprobe 核实 H.264 1920×1080、AAC、时长 1.040 秒。产物 SHA-256 为 D4C2CAD9F0C94B7872448BC35F521D375BE5C25200A136384892D5A979AD17C7 |

完整 Git 克隆中以 FFmpeg 9.0.2 复跑全量测试，101 项通过，用时 9.55 秒。Edge TTS 7.4.2 使用 zh-CN-XiaoxiaoNeural 发起真实合成，ffprobe 测得音频时长 2.832 秒。Ollama 11434 和 ComfyUI 8188 端口均拒绝连接，依赖两者的完整创作链路未实跑。

## 本地模型服务复测

Ollama 0.40.21 与 ComfyUI 0.44.2 启动后，使用同一个中文儿童科普主题测试脚本、分镜、图像、配音和合成。

| 验证项 | 结果 |
|---|---|
| 原版 Ollama 脚本入口 | 执行 `python -m creative.pipeline <主题> --duration 15 --style 科普插画 --aspect 16:9 --language zh-CN --model qwen2.5:7b`，生成《蓝色的天空》两镜头脚本。模型 SHA-256 标识为 845dbda0ea48ed749caafd9e6037047aa19acfcfd82e704d7ca97d631a0b697e |
| 原版分镜入口 | 原版自动重试后仍拒绝输出，原因是第一镜头缺少有效的 video_motion_prompt。保留原始 run_state.json 和阶段日志 |
| 分镜诊断 | 临时验证脚本仅为分镜请求增加 Ollama format JSON Schema，并设 temperature=0。复用原版分镜生成与验证函数，使用同一模型和原脚本，得到两条经验证的分镜 |
| ComfyUI 静态图 | 本机缺少原版默认 RealVisXL_V5.0_Lightning_fp16.safetensors。通过上游 ComfyClient 和单独的 SD 1.5 文生图图谱，使用现有 majicmixRealistic_v7.safetensors 生成并解码 512×288 PNG。随后按两条分镜分别生成静态图 |
| 配音与字幕 | 通过原版 EdgeTTSProvider 和字幕函数，合成两条中文旁白并生成 ASS。ffprobe 测得两段音频分别为 4.920 秒和 6.936 秒 |
| 静态合成 | 用 FFmpeg 9.0.2 和 NVENC p5 将两张分镜静态图、两段真实旁白及 ASS 合成为 sky-static-integration.mp4。ffprobe 确认为 H.264 1280×720、AAC、11.880 秒，SHA-256 为 8101eadb32b20ec97fbfef55fa3de78bc3f5c287631ff1051b3f7d327c9d521d |

原版运行记录与诊断产物保存在本地 phase1-evidence/create_20261214_212130。诊断测试没有更改项目运行时源码或配置。原版默认 SDXL 图像入口尚未实测，视频合成使用静态图和 FFmpeg。本机 SD 1.5 权重的发布来源和许可仍待确认。诊断样片仅保存在本地，其中第二段旁白把蓝天的主要原因误归于水滴和尘埃，需经过事实校对才能作为科普成片使用。

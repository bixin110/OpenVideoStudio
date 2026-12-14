# Phase 1 基线验证

日期：2026-12-14。上游提交：175da9960411fbe740932b0a08d57e32a4a36a18。

| 检查 | 结果 |
|---|---|
| Git HTTPS 浅克隆 | 失败，连接 github.com:443 超时 |
| 固定 SHA 源码归档下载及解压 | 成功，目录为 OpenVideoStudio-source |
| Python 3.13.1 使用 ast.parse 解析 studio 下的 Python 文件 | 成功，共 43 个文件 |
| FFmpeg 和 ffprobe | 从 npm Windows 归档分段下载并校验 SHA-512。FFmpeg 为 N-92722-gf22fcd4483，ffprobe 为 2023-02-13-git-2296078397。仅用于本轮 Windows 基线验证 |
| Python 依赖安装 | 初次下载 Gradio wheel 超时。按 PyPI 元数据分段下载并核对 SHA-256 后，使用 `python -m pip install --no-index --find-links <wheelhouse> -r OpenVideoStudio-source/studio/requirements.txt` 在 Python 3.13.1 独立环境完成安装。`pip check` 通过 |
| Windows 测试子集 | 在 studio 下使用现有 Python 3.13.1 和 pytest 9.2.0 执行 `python -m pytest tests/test_config_utils.py tests/test_identity.py -q -p no:cacheprovider`，20 项通过 |
| Windows 全量测试 | 依赖安装前出现 8 组导入错误。完成安装并加入媒体工具路径后，在 studio 下执行 `python -m pytest tests/ -q -p no:cacheprovider`，101 项通过，用时 15.98 秒 |
| FFmpeg 工具验证 | 用 testsrc2 和 sine 生成 MP4。ffprobe 核实 H.264 320×180、AAC、时长 2.000 秒。产物 SHA-256 为 B77082B41D6A130B01CB05B99AEDAF6A86C1E3691CF89BE19DC75683CB0FF30B |
| Windows 界面启动 | 从 studio 执行 `python app.py`。本机回环地址返回 HTTP 200，响应 76,925 字节 |
| 原版 Media Remix 渲染 | 执行 `python core/render.py <plan> --work-dir <dir> --out <mp4> --render-json <json> --config <toml>`。默认 h264_nvenc/p5 在本次取得的 2018 年 FFmpeg 上无法解析预设。改用单独的 TOML，设置 codec 为 libx264、preset 为 fast，原版代码完成视频转码和合成。ffprobe 确认 H.264 1920×1080、AAC、时长 1.040 秒。产物 SHA-256 为 58867CB122A261C322075418DCA3BD378F2818471135F503A4E107F3E8626994 |

本轮实跑覆盖上游界面和 Media Remix 渲染。Ollama、ComfyUI 和外部 TTS 的完整创作链路未实跑。

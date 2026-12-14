# Phase 1 源码审计

状态：PARTIAL。基线为 mne03005-png/OpenVideoStudio 的 main，提交 175da9960411fbe740932b0a08d57e32a4a36a18，记录日期 2026-12-14。

GitHub REST API 确认提交并建立 Fork bixin110/OpenVideoStudio。已核实 main、develop、feature/phase-01-audit 均指向以上 SHA。Git HTTPS clone 在连接 github.com:443 时失败，随后从 codeload 获取该 SHA 的 ZIP，解压到 OpenVideoStudio-source。该目录没有 Git 历史，本地 upstream remote 待克隆后配置。

| 范围 | 已核对的入口 |
|---|---|
| 界面 | studio/app.py，Gradio demo.launch() |
| 创作 | studio/creative/pipeline.py，编排脚本、分镜、关键帧、视频片段、旁白和字幕，关键帧和片段支持 checkpoint |
| 剪辑与渲染 | studio/core/pipeline.py、render.py、audio.py，FFmpeg 合成和混音，创作链使用 ffprobe 获取实际时长 |
| 配置与 Provider | studio/config.toml、studio/.env.example、studio/providers/registry.py；Ollama、ComfyUI SDXL、InstantID、ComfyUI LTX、Edge TTS |
| 测试与 CI | studio/tests/；.github/workflows/ci.yml 在 Ubuntu 用 Python 3.11 和 3.12 安装依赖及 FFmpeg 后运行 pytest |
| 存储 | CreativeRunState 写入各运行目录的 run_state.json，阶段日志分别追加到 logs/<stage>.log，关键帧及片段按阶段保存。studio Python 源码未匹配到 sqlite、postgres 或 duckdb |

Windows 环境：Git 2.56.0.windows.4，Python 3.13.1，Node v24.24.0。初查 PATH 无 ffmpeg。运行记录见 TEST_REPORT.md。

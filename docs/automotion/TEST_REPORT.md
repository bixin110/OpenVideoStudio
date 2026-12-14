# Phase 1 基线验证

日期：2026-12-14。上游提交：175da9960411fbe740932b0a08d57e32a4a36a18。

| 检查 | 结果 |
|---|---|
| Git HTTPS 浅克隆 | 失败，连接 github.com:443 超时 |
| 固定 SHA 源码归档下载及解压 | 成功，目录为 OpenVideoStudio-source |
| Python 3.13.1 使用 ast.parse 解析 studio 下的 Python 文件 | 成功，共 43 个文件 |
| FFmpeg 和 ffprobe | 当前 PATH 中未找到 |
| Python 依赖安装 | 独立虚拟环境执行 `python -m pip install -r OpenVideoStudio-source/studio/requirements.txt`，结果待更新 |
| pytest、Gradio 启动、真实渲染 | 待验证。上游 CI 测试命令为在 studio 下运行 `python -m pytest tests/ -q` |

# Phase 1 基线验证

日期：2026-12-14。上游提交：175da9960411fbe740932b0a08d57e32a4a36a18。

| 检查 | 结果 |
|---|---|
| Git HTTPS 浅克隆 | 失败，连接 github.com:443 超时 |
| 固定 SHA 源码归档下载及解压 | 成功，目录为 OpenVideoStudio-source |
| Python 3.13.1 使用 ast.parse 解析 studio 下的 Python 文件 | 成功，共 43 个文件 |
| FFmpeg 和 ffprobe | 当前 PATH 中未找到 |
| Python 依赖安装 | 独立虚拟环境执行 `python -m pip install -r OpenVideoStudio-source/studio/requirements.txt`，停在 Gradio wheel 下载。另用 curl 下载，31,398,971 字节的 wheel 两次均在收到约 4–5 MB 后超时 |
| Windows 测试子集 | 在 studio 下使用现有 Python 3.13.1 和 pytest 9.2.0 执行 `python -m pytest tests/test_config_utils.py tests/test_identity.py -q -p no:cacheprovider`，20 项通过 |
| Windows 全量测试 | 在同一个现有环境执行 `python -m pytest tests/ -q -p no:cacheprovider`，收集阶段有 8 项导入错误，涉及 gradio、requests、cv2 等缺失依赖 |
| Windows 界面启动和真实渲染 | 待验证。FFmpeg 发行包通过 Gyan 和 BtbN 下载未完成。npm 归档的首次下载在收到约 4.6 MB 后超时 |

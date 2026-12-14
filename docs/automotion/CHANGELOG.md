# AutoMotion AI Studio 变更日志

## 2026-12-14

- 建立用户 Fork、稳定分支、集成分支和 Phase 1 审计分支。
- 记录上游固定提交、流程入口、Provider、LTX 调用路径和初步许可风险。
- 完成 Windows 依赖安装、全量单测、Gradio 启动和 CPU 渲染验证。记录默认 NVENC 预设兼容性问题。
- 恢复完整 Git 克隆。使用 FFmpeg 9.0.2 通过默认 NVENC 渲染，重新跑通 101 项测试，并验证在线中文语音合成。
- 增补 Ollama 和 ComfyUI 真机复测。记录原版分镜字段失败、结构化请求复测、静态图、逐镜头配音、字幕及最终渲染结果。

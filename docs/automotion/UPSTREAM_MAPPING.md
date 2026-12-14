# Phase 1 改造映射

状态：DONE，以下改造映射待验收。

| 动作 | 上游入口 | 目标 |
|---|---|---|
| 保留并验证 | creative/script.py、storyboard.py、narration.py、subtitles.py；core/render.py、audio.py | 复用脚本、分镜、音频、字幕与 FFmpeg 能力，核对各阶段输入输出 |
| 重构 | creative/pipeline.py、keyframes.py、clips.py；providers/registry.py | 稳定镜头 ID、按镜头路由、Provider 配置、检查点和局部重做 |
| 迁出生产链路 | config.toml 默认 comfyui_ltx；providers/registry.py、providers/video/comfyui_ltx.py、providers/_comfy_client.py；creative/clips.py、creative/pipeline.py；tests/test_creative_pipeline.py | 先理清 LTX 调用、共享 ComfyUI 功能、测试和文档依赖，再替换为程序动画、静态图、许可明确的视频及用户素材 |
| 新增 | 待定 | 动画代码隔离与验证、素材许可履历、可编辑工程、自动审片与局部返工 |
| 后期重构 | studio/app.py | 在稳定的编排接口上建设 React 工作台 |

LTX 链路从 config.toml 的 video 配置进入 registry，再由 creative/pipeline.py 和 clips.py 调用。ComfyUI 图使用 CheckpointLoaderSimple、LTX 类型 CLIPLoader、LTXVPreprocess、LTXVConditioning、LTXVImgToVideo 和采样器，最后通过 VAEDecode、CreateVideo、SaveVideo 输出片段。LTX 专用节点及两份权重见依赖许可审计。共享的 ComfyUI 图像能力列入保留范围。

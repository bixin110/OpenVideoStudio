# Phase 1 改造映射

状态：PARTIAL，以下为待验收方案。

| 动作 | 上游入口 | 目标 |
|---|---|---|
| 保留并验证 | creative/script.py、storyboard.py、narration.py、subtitles.py；core/render.py、audio.py | 复用脚本、分镜、音频、字幕与 FFmpeg 能力，核对各阶段输入输出 |
| 重构 | creative/pipeline.py、keyframes.py、clips.py；providers/registry.py | 稳定镜头 ID、按镜头路由、Provider 配置、检查点和局部重做 |
| 迁出生产链路 | config.toml 默认 comfyui_ltx；providers/registry.py、providers/video/comfyui_ltx.py、providers/_comfy_client.py；creative/clips.py、creative/pipeline.py；tests/test_creative_pipeline.py | 先理清 LTX 调用、共享 ComfyUI 功能、测试和文档依赖，再替换为程序动画、静态图、许可明确的视频及用户素材 |
| 新增 | 待定 | 动画代码隔离与验证、素材许可履历、可编辑工程、自动审片与局部返工 |
| 后期重构 | studio/app.py | 在稳定的编排接口上建设 React 工作台 |

本轮只标记了 LTX 相关源码及文档，完整模型、配置和图节点清单待审计。

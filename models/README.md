# 模型与多模态任务

按模型系列组织，而非按平台重复写同一模型。

```
models/
├── llm/           # Qwen、Llama、DeepSeek…
├── vlm/           # 视觉语言
├── audio/         # ASR、TTS
└── diffusion/     # 文生图 / 视频（如需要）
```

跨平台对比请放在 `benchmarks/`，此处保留 **模型特性、算子需求、量化敏感性** 等共性笔记。

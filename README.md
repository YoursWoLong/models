# InferForge

跨硬件平台的大模型 / 多模态 **推理优化、压缩部署与算子加速** 工程记录库。

覆盖瑞芯微、后摩、英伟达及其他国产算力平台；按 **平台 → 框架 → 模型/任务 → 算子/优化项** 组织开发与验证笔记。

## 仓库结构

```
InferForge/
├── platforms/      # 按芯片/厂商划分（RKNN、CUDA、自研 NPU SDK 等）
├── frameworks/     # 推理框架与工具链（TensorRT-LLM、ONNX Runtime、vLLM…）
├── models/         # 按模型系列与模态（LLM、VLM、ASR、TTS…）
├── ops/            # 自定义算子与 kernel 加速
├── benchmarks/     # 性能基线、对比实验与复现配置
├── deployments/    # 量化、剪枝、图优化、服务化部署案例
├── tools/          # 脚本、转换器、Profiling 辅助工具
├── docs/           # 通用规范与协作说明
└── templates/      # 开发记录 / Benchmark / 算子文档模板
```

## 快速开始

1. 在对应目录下新增记录（优先使用 `templates/` 中的模板）。
2. 性能数据请写明：**硬件、框架版本、模型精度、Batch、序列长度、测试方法**。
3. 大文件（权重、数据集）勿提交进 Git，使用 `.gitignore` 与外部存储链接。

详见 [docs/how-to-record.md](docs/how-to-record.md)。

## 平台索引

| 目录 | 说明 |
|------|------|
| [platforms/rockchip](platforms/rockchip/) | 瑞芯微 RKNN / RKNPU 等 |
| [platforms/houmo](platforms/houmo/) | 后摩芯片与工具链 |
| [platforms/nvidia](platforms/nvidia/) | CUDA / TensorRT / TRT-LLM 等 |
| [platforms/other](platforms/other/) | 昇腾、寒武纪、海光等扩展位 |

## 许可证

默认 **MIT**（见 [LICENSE](LICENSE)）。若引入第三方代码或模型权重，请在对应目录 `README` 中单独声明版权与许可。

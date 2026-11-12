# 如何撰写一条优化记录

## 1. 选模板

- 推理/部署优化 → `templates/optimization-record.md`
- 算子开发 → `templates/operator-dev.md`
- 性能对比 → `templates/benchmark-report.md`

## 2. 必填环境块

每条记录应包含：

| 字段 | 示例 |
|------|------|
| 平台 / SoC | RK3588、后摩 XX、A100 80GB |
| SDK / 驱动 | RKNN-Toolkit2 x.x、CUDA 12.x |
| 框架 | TensorRT-LLM 0.x、ONNXRuntime |
| 模型 & 精度 | Qwen2.5-7B、W4A16、FP16 |
| 输入规格 | context=4096, batch=1 |

## 3. 结果表述

- 写 **绝对指标**（latency ms、tokens/s、内存 MB）与 **相对基线**。
- 注明测试工具：`trtexec`、`rknn_benchmark`、自研脚本路径。

## 4. 附件与权重

权重、校准集、超大日志放在对象存储或内网盘，在文档中只留链接与 SHA256（如适用）。

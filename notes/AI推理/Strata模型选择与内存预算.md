# Strata 模型选择与内存预算

桌面版 RTX 5070 Ti 有 16 GB 显存，搭配 48 GB 系统内存时，选模型要先查推理引擎是否支持其架构，再分别估算显存、系统内存和磁盘占用。

## 这台机器适合哪些模型

以下是按 2026-12-03 的项目文档所做的容量估算，本次未在这套硬件上测试。[Niko1221/Strata 模型指南](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)

| 模型 | 可选量化包 | 选择依据 |
| --- | --- | --- |
| Qwen3.8-Flash-Next | 通用对话先试 `IQ2_XS`，优先生成速度可试 `Q2_0` | 专家权重分别约占 35.5 GB、34 GB 系统内存。官方建议另留约 10 GB 给操作系统和其他应用，两种都列入 48 GB 档。单独安装其中一款可按约 80 GB 空闲 SSD 空间预算。 |
| Qwen3.8-Flash-Next Coder | `IQ1_M` | 裁掉部分专家，留下的专家权重约占 23 GB 系统内存。适合代码任务，中文通用问答优先选保留全部专家的版本。 |
| Qwen3.6-35B-A3B | `UD-Q4_K_XL` 或 `UD-Q6_K_XL` | 官方建议系统内存分别约 32 GB、44 GB。前者给其他程序留下更多空间。 |
| Inkling-2-Mini | `SQ-15` | 模型文件约 14.35 GB，这一档针对 16 GB 显卡。 |

Flash-Next 是混合专家模型（MoE），每生成一个 token 只用到部分专家。Strata 把专家权重放在系统内存，其他权重放在 GPU，并把约 29 GB 的查找表留在 SSD。选更高精度时，`IQ3_XXS` 仅专家就需约 43 GB，在 48 GB 系统内存上较难留足运行空间。低内存模式可以从 SSD 读取更多权重，代价是速度下降。[权重放置与内存估算](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#will-it-fit)

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 预览本机方案 · `strata launch --plan --family qwen --model iq2_xs` | `strata launch --plan --family 家族 --model 量化包` | `--plan` 只显示计划，`--family qwen` 选 Flash-Next，`--model iq2_xs` 选量化包。 |
| 启动所选模型 · `strata launch --family qwen --model iq2_xs` | `strata launch --family 家族 --model 量化包` | 确认计划后省略 `--plan`，按交互提示启动。 |

## 同属 Qwen3.8，27B 能用吗

**Qwen3.8-27B 是稠密模型。** Strata 的支持列表列出的是 Qwen3.8-Flash-Next，两者架构不同。截至上面的查阅日期，运行 27B 的可选路径是 llama.cpp 加对应的 GGUF。[Qwen3.8-27B 模型卡](https://huggingface.co/Qwen/Qwen3.8-27B) · [用 llama.cpp 设置上下文与 GPU 层数](llama.cpp与Ollama本地推理.md#调整上下文权重放置和-kv-精度)

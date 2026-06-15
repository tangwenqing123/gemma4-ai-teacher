# Gemma 4 AI 教材教学助手

## 📖 项目简介

基于 **AMD 云服务器（ROCm）**，对 Google **Gemma 4 E4B-it**（4B 参数）模型进行 **LoRA 微调**，使用 4,000+ 条 AI 教材 QA 数据训练专精于 AI 知识的教学助手。

完整走通：**ModelScope 下载 → LoRA 微调 → 合并模型 → GGUF Q4_K_M 量化 → Ollama 本地部署** 全链路。

## 🛠 技术栈

| 环节 | 技术 |
|------|------|
| 训练环境 | AMD ROCm + PyTorch 2.10 |
| 模型下载 | ModelScope（国内镜像，无需 HF 登录） |
| 微调框架 | transformers + TRL + PEFT (LoRA r=16) |
| 量化 | llama.cpp GGUF Q4_K_M（14.9GB → 5.0GB） |
| 部署 | Ollama（本地 PC CPU 推理） |
| 数据 | 4,087 条 QA，覆盖 25 本 AI 教材 |

## 📊 训练结果

- 训练时间：约 1 小时（单卡 AMD GPU）
- Train Loss: 1.47
- 模型大小：5.0GB（4-bit 量化）

## 🎯 模型能力

微调后的模型在教材特有知识点上的回答显著优于基座模型，例如：

**Q：什么是策略网络？它在AlphaGo中的作用是什么？**

> 策略网络是 AlphaGo 架构中的核心组件之一，它负责根据当前棋盘局面直接预测下一手的落子位置。
> 简单来说，如果把围棋看作一次导航：策略网络就是 GPS 系统，它告诉你在当前位置应该往哪个方向走...
>
> 策略网络的作用可以概括为三个方面：
> 1. 解决搜索广度和深度的问题
> 2. 提高搜索效率（加速 MCTS）
> 3. 与价值网络的协同工作

## 🚀 快速部署

```bash
# 1. 下载 GGUF 模型
# 2. 创建 Modelfile
cat > Modelfile << 'EOF'
FROM ./gemma4-ai-teacher-q4_k_m.gguf
TEMPLATE """{{- if .System }}...{{ end }}..."""
PARAMETER temperature 0.7
PARAMETER stop "<end_of_turn>"
EOF

# 3. 导入 Ollama
ollama create gemma4-ai-teacher -f Modelfile

# 4. 测试
ollama run gemma4-ai-teacher "什么是反向传播算法？"
```

## 📝 数据集

4,087 条 QA 对，覆盖：
- 深度学习基础（CNN、RNN、Transformer）
- 强化学习（MDP、策略网络、AlphaGo）
- 自然语言处理
- 计算机视觉（超分辨率、图像分割）
- AI 通识（符号主义、统计主义）
- PyTorch / MXNet 框架实践

## 🏆 结营挑战

本项目参与 AMD 云服务器结营挑战，使用 AMD ROCm 平台完成大模型微调与部署全流程。

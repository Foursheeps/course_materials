# Session 1 调用接口说明

本节课主要涉及环境配置和国产大模型集成接口：

## 1. 包管理接口

使用 `pip` 安装 Python 依赖包：

```bash
pip install pydicom SimpleITK pyradiomics torch torchvision lifelines scikit-learn matplotlib seaborn pandas numpy
```

参数说明：

| 参数 | 说明 |
|------|------|
| `install` | 安装包命令 |
| 包名列表 | 需要安装的 Python 库 |

## 2. Claude Code 与 DeepSeek 大模型集成接口

Claude Code 是一个在终端运行的 AI 编程助手【518545060510697†L64-L65】。要将 Claude Code 切换为使用 DeepSeek 模型，需要在运行前配置一系列环境变量，将 Anthropic API 的终端点指向 DeepSeek 平台【518545060510697†L68-L83】。

### 关键环境变量

| 环境变量 | 说明 | 示例值 |
|----------|------|--------|
| `ANTHROPIC_BASE_URL` | API 基础 URL，指向 DeepSeek 的 Anthropic API 代理 | `https://api.deepseek.com/anthropic` |
| `ANTHROPIC_AUTH_TOKEN` | DeepSeek 平台生成的访问密钥 | `sk-xxxxxxxxxxxxxxxx` |
| `ANTHROPIC_MODEL` | 默认使用的模型名称 | `deepseek-v4-pro[1m]` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Opus 级别模型 | `deepseek-v4-pro[1m]` |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Sonnet 级别模型 | `deepseek-v4-pro` |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理模型 | `deepseek-v4-flash` |
| `CLAUDE_CODE_EFFORT_LEVEL` | 推理努力程度 | `max` |

### 示例配置（Linux/Mac）

```bash
# DeepSeek API 配置
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_deepseek_api_key_here
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
```

### 示例配置（Windows PowerShell）

```powershell
$env:ANTHROPIC_BASE_URL = "https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN = "your_deepseek_api_key_here"
$env:ANTHROPIC_MODEL = "deepseek-v4-pro[1m]"
```

### 启动 Claude Code

配置完成后，在项目目录下运行 `claude` 即可启动 Claude Code 并自动使用 DeepSeek 模型【518545060510697†L95-L99】：

```bash
cd your_project_directory
claude
```

## 3. GLM API 配置示例（可选国产大模型）

如需使用 GLM 模型，可参考以下配置：

```bash
export ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic
export ANTHROPIC_AUTH_TOKEN=your_glm_api_key_here
export ANTHROPIC_MODEL=glm-4
```

> **注意**：请在实验环境中使用自己的 API 密钥进行配置。API 密钥属于敏感信息，不要提交到代码仓库。

## 4. 环境变量验证

配置完成后，可在 Python 中验证环境变量：

```python
import os

# 检查环境变量
base_url = os.getenv('ANTHROPIC_BASE_URL')
api_key = os.getenv('ANTHROPIC_AUTH_TOKEN')
model = os.getenv('ANTHROPIC_MODEL')

print(f"Base URL: {base_url}")
print(f"Model: {model}")
print(f"API Key configured: {'*' * 8 if api_key else 'NOT SET'}")
```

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

Claude Code 可通过兼容 Anthropic API 的服务接入部分第三方或国产大模型。DeepSeek 官方文档提供了 Anthropic-compatible endpoint 示例；具体 endpoint、模型名和环境变量以官方文档当前版本为准。

### 关键环境变量

| 环境变量 | 说明 | 示例值 |
|----------|------|--------|
| `ANTHROPIC_BASE_URL` | API 基础 URL，指向 DeepSeek 的 Anthropic API 代理 | `https://api.deepseek.com/anthropic` |
| `ANTHROPIC_AUTH_TOKEN` | DeepSeek 平台生成的访问密钥 | `sk-xxxxxxxxxxxxxxxx` |
| `ANTHROPIC_MODEL` | 默认使用的模型名称 | `your_model_name_from_official_docs` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Opus 级别模型 | `your_model_name_from_official_docs` |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Sonnet 级别模型 | `your_model_name_from_official_docs` |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理模型 | `your_model_name_from_official_docs` |
| `CLAUDE_CODE_EFFORT_LEVEL` | 推理努力程度 | `max` |

### 示例配置（Linux/Mac）

```bash
# DeepSeek API 配置
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_deepseek_api_key_here
export ANTHROPIC_MODEL=your_model_name_from_official_docs
export ANTHROPIC_DEFAULT_OPUS_MODEL=your_model_name_from_official_docs
export ANTHROPIC_DEFAULT_SONNET_MODEL=your_model_name_from_official_docs
export CLAUDE_CODE_SUBAGENT_MODEL=your_model_name_from_official_docs
export CLAUDE_CODE_EFFORT_LEVEL=max
```

### 示例配置（Windows PowerShell）

```powershell
$env:ANTHROPIC_BASE_URL = "https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN = "your_deepseek_api_key_here"
$env:ANTHROPIC_MODEL = "your_model_name_from_official_docs"
```

### 启动 Claude Code

配置完成后，在项目目录下运行 `claude` 启动 Claude Code。是否成功接入 DeepSeek/GLM 取决于当前官方文档、账号权限和本地配置：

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

---
name: medical-image-env-setup
description: Configure and verify the Python environment, course data files, and LLM API settings for the medical imaging agent course. Use when working on Session 01 environment setup, dependency checks, data availability checks, or DeepSeek and GLM API configuration.
---

# Session 01: 环境配置与数据可用性

## 使用方式

- 先调用 `setup_environment` 检查医学影像分析依赖是否可用。
- 再调用 `check_data_availability` 确认课程示例数据是否存在。
- 需要接入国产大模型时，调用 `configure_llm_api` 生成或验证 API 配置。
- 返回结果应包含 `success` 字段，便于后续智能体流程判断是否继续执行。

## Skill: `setup_environment`

### 描述

该技能用于在医学影像智能体中自动配置和验证实验环境，确保所有必要的 Python 依赖包已正确安装，并可被后续技能调用。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `verbose` | boolean | 是否输出详细日志，默认为 False |

### 输出

返回一个对象（或 JSON 字典），包含以下字段：

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | boolean | 环境配置是否成功 |
| `python_version` | string | Python 版本号 |
| `packages` | dict | 各依赖包的安装状态和版本 |
| `missing_packages` | list | 缺失的包列表 |

### 实现思路

```python
import importlib
import sys

def setup_environment(verbose=False):
    required_packages = [
        'pydicom', 'SimpleITK', 'radiomics',
        'torch', 'lifelines', 'sklearn',
        'matplotlib', 'pandas', 'numpy'
    ]

    result = {
        "success": True,
        "python_version": sys.version,
        "packages": {},
        "missing_packages": []
    }

    for pkg_name in required_packages:
        try:
            module = importlib.import_module(pkg_name)
            version = getattr(module, '__version__', 'installed')
            result["packages"][pkg_name] = {"status": "ok", "version": version}
            if verbose:
                print(f"✓ {pkg_name}: {version}")
        except ImportError:
            result["packages"][pkg_name] = {"status": "missing", "version": None}
            result["missing_packages"].append(pkg_name)
            result["success"] = False
            if verbose:
                print(f"✗ {pkg_name}: NOT installed")

    return result
```

---

## Skill: `check_data_availability`

### 描述

该技能用于检查医学影像数据文件是否存在，为后续数据读取和处理做准备。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `data_dir` | string | 数据目录路径 |
| `image_file` | string | 图像文件名，默认为 'img.nrrd' |
| `mask_file` | string | 掩码文件名，默认为 'msk.nrrd' |

### 输出

返回一个对象（或 JSON 字典），包含以下字段：

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `data_dir_exists` | boolean | 数据目录是否存在 |
| `image_exists` | boolean | 图像文件是否存在 |
| `mask_exists` | boolean | 掩码文件是否存在 |
| `image_path` | string | 图像文件完整路径 |
| `mask_path` | string | 掩码文件完整路径 |

### 实现思路

```python
import os

def check_data_availability(data_dir, image_file='img.nrrd', mask_file='msk.nrrd'):
    img_path = os.path.join(data_dir, image_file)
    msk_path = os.path.join(data_dir, mask_file)

    return {
        "data_dir_exists": os.path.exists(data_dir),
        "image_exists": os.path.exists(img_path),
        "mask_exists": os.path.exists(msk_path),
        "image_path": img_path,
        "mask_path": msk_path
    }
```

---

## Skill: `configure_llm_api`

### 描述

该技能用于在智能体中配置国产大模型 API 环境变量，支持 DeepSeek、GLM 等多种国产大模型。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `provider` | string | 大模型提供商，可选 'deepseek' 或 'glm' |
| `api_key` | string | API 密钥 |
| `model_name` | string | 模型名称 |

### 输出

返回配置状态字典。

### 实现思路

```python
import os

def configure_llm_api(provider='deepseek', api_key=None, model_name=None):
    configs = {
        'deepseek': {
            'base_url': 'https://api.deepseek.com/anthropic',
            'default_model': 'your_model_name_from_official_docs'
        },
        'glm': {
            'base_url': 'https://open.bigmodel.cn/api/anthropic',
            'default_model': 'glm-4'
        }
    }

    if provider not in configs:
        raise ValueError(f"Unsupported provider: {provider}")

    config = configs[provider]
    model = model_name or config['default_model']

    os.environ['ANTHROPIC_BASE_URL'] = config['base_url']
    if api_key:
        os.environ['ANTHROPIC_AUTH_TOKEN'] = api_key
    os.environ['ANTHROPIC_MODEL'] = model

    return {
        "provider": provider,
        "base_url": config['base_url'],
        "model": model,
        "api_key_set": api_key is not None
    }
```

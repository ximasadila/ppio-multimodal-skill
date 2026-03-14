# ppio-multimodal-skill

PPIO 多模态能力 Skill，支持文生图、文生视频、TTS 等功能。

适配 OpenClaw、Claude Code、Cursor、Gemini CLI 等主流 Agent。

## 快速开始（30秒）

### 1. 安装 Skill

```bash
npx skills add PPIO/ppio-multimodal-skill --skill ppio-multimodal -y -g
```

### 2. 配置 API Key

```bash
mkdir -p ~/.ppio && echo '{"api_key": "你的Key"}' > ~/.ppio/config.json
```

> 获取 Key：https://ppio.com/settings/key-management

### 3. 重启 Agent

```bash
# OpenClaw
pkill -HUP -f "openclaw-gateway"

# 其他 Agent 请手动重启
```

### 4. 开始使用

直接对话即可：

```
生成一张可爱的猫咪图片
```

## 支持的功能

| 说 | 效果 |
|-----|------|
| "生成一张猫咪图片" | 文生图 |
| "把这张图转成油画风格" | 图片编辑 |
| "生成一段海浪视频" | 文生视频 |
| "让这张图动起来" | 图生视频 |
| "把这段话转成语音：你好" | TTS |
| "识别这段录音" | STT |

## 默认模型

| 功能 | 模型 |
|------|------|
| 文生图 | Seedream 5.0 Lite |
| 图片编辑 | Seedream 5.0 Lite |
| 文生视频 | Vidu Q3 Pro |
| 图生视频 | Vidu Q3 Pro |
| TTS | MiniMax Speech 2.8 Turbo |
| STT | GLM ASR |

## 配置方式

支持三种配置方式（按优先级）：

1. **配置文件**（推荐）：`~/.ppio/config.json`
2. **环境变量**：`export PPIO_API_KEY="你的Key"`
3. **直接传参**：在消息中带上 Key

## 目录结构

```
skills/
└── ppio-multimodal/
    ├── SKILL.md              # Skill 定义
    ├── agents/
    │   └── openclaw.yaml     # Agent 配置
    └── references/
        ├── api-reference.md  # API 参考
        ├── examples.md       # 使用示例
        └── test-cases.md     # 测试用例
```

## 链接

- 官网：https://ppio.com
- 定价：https://ppio.com/pricing
- 获取 Key：https://ppio.com/settings/key-management
- API 文档：https://docs.ppio.com

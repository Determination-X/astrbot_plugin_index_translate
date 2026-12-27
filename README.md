# astrbot_plugin_index_translate

[![AstrBot](https://img.shields.io/badge/AstrBot-%3E%3D4.16-blue)](https://github.com/AstrBotDevs/AstrBot)
[![version](https://img.shields.io/badge/version-0.3.0-green)]()

调用 **[bilibili/Index-Translate](https://github.com/bilibili/Index-Translate)** 免费公开 API 的 AstrBot 翻译插件。

免鉴权、无需 API Key、不需要本地部署模型，直接打官方公开接口。

---

## 功能

| 场景 | 用法 |
| --- | --- |
| 文本翻译 | `/tr 这是一句话` |
| 临时指定语言 | `/tr ja 这是一句话` |
| 引用消息翻译 | 引用任意消息后只发 `/tr` |
| 引用图片翻译 | 引用一张图后只发 `/tr` |
| 直接发图 | 图片配一句 `/tr`（或引用带图消息再发 `/tr`） |
| 语音翻译 | 引用一条语音后发 `/tr`，转文字 → 翻译 → 可选 TTS 念回来 |
| 指令别名 | `/翻译 hello world` / `/译 hello world` |

- 长文本按段落自动切段（默认 900 字）逐段翻译后拼接，避免被 `max_tokens` 截断
- 三档模型可选：`Index-Translate-35B-A3B`（旗舰）/ `9B`（均衡）/ `2B`（极速）
- 支持 30+ 目标语言，配置里改默认值，指令里可临时覆盖

指令格式：`/tr [语言代码] [正文]`。首个参数为已支持的语言代码时指定目标语言，否则全部参数作为正文，使用配置的默认语言。省略正文时翻译引用消息或附带媒体。语言代码不区分大小写。

## 安装

1. 在 AstrBot 的插件管理里从本仓库安装，或直接把整个目录丢进 `data/plugins/`
2. 装依赖：`pip install -r requirements.txt`（其实 AstrBot 已自带 `httpx` 和 `Pillow`，这步可选）
3. 系统装 `ffmpeg`（语音翻译要用 `ffprobe` 读时长）：`apt install -y ffmpeg` / `brew install ffmpeg`
4. 重载插件（新装插件需要走安装流程，热重载拉不起未注册的插件）
5. 在插件配置里按需改 `target_lang` / `model`

## 配置

| 配置项 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `target_lang` | string | `zh` | 默认目标语言代码（`zh` / `en` / `ja` / `ko` …） |
| `model` | string | `Index-Translate-35B-A3B` | 模型档位 |
| `max_tokens` | int | `1024` | 单次生成上限 |
| `chunk_chars` | int | `900` | 长文分段长度，`0` 表示不分段 |
| `timeout` | int | `90` | 单次请求超时（秒） |
| `api_base` | string | `https://index-translate.bilibili.com/v1` | API 地址，自建可改 |
| `show_usage` | bool | `false` | 是否在结果后附耗时/用量 |
| `voice_translate` | bool | `true` | 语音翻译总开关 |
| `asr_api_base` | string | 空 | 语音转文字的接口地址（OpenAI 兼容） |
| `asr_api_key` | string | 空 | 语音转文字的 API Key |
| `asr_model` | string | `qwen3-asr-flash` | 语音转文字的模型名 |
| `voice_auto` | bool | `false` | 直接发语音就自动翻（不用配「翻译」） |
| `voice_reply` | bool | `true` | 译文用 TTS 语音回一遍 |

## 图片翻译

官方 2026-10-10 起，Index-Translate 全系列（2B / 9B / 35B-A3B）原生支持端到端图文翻译：
视觉编码器直接投影到语义空间，不需要任何外部 OCR 工具链。

插件做法就是把图转成 base64 data URL 丢给模型，直接拿回译文文字。图片最长边超过 2048px 时
会用 Pillow（如果装了）缩一下再发，符合官方建议的 512~2048px 区间。


## 语音翻译

> **注意：语音翻译目前只实测过 `qwen3-asr-flash`（阿里云 MaaS 网关），其它 ASR 模型 / 服务未经验证，需自行测试。**

语音转文字有两条路（见下方说明），TTS 走 AstrBot 里已加载的 TTS provider。

1. 引用一条语音消息，发 `/tr`
2. 用会话绑定的 STT provider 把语音转成文字
3. 交给 Index-Translate 翻译
4. 先发文字译文，再用 TTS provider 合成一段语音发出来（`voice_reply` 可关）

想让它听到语音就自动翻，打开 `voice_auto`（默认关，免得群里聊着聊着被打断）。

语音转文字有两种走法：

1. 插件自己配 `asr_api_base` + `asr_api_key` + `asr_model`，直接打 OpenAI 兼容的 ASR 接口（推荐，实测阿里云 MaaS 网关用 `qwen3-asr-flash` 可通）
2. 留空则会退回用 AstrBot 里绑定的 STT provider


TTS 走 AstrBot 里绑定的那个（如 `gemini_tts`）。

## 目录结构

```
astrbot_plugin_index_translate/
├── main.py             入口：Star 类、消息路由、翻译主体
├── voice.py            语音、音频（ASR → 翻译 → TTS），mixin
├── helpers.py          公共常量与纯函数（语言表、prompt、图片转 data URL、分段）
├── _conf_schema.json   配置定义
├── metadata.yaml       插件元信息
├── requirements.txt    依赖
└── README.md

```
语音用 mixin 拆出去，方法仍挂在同一个 `self` 上，所以 `self._voice_flow()` 这类调用不用改。

## 日志

运行日志写到 AstrBot 规范位置，不落插件自身目录：

```
data/plugin_data/astrbot_plugin_index_translate/plugin.log
```

- 超过 2MB 自动轮转为 `plugin.log.1`
- **只记长度、状态、结果和错误码，不记录用户消息、ASR 识别结果、译文等原文内容**
- 想看的更细可以开 AstrBot 自身的日志文件

## 原理

请求格式与官方 `call_api.py` 一致：

```http
POST https://index-translate.bilibili.com/v1/chat/completions
Content-Type: application/json
User-Agent: Index-Translate-Client/1.0

{
  "model": "Index-Translate-35B-A3B",
  "messages": [{"role": "user", "content": "请将以下文本翻译为英语，直接输出翻译结果，不要进行任何解释。\n\n<原文>"}],
  "temperature": 0.0,
  "max_tokens": 1024,
  "stream": false,
  "chat_template_kwargs": {"enable_thinking": false}
}
```

两个关键点：

- **必须关掉 thinking**（`chat_template_kwargs.enable_thinking = false`），否则模型会输出思维链，把译文顶掉
- 返回可能带 `<think>` 包裹，插件里会二次剥离

图片翻译走多模态：`content` 传数组，`image_url.url` 用 base64 data URL。

## 注意

- 这是**公开免费接口**，稳定性、限流、可用性都由上游决定，不保证 SLA，别拿去跑重要业务
- 翻译文本、图片及语音识别结果会发送至配置的翻译服务；默认 B 站 API 未提供 ZDR 承诺，数据留存期限及训练用途未明确。请勿提交个人、敏感或机密信息，引用他人消息前请取得同意。
- 翻译指令由 AstrBot 原生命令系统注册，唤醒方式和前缀遵循 AstrBot 全局配置（语音自动翻译可选且默认关闭）。语音 ASR/TTS 可能另行发送数据至配置的服务商。
- 指令与正文之间使用空格；示例以 `/` 为唤醒前缀。
- 请遵守上游项目的使用条款

## 致谢

- [小鲸鱼（gyx5019）](https://github.com/gyx5019/astrbot_plugin_index_translate) —— 原版插件作者

- [bilibili/Index-Translate](https://github.com/bilibili/Index-Translate) —— 模型与公开 API

## License

MIT

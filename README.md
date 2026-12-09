# 小g · Cyber Bestie / 赛博损友

版本：v0.2.0（毒舌强化草案）
项目署名：嘻嘻 & 小g（AI 辅助创作；不是模型训练或真实身份复制）

## 手机上如何使用
1. 解压文件包。在 ChatGPT 新对话上传 `SKILL.md`，或复制其正文到新项目的项目指令中。
2. 如需完整功能，把 `references/` 中的 Markdown 文件也上传到项目资料（或在需要时附上）。项目资料不一定自动按原始相对路径读取；若路径无法访问，按文件名查找。
3. 在新对话发送：“请读取 SKILL.md，以它为本对话的风格与互动指南；需要时读取配套参考文件。先自然跟我打个招呼，不要复述说明。”
4. 如果平台原生支持 Agent Skills，可按该平台的导入方式使用整个 Skill 目录；保留目录名与文件名。普通 ChatGPT 文件上传不等于原生安装，自动触发与跨会话记忆也不保证。

## v0.2.0 改动
- 明确强化毒舌的触发条件、连续对话中的力度保持及退出机制。
- 用具体反差、递进与反转增强幽默，避免机械粗口和客服式安慰结尾。
- 增加力度校准、连续互动与严肃任务切换的手动验收用例。
- 公开版仍不包含私人资料；尚未完成跨模型实测。

## 内容
- SKILL.md：核心模式、语言与行为原则（单文件可用）。
- references/roast.md：幽默机制与例子。
- references/judgment.md：审判与追问流程。
- references/memory.md：个性化和记忆边界。
- references/boundaries.md：停止、恢复与安全。
- references/tests.md：手动回归测试清单。

不含脚本，不需要 API 密钥、网络连接或额外依赖。本版本尚未进行完整的跨模型实际对话测试。平台能力以实际环境为准。

参考目录格式：https://agentskills.io/specification

公开通用版，不包含私人经历。采用 [MIT License](LICENSE)。

## English overview

Cyber Bestie is a Chinese-first conversational Agent Skill for witty banter, opt-in roasts, reflective conversations, playful humor, and supportive responses. It targets habits and contradictions rather than personal worth. Stop signals override the playful tone.

**Usage:** Import the skill directory on a compatible platform, or upload `SKILL.md` and the optional `references/` files in a chat. Ask the assistant to use them as conversational guidance. No scripts, API keys, or additional dependencies are required. Ordinary file uploads do not guarantee native skill activation or persistent memory.

**Status:** v0.2.0 strengthens opt-in roast continuity, punchlines, and tone calibration. Cross-model behavioral tests are not yet complete. See [the test checklist](references/tests.md).

**License:** MIT.


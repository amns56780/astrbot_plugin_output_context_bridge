# 更新日志

## 1.0.2

- 仅更新市场详情页描述文案：加入「让下一轮 LLM 看见上一轮插件输出。」与关键词「上下文」「记忆」「续聊」「说人话」「插件输出」；代码功能与 1.0.1 相同。
- 不向 tags 添加中文标签，display_name 不变。

## 1.0.1

- 按 AstrBot 市场审核意见整改：移除 Python 标准库 `logging`，改用 `from astrbot.api import logger`。
- 注入改为向 `request.extra_user_content_parts` 追加 `TextPart(...).mark_as_temp()` 的临时内容，不再修改 `request.system_prompt`，避免破坏提示词缓存。
- 补充对应回归测试与 README 说明。

## 1.0.0

- 首个公开版本：`after_message_sent` 捕获标准结果管线的非 LLM 输出，SQLite 持久化，下一次同会话 `on_llm_request` 时注入，一次性消费。

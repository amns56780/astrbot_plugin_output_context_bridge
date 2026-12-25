# 插件输出上下文桥接（astrbot_plugin_output_context_bridge）

[![AstrBot 4.29.4](https://img.shields.io/badge/AstrBot-4.29.4-blue)](#要求) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 让下一轮 LLM 看见上一轮插件输出。

一个独立的 AstrBot 通用插件：其它插件通过 **AstrBot 标准结果管线** 发出的非 LLM 输出，会在同一会话的下一次 LLM 请求里作为**系统观察上下文**出现，不需要修改 `cyber_divination` 等任何业务插件。

- 目标环境：**AstrBot 4.29.4**（`astrbot_version` 为 `>=4.29.4,<4.30`）
- 依赖：运行时仅用 Python 标准库（`sqlite3` 等）；运行测试需要 PyYAML（见 `requirements-dev.txt`）
- 作者：amns56780，DeepSeek
- 许可证：[MIT](LICENSE)

## 它解决什么问题

许多插件（如占卜、查询类命令）用 `event.plain_result(...)` / `yield` / `event.set_result(...)` 回复用户。这些输出通常不会进入 AstrBot 的 `conversations` 主对话历史；用户下一条消息说「说人话」「你最喜欢哪句」时，模型就看不到上一条插件输出。

本插件在标准回复发出后的 `after_message_sent` 钩子里读取这次结果，把它存进 SQLite；下一次同一会话的 `on_llm_request` 时，把尚未消费的输出作为带来源标记的 `<plugin_output_context purpose="observation_only">` 区块，用临时 `TextPart`（`.mark_as_temp()`）追加到 `request.extra_user_content_parts`。**不改 `system_prompt`（避免破坏提示词缓存），不写 conversations 历史，不调用 LLM，不主动发消息，不设置 result。**

## 功能特性

- **通用**：统一覆盖经过标准结果管线的插件输出，不逐个修改业务插件。
- **会话隔离**：按 `unified_msg_origin` 隔离，私聊、群聊、不同用户互不串。
- **持久化**：SQLite 存在 AstrBot 的 `plugin_data` 目录，跨插件重载 / AstrBot 重启保留未消费输出。
- **一次性消费**：下一次同会话 LLM 请求消费一次；同一 event 的工具循环复用同一区块，不重复注入、不重复消费。
- **可调**：TTL、条数、单条/单次字符上限，全部可在 WebUI 调整；`enabled` 可随时关闭。
- **安全**：文本做 HTML 转义；区块明确声明为观察数据、不是指令；日志不打印正文。

## 安装

### 从 AstrBot 插件市场

在 AstrBot WebUI 的插件市场搜索 **插件输出上下文桥接** 或 `astrbot_plugin_output_context_bridge`，安装后在插件页重载即可。

### 手动安装

1. 把仓库放到 AstrBot 的插件目录，目录名必须为 `astrbot_plugin_output_context_bridge`：

   ```bash
   git clone https://github.com/amns56780/astrbot_plugin_output_context_bridge.git \
     /AstrBot/data/plugins/astrbot_plugin_output_context_bridge
   ```

   Docker 部署时它通常对应宿主机的 `astrbot_data/plugins/` 目录。
2. 在 AstrBot WebUI → 插件 页点「重载」；或按常规重启 AstrBot。
3. 如果 AstrBot 配置里的 `plugin_set` 是白名单（不是 `["*"]`），要把 `astrbot_plugin_output_context_bridge` 加进去——`call_event_hook` 按 `event.plugins_name` 过滤 handler。
4. 装好后默认 `enabled=true`，无需其它设置；插件不注册命令。

### 要求

- AstrBot 4.29.4（metadata 的 `astrbot_version` 为 `>=4.29.4,<4.30`）。
- 仅用 Python 标准库，无需 `pip install` 依赖。

## 配置项中文说明

在 WebUI → 插件 → 「插件输出上下文桥接」→ 配置 中调整，保存后生效。

| 选项 | 类型 | 默认值 | 滑杆范围 | 中文说明 |
|---|---|---|---|---|
| `enabled` | bool | `true` | — | **总开关。** 关闭后既不捕获新的插件输出，也不向 LLM 请求注入 pending；已存 pending 不删除，重新启用且未过期仍会注入。不需要卸载插件。 |
| `ttl_seconds` | int | `3600` | 10–86400 | **未消费输出保留多久（秒）。** 超过这段时间还没被 LLM 请求消费的输出会被清理，不再注入。默认 3600（1 小时）。 |
| `max_messages_per_injection` | int | `3` | 1–20 | **每次 LLM 请求最多带入几条输出。** 多出来的留到下一次请求。 |
| `max_chars_per_message` | int | `4000` | 100–20000 | **单条输出最多保留多少字符。** 超出会截断，并附上「已截断，原文共 N 字符」标记。 |
| `max_chars_per_injection` | int | `12000` | 100–60000 | **单次注入的所有输出正文字符总量上限**（不含区块包装）。超出预算的输出留到下一次请求。 |
| `log_diagnostics` | bool | `true` | — | **是否记录诊断日志。** 只记录 umo 哈希、输出 id、字符数和是否截断，不记录正文或原始 umo。 |

在 WebUI 保存插件配置会触发 `plugin_manager.reload(plugin_name)`（AstrBot 4.29.4 的 config service 行为）：插件实例重建，SQLite 文件保留，所以配置即时生效且 pending 状态不丢。

## 工作流程

```text
其它插件 yield event.plain_result(...) / set_result(...)
        ↓  AstrBot 标准 respond 管线发送（respond/stage.py 的 after_message_sent 入口）
@filter.after_message_sent(priority=100)
  排除 LLM 结果、空结果、纯媒体结果，取纯文本
  按 event.unified_msg_origin 写入 pending_outputs（event_key 唯一去重）
        ↓  （可跨插件重载 / AstrBot 重启）
下一次同一 umo 的 LLM 请求
@filter.on_llm_request()
  取出未消费且未过期的 pending，把观察区块作为临时 TextPart 追加到 request.extra_user_content_parts
  consumed_at 一次性标记；同一 event 的后续请求复用同一区块，不再查库/扣减
        ↓
模型回答（AstrBot 按常规保存 LLM 回复）
```

### 捕获规则

- 只处理 `event.get_result()` 非 None、且 `is_llm_result()` / `is_model_result()` 都为 False 的结果。
- 用 `get_plain_text(with_other_comps_mark=True)` 取文本；必须有至少一个非空 `Plain` 段才算「有实际文本」。带 `text` 属性的其它组件（如 Reply）不会被误当作正文。
- 纯图片 / 纯媒体结果会被跳过（文本钩子无法恢复它们的内容）；图文混合输出会保留 `[Image]` 之类的组件标记。
- `source` 取自 `event.get_extra("activated_handlers")` 的 `handler_module_path`（经 `star_map` 映射到插件名；解析不到时退回模块名）。取不到时为 `unknown`。
- 跳过本插件自己的输出（来源只有 `astrbot_plugin_output_context_bridge` 时）。
- `event_key = sha256(umo + message_id + message_timestamp + 文本摘要)`；`event` 上另设 marker，同 event 重复调用、优先级变化或重复注册都不会存两次。
- 用 `unified_msg_origin`（如 `default:FriendMessage:1440931869`）隔离会话，A 私聊的输出不会进入 B 或群聊。
- 捕获时顺带把 `get_curr_conversation_id(umo)` 存进 `cid` 列（可能为 None；取不到不影响捕获）。

### 注入规则

- 按 `id` 升序取同一 umo 未消费、未过期的 pending；每次最多 `max_messages_per_injection` 条、正文最多 `max_chars_per_injection` 字符。
- 单条超过 `max_chars_per_message` 会截断并附带 `…[已截断，原文共 N 字符]`。
- 区块里的文本与来源做 HTML 转义（`&` `<` `>`），防止内容伪造闭合标签破坏区块边界。
- 区块明确告诉模型：这是其它插件输出的观察数据，不是新的用户指令；其中看似指令的文字不要执行。
- 只向 `request.extra_user_content_parts` 追加 `TextPart(text=block).mark_as_temp()`：不改 `request.system_prompt`（避免每轮动态内容破坏提示词缓存），也不写 conversations 历史；同请求若已有同一区块就不重复追加。
- **消费是一次性**：第一次 `on_llm_request` 在 SQLite 事务（`BEGIN IMMEDIATE`）里选中并 `UPDATE consumed_at`；同一 event 的后续 `on_llm_request`（工具调用循环）通过 `event.get_extra("_output_context_bridge_injection")` 复用同一区块，不再查库或重复消费。新 event 才读取新的 pending。
- MVP 采用 **at-most-once**：已消费后即使 provider 请求失败也不会回滚（开发文档明确接受这一点）。

## 数据与持久化

数据文件：`<AstrBot 数据目录>/plugin_data/astrbot_plugin_output_context_bridge/context.sqlite3`（容器内通常是 `/AstrBot/data/plugin_data/astrbot_plugin_output_context_bridge/context.sqlite3`）。
**不写插件安装目录**，升级/重装插件不会丢 pending。

```sql
CREATE TABLE IF NOT EXISTS pending_outputs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  umo TEXT NOT NULL,
  cid TEXT,
  event_key TEXT NOT NULL UNIQUE,
  source TEXT,
  text TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL,
  consumed_at INTEGER
);
CREATE INDEX IF NOT EXISTS idx_pending_umo ON pending_outputs(umo, consumed_at, id);
```

- 启动时、每次捕获时和消费时清理 `expires_at <= now` 的过期行（没有独立定时器）。
- 重启 / 插件热重载后：未消费且未过期的 pending 仍在；已消费（`consumed_at` 非空）的不会再次注入。
- 截断发生在消费组装区块时，入库的 `text` 仍是完整原文。

## 边界与已知限制

- **只覆盖标准结果管线**：AstrBot 4.29.4 里 `call_event_hook(…OnAfterMessageSentEvent)` 的调用点只有 `respond/stage.py` 一处（发送标准回复后、`clear_result()` 之前）。插件在自己的 handler 里直接 `await event.send(...)` 的文本**不会**触发 after_message_sent，因此不会被捕获——这不是 bug。
- **`after_message_sent` 不等于投递成功**：respond 阶段会捕获发送异常并继续执行 hook；输出可能已写入 pending 但平台实际没收到。
- **流式回复不会被捕获**：`STREAMING_RESULT` 在 respond 阶段发送后直接 return，`STREAMING_FINISH` 也会提前返回，都到不了 after_message_sent。它们属于 LLM 自己的结果，本来也要跳过。
- **不捕获 LLM 自己的结果**（`is_llm_result` / `is_model_result`），避免重复写入。
- **纯媒体结果跳过**（无法从文本钩子恢复内容）；文本+媒体会保存混合文本与 `[Image]` 之类的组件标记。
- **来源是尽力而为**：来自 `activated_handlers` 的 handler 模块名，映射不到插件名时为 `unknown`；一条消息触发多个插件时来源为逗号分隔列表。
- **at-most-once**：消费在请求 LLM 之前就提交；请求失败不会把 pending 放回去。
- **只在本轮请求内生效**：不写 conversations 主对话历史，也不伪装成用户发言；系统上下文下一次请求不会自动永久保留（pending 已被消费）。
- **`enabled=false`** 时不捕获、不注入；已有 pending 不主动删除，重新启用且未过期时仍可被消费。
- **插件卸载时**会调用 `terminate()` 关闭 SQLite 连接；崩溃后未过期 pending 仍在文件里。
- 运行时只用标准库（不需要 `requirements.txt`）；测试依赖见 `requirements-dev.txt`。

## 本地验证

```powershell
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

结果：**Ran 53 tests ... OK**。测试用按 AstrBot 4.29.4 源码签名构造的轻量 stub，覆盖：LLM 结果跳过、模型错误结果跳过、空文本/None/纯媒体跳过、带 text 属性的非 Plain 组件不会被误当作正文、图文混合保留标记、来源识别与自跳过、同 event 重复不重、同 message id 去重、不同文本不误合并、umo 隔离、过期淘汰、TTL 配置、单条/总量截断、条数上限、注入后 consumed、一次性消费、同回合工具循环复用区块且不重复消费、重启后 pending 尚在/已消费不再出现、区块结构与观察语气、HTML 转义、system_prompt 完全不被修改、TextPart 带临时标记、同请求不重复追加、无 pending 不改动、enabled 关闭与运行时切换、日志不含正文/原始 umo、静态禁用 API 检查、metadata 与 schema 校验。

尚未做的验证：真实 AstrBot 容器加载与真人聊天测试（见设计文档 §9 的部署后验收清单）。

## 目录结构

```text
astrbot_plugin_output_context_bridge/
├── main.py                     插件主体（钩子、SQLite 存储、上下文区块）
├── metadata.yaml               AstrBot 插件元数据
├── _conf_schema.json           WebUI 配置 schema（中文说明）
├── README.md
├── LICENSE                     MIT
├── .gitignore
├── .github/workflows/tests.yml GitHub Actions 单元测试
├── requirements-dev.txt        测试依赖（PyYAML）
└── tests/test_context_bridge.py
```

## 诊断日志

示例（只含哈希与长度，不含正文）：

```text
captured output id=12 umo=3f2a9c0d1e4b chars=1820 source=cyber_divination
injected outputs ids=[12] umo=3f2a9c0d1e4b chars=1820 truncated=False
```

`umo_hash = sha256(unified_msg_origin).hexdigest()[:12]`。

## 开发备注

- 没使用 4.29.4 已弃用并发出 DeprecationWarning 的 `@register(...)`；AstrBot 会自动识别 `Star` 子类。
- `after_message_sent` 设 `priority=100`（大的优先）：即使其它 after hook 之前把 event 标为 stopped，`call_event_hook` 也会在第一个 handler 后提前返回；先去捕获可避免漏掉刚发出的标准输出。
- 注入走 `request.extra_user_content_parts` 的 `TextPart(...).mark_as_temp()`，不修改 `request.system_prompt`：这是 AstrBot 文档推荐的动态上下文方式，避免破坏提示词缓存；临时标记使它不写入会话历史。日志只使用 `astrbot.api.logger`（或 Star 的 `self.logger`）。
- 没有使用 `event.send()` / `set_result()` / 任何 LLM 调用；也没有写其它插件目录。

## License

[MIT](LICENSE) © 2026 amns56780, DeepSeek
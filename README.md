# 蔗糖的消息防抖~

> **把用户没说完的话攒在一起再交给模型。图片也算话。**

这是一个 **AstrBot 消息防抖与合并插件**（当前版本 **v1.0.4**，已验证 AstrBot 4.30.5，MIT 许可）。同一个用户短时间内连发的消息，不再各触发一次独立回复，而是合并成一次模型请求。纯文字可以零等待，图文混发则留出一个可配置的缓冲窗口。

## 项目来源与维护

| 角色 | 账号 | 说明 |
|---|---|---|
| 原作者 | [SucRoseZT](https://github.com/SucRoseZT) | 插件创意、原始实现、v1.0.0～v1.0.3 及 MIT 许可；原仓库见 [SucRoseZT/astrbot_plugin_sugar_debounce](https://github.com/SucRoseZT/astrbot_plugin_sugar_debounce) |
| 当前 fork 维护者 | [RitsuYi](https://github.com/RitsuYi) | 维护本仓库，补充兼容性修复与维护文档；**不是原作者** |

本仓库是从原作者的仓库 fork 出来的独立维护分支，目前维护的是 **v1.0.4**。插件的名字、历史设计和原始代码仍归原作者；`LICENSE` 保留原作者署名，`metadata.yaml` 的 `author` 也保留 `SucRoseZT`。使用中遇到本 fork 版本的问题，可以[在本仓库提 Issue](https://github.com/RitsuYi/astrbot_plugin_sugar_debounce/issues)。上游原仓库是否合入修复，以其发布情况为准。

## 功能概览

- **文字连发合并**：`我想买个` + `机械键盘` → 只回复一次，模型看到的是两行文本。
- **图片参与防抖**：图 + 文字、图 + 图、图 + 图 + 文字都按用户发送顺序组装成一条消息。
- **引用回复参与合并**：被引用内容转成文字说明，被引用的图片抽取出来交给模型。
- **不污染唤醒判定**：不再注册通配正则命令处理器；通过等待 LLM 请求钩子捕获，配合对核心 follow-up 捕获点的兼容包装。
- **取消重生成**：上一轮还没发出回复时，新消息到达会取消旧请求，用合并后的完整内容重新请求模型。

## 兼容性

| AstrBot 版本 | 状态 | 说明 |
|---|---|---|
| 4.30.5 | **已验证** | 对照 v4.30.5 源码，离线跑过真实调度器、事件总线、Agent 运行时与插件回调的回归：连续两条消息最终只交付一条合并回复 |
| 4.30.x | 接口对齐，未逐一实测 | 4.30 新运行时把捕获函数改为 `(event, active_turn=None)`；本次只实测 4.30.5 |
| 4.29.x | 保留旧签名兼容，未实测 | 旧接口只有 `event` 单参；本次只核对了上游签名，没有在该版本上运行端到端测试 |
| 其他版本 | 未声明已验证 | `metadata.yaml` 的 `>=4.25,<5` 沿用自上游版本声明，不等于逐版本实测；4.25～4.28 请先在自己的环境验证 |

本次验证范围是**离线真实 AstrBot 4.30.5 核心 + 模拟 LLM 响应**，没有连接真实聊天平台、真实模型服务或你的线上数据，也未逐项实测图片、引用、流式输出。升级生产环境前建议先在测试实例中试跑自己的消息场景。

## 安装与启用

1. 确认 AstrBot 为兼容版本。本 fork 的兼容修复从 v1.0.4 开始。
2. 在 AstrBot 插件市场或插件管理页安装本插件，或把本仓库放到 AstrBot 的 `data/plugins/astrbot_plugin_sugar_debounce/` 目录。
3. 重载插件或重启 AstrBot。插件没有额外的 Python 第三方依赖，`requirements.txt` 为空；只需要 AstrBot 自身的运行环境。
4. 在插件配置中确认「启用消息防抖」已开启（默认开启），然后向机器人连发两条普通消息，观察日志中是否出现 `合并第 N 条消息，已重置在途请求`，以及最终是否只有一条回复。

### 本地 ZIP 安装与覆盖升级

本 fork 发布独立的离线安装包 `astrbot_plugin_sugar_debounce-1.0.4.zip`（不提交到 Git，放在本仓库目录旁的 `E:\c++\` 下；下载后文件名可能带版本后缀）。包内只有一个顶层目录 `astrbot_plugin_sugar_debounce/`，包含运行插件所需的全部文件，不包含 `.git`、缓存或本地配置。

1. 打开 AstrBot Web 管理面板，在插件管理的上传/本地安装入口选择这个 ZIP（不同版本界面的按钮文字可能不同，接口为 `/api/plugin/install-upload`）。AstrBot 会在服务端校验包内元数据及兼容版本范围，不需要手工解压。
2. **全新安装**：上传后等待插件管理页显示 v1.0.4 且已启用，然后按上面的方法连发消息验证。
3. **覆盖已有版本**：保持原插件的 `astrbot_plugin_sugar_debounce` 目录名，不要先卸载旧版，直接把新 ZIP 上传安装。AstrBot 4.30.5 会识别出同名已安装插件，先终止旧实例、备份旧代码，再用新包替换同目录代码并重新加载；不会因为旧版是原作者仓库安装的就新建第二个插件。
4. 覆盖安装完成后确认插件详情显示 **v1.0.4**。AstrBot 4.30.5 的覆盖流程保留插件配置目录和 `plugin_data` 下的缓存/数据；本次已在隔离环境中用真实安装器验证从 v1.0.3 覆盖到 v1.0.4。仍建议升级前自行备份 AstrBot 的 `data` 目录，旧版 AstrBot 的安装器行为未做同等实测。
5. 校验安装包（可选）：包旁的 `.sha256` 文件只包含 SHA-256 和文件名，可在 PowerShell 中用 `Get-FileHash -Algorithm SHA256 .\astrbot_plugin_sugar_debounce-1.0.4.zip` 对比。发布包是 `main` 某个已提交版本的源码快照，版本以包内 `metadata.yaml` 为准。

**不要同时开启两个防抖/合并插件。** 例如本插件与 `astrbot_plugin_message_merger` 都会改写 `message_str` 并取消在途 pipeline，同时启用会互相干扰。

## 合并规则

| 用户发送 | 合并后的结果 |
|---|---|
| 文字 + 文字 | `我想买个` + `键盘` → `我想买个\n键盘` |
| 图 + 文字 | 组件链 `[Image, Plain]`，文本保留配文 |
| 图 + 图 | 组件链 `[Image, Image]`，无文字时使用引导语 |
| 图 + 图 + 字 | 按到达顺序组合图片与文字组件 |
| 纯图 | 文本填入 `image_only_prompt`（默认「看看这个」） |
| 引用图 / 引用文字 + 补充 | 引用降级为 `[引用 昵称：内容（附图）]` 说明；被引用图片抽出来参与合并，过长文字截断到 80 字 |

图片占位符（如 `[图片]`）会从文本中剥掉，避免和真实图片重复。引用参与合并由 `merge_reply` 控制，默认开启。

## 两种节奏：零等待与图片缓冲

- **纯文字，`debounce_ms` 默认 `0`**：首条立刻进入模型。后续消息在上一轮尚未交付回复时到达，会取消上一轮并合并重生成。因此「只回一次」指最终只交付一条回复，不保证只发起一次模型请求。
- **含图片，`image_debounce_ms` 默认 `1000`**：首条是图片时多等一段时间，让用户把配文打出来。设 `0` 表示不额外等待，图文可能更容易分成两次回复。

## 配置说明

所有配置都在 AstrBot 的插件配置页修改，默认值以 [_conf_schema.json](_conf_schema.json) 为准。

### 开关与节奏

| 配置项 | 默认 | 作用 |
|---|---|---|
| `enabled` | 开 | 插件总开关 |
| `debounce_ms` | `0` | 纯文本静默窗口（毫秒）。`0` 为零等待；设 `300~800` 会等用户打完再发，但首条回复变慢 |
| `image_debounce_ms` | `1000` | 含图消息的缓冲窗口（毫秒） |
| `merge_images` | 开 | 图片是否参与合并；关闭后退回纯文本合并，带图消息放行 |
| `merge_reply` | 开 | 引用回复是否参与合并；关闭后引用消息放行 |
| `merge_after_tool` | 开 | 上一轮调过 LLM 工具、但尚未发出回复时是否仍允许合并；关闭则退回「调过工具就不合并」 |
| `image_only_prompt` | `看看这个` | 只有图片、没有文字时的提示词，避免空 prompt |

### 合并上限

| 配置项 | 默认 | 作用 |
|---|---|---|
| `max_messages` | `8` | 一次最多合并几条；`0` 为不限 |
| `max_images` | `9` | 一次最多合并几张图；`0` 为不限 |
| `max_chars` | `4000` | 合并文本上限；`0` 为不限 |

超过上限时不再并入当前 burst，而是另起一轮；是否仍会取消上一轮取决于上一轮的输出与工具状态。

### 前缀与群聊范围

| 配置项 | 默认 | 作用 |
|---|---|---|
| `ignore_prefixes_enabled` | 开 | 是否让命令前缀消息直接放行 |
| `ignore_prefixes` | `["/", "!"]` | 不参与合并的命令前缀列表；以这些开头的消息交给核心命令处理 |
| `required_prefixes_enabled` | 关 | 群聊只合并带指定前缀或 @ 机器人的消息；私聊不受影响 |
| `required_prefixes` | `[]` | 群聊允许合并的前缀列表；`required_prefixes_enabled` 开启时生效 |

## 不会合并的情况

- 上一轮已经发出最终回复，或已经开始流式输出；
- 上一轮调过工具且 `merge_after_tool` 关闭；
- 加入新消息后会超过 `max_messages`、`max_images`、`max_chars` 中的限制（该消息另起一轮）；
- 消息以 `ignore_prefixes` 中的前缀开头，且 `ignore_prefixes_enabled` 开启；
- 消息包含 `Record`、`Forward`、定位等不适合并入当前合并链的组件（`Reply` 由 `merge_reply` 控制）；
- 不同会话或不同发送者不会合并：会话键包含统一消息来源、群/私聊范围与发送者 ID。

## 图片缓存与清理

原消息被取消后，平台侧的临时图片文件可能被清理。插件会在收到图片时先复制到自己的缓存目录：

- 默认路径：AstrBot 数据目录下的 `plugin_data/astrbot_plugin_sugar_debounce/media/`；
- 按内容哈希命名，同一张图片不会重复保存；
- 清理在后续消息到来时触发，并受节流间隔限制；清理按缓存文件的修改时间判断，超过 15 分钟的文件可能被删除。缓存不是长期图床，不要手动把需要永久保留的图片只存放在这里。

如果数据目录不可用，插件会退回自身目录下的 `data_fallback/media/`，该目录已在 `.gitignore` 中忽略。

## 与 AstrBot 核心 follow-up 的关系

AstrBot 的核心会在机器人回复期间把用户后续发来的消息收成 follow-up（追加输入）。如果核心抢先接走这些消息，本插件的防抖就看不到它们。本插件通过以下方式协调：

- 用 `on_waiting_llm_request` 钩子捕获确实要进入 LLM 的消息，**不再注册通配正则**，避免污染核心的唤醒判断；
- 对核心内部的 `try_capture_follow_up` 做一层兼容包装：同会话仍有活跃防抖 burst 时返回 `None` 让核心先让路；否则原样转发参数和返回值；
- 新消息到达并取消旧请求时，给旧事件设置 `agent_stop_requested`，通知核心停止旧执行，并兼容旧版核心的让路判断；插件自身的 `stale` 标记用于丢弃旧回合的结果。

**v1.0.4 的修复点**：AstrBot 4.30.5 调用 `try_capture_follow_up(event, active)`，旧版插件的第二个参数 `_original=original` 被 `active` 覆盖，导致 `None(event)` 抛出 `TypeError: 'NoneType' object is not callable`。现在包装器用闭包保留原函数，签名改为 `wrapped(event, *args, **kwargs)` 并透传参数，既兼容 4.29.x 的单参调用，也不丢弃 4.30.x 的 `active_turn`。

> 这是对内部函数的兼容包装，不是 AstrBot 的公开插件扩展点。后续 AstrBot 若再次调整捕获函数签名或执行模型，插件可能需要继续适配；请不要把这里的版本号当成长期保证。完整修复过程见 [CHANGELOG.md](CHANGELOG.md)。

## 常见问题与排查

### 升级 4.30.5 后出现 `TypeError: 'NoneType' object is not callable`

旧版 v1.0.3 的包装器会被 4.30.5 传入第二个位置参数，从而在转发时把 `None` 当成原函数调用。请确认实际加载的是本仓库 **v1.0.4**，并重载插件或重启 AstrBot；如果日志里仍是旧版，检查 AstrBot 的插件目录是否仍指向旧文件。

### 连发消息还是各回各的

先看上一轮是否已经发出回复或开始流式输出。本插件只合并尚未交付回复的消息；如果已进入下一轮，后续消息会独立处理。然后确认没有同时启用另一个消息合并插件，并查看日志里是否出现「已接管 follow-up 捕获点」和「合并第 N 条消息」。

### 想让纯文字也等一会儿再发

把 `debounce_ms` 设为 `300~800`，用户停手后再进模型；`0` 是首条立即发送、后续到达时取消重生成，所以首字延迟更低，但模型调用次数可能更多。

### 只想合并纯文字

关闭 `merge_images`。带图消息会按核心正常流程处理，不会再与文字合并；这不能保证图文只回一次。

### 日志里出现 `Captured follow-up message` 但没有「合并」

这通常表示消息已经被核心作为追加输入接走，没有进入本插件的防抖窗口。确认版本是 v1.0.4 且日志里有「已接管 follow-up 捕获点」；如果仍然存在，请附上 AstrBot 版本、插件版本、是否流式、是否为图片/引用消息以及完整日志，到本仓库 Issue 反馈。

## 项目结构与维护入口

| 路径 | 用途 |
|---|---|
| [main.py](main.py) | 插件实现：事件捕获、防抖状态、图片快照、合并请求、follow-up 兼容包装 |
| [_conf_schema.json](_conf_schema.json) | AstrBot 配置页的表单定义与默认值 |
| [metadata.yaml](metadata.yaml) | 插件元数据、版本号、声明的 AstrBot 版本范围、仓库地址 |
| [CHANGELOG.md](CHANGELOG.md) | 各版本改动记录，包含 v1.0.4 修复说明 |
| [LICENSE](LICENSE) | MIT 许可，保留原作者版权声明 |
| `requirements.txt` | 插件额外依赖，目前为空 |

### 维护约定

- 发布代码改动时同步更新 `metadata.yaml`、`main.py` 的 `@register` 版本号和 `CHANGELOG.md`；README 中未实测的兼容范围不要标成「已验证」。
- 本 fork 维护者提交时使用已关联到 [RitsuYi](https://github.com/RitsuYi) 的 GitHub 身份；原作者署名继续保留在 `metadata.yaml` 和 `LICENSE` 中。GitHub 的仓库 Contributors 是平台统计，更新可能滞后，单次提交是否归到账号以提交页的头像和账号链接为准。
- 变更 AstrBot 核心兼容逻辑时，优先补充离线回归，至少覆盖旧签名转发、新签名透传、活跃 burst 让路与最终只交付一条回复。
- 本地 ZIP 应从已提交的代码树导出，不要把 `.git`、`data/`、`data_fallback/`、`__pycache__/`、`*.log` 或任何配置/凭据打进发布包。覆盖安装验证至少包括：从旧版真实安装、ZIP 重装后版本与运行实例更新、旧版独有文件被移除、插件配置和 `plugin_data` 保留。

## 许可与致谢

- 原始插件及当前衍生代码遵循 [MIT License](LICENSE)，版权声明为 `Copyright (c) 2026 SucRoseZT`。
- 感谢原作者 [SucRoseZT](https://github.com/SucRoseZT) 的设计、实现与持续维护；感谢 AstrBot 项目提供的插件框架。
- 本 fork 的维护由 [RitsuYi](https://github.com/RitsuYi) 负责，版本改动见 [CHANGELOG.md](CHANGELOG.md)。

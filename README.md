# XGO-Duck 原厂情绪表情扩展（`microduck_emotions` 13 项移植版）

将 [`pollen-robotics/microduck_emotions`](https://github.com/pollen-robotics/microduck_emotions) 中的 **13 项原厂情绪表情**（除 `play_dead` 装死外全部移植）适配到 **XGO-Duck（Arduino UNO Q / `xgoduck_runtime_arduino` `v0.3.9`）** 的独立开源资源包与 **AI Agent 自动接入套件**。

> **核心特性**
> - **13 项原厂情绪**：12 项站立表情 + 1 项坐姿表情 `devastated`（伤心大哭），含 13 份头颈 4 轴 + 34 号嘴部同步关键帧与 16 份 48 kHz 原厂合成音色鸭叫 WAV。
> - **完全独立、按需合并**：不绑定任何自定义 ONNX 技能或其他个人魔改；无论你的小鸭是官方原版 `v0.3.9` 还是已魔改版，都可由 AI Agent 做最小增量合并，不覆盖原有功能。
> - **双端触发 & 安全防呆**：支持网页控制页独立按钮、语音/MCP `PlayEmotion` 工具、仅推理（`shadow`）卸力试听预览、推摇杆随时打断、以及音画同步延时热调。

---

## 快速接入（推荐直接交给 AI Agent）

### 方式 A：直接把本仓库链接交给 AI Agent（最省事）

打开 [AI_AGENT_INSTALL_PROMPT.md](./AI_AGENT_INSTALL_PROMPT.md)，把分隔线内的全部提示词复制发给你的 AI Agent（Antigravity / Claude Code / Codex / Cursor / OpenCode 等），并告诉它你的小鸭局域网 IP。提示词已包含 [GitHub 仓库地址](https://github.com/mmluankoko/xgoduck-microduck-emotions)。

AI Agent 会自动完成：**拉取本仓库 → 检查你的板端版本与现有改动 → 备份原板端代码 → 最小增量合并 → 本地语法与素材自检 → 请你确认扶稳卸力后推送重启 → 只读验收**。

### 方式 B：先 Clone 到本地再接入

```bash
git clone https://github.com/mmluankoko/xgoduck-microduck-emotions.git
```

然后将本目录路径与 [AI_AGENT_INSTALL_PROMPT.md](./AI_AGENT_INSTALL_PROMPT.md) 中的提示词一并发送给你的 AI Agent。

---

## 仓库目录结构

```text
.
├── README.md                        # 本说明文档
├── AI_AGENT_INSTALL_PROMPT.md       # ⭐ 可直接发给 AI Agent 的一键接入提示词
├── LICENSE                          # Apache-2.0 开源协议（上游 microduck_emotions）
├── .gitignore
├── .gitattributes
├── code/
│   ├── custom_emotions.py           # 100% 独立的纯标准库情绪管理模块
│   └── INTEGRATION_REFERENCE.md     # 基于官方 v0.3.9 的逐文件纯净集成参考手册
└── emotions_pack/
    ├── manifest.json                # 13 项情绪清单与音画同步延时配置
    ├── keyframes/                   # 13 份头颈 4 轴 + 34 号嘴部关键帧 JSON
    └── sounds/                      # 16 份 48 kHz 原厂合成音色 WAV（含多变体）
```

---

## 已收录的 13 项原厂情绪表情

| 键名（`name`） | 中文名 | 姿势 | 时长 | 音效文件 | 表现特点 |
| --- | --- | --- | --- | --- | --- |
| `yes` | 点头赞同 | 站立 | 1.5s | `yes.wav` | 点头一下 + 降调肯定鸭叫 |
| `yes_fast` | 干脆点头 | 站立 | 1.5s | `yes_fast.wav` | 短促干脆点头 + 短叫 |
| `no` | 摇头拒绝 | 站立 | 1.8s | `no_a/b/c.wav` | 摇头 + 3 种否定音色轮播 |
| `mmh` | 嗯？疑惑 | 站立 | 2.0s | `mmh.wav` | 歪头停顿 + 上扬疑惑闷叫 |
| `defiant` | 傲娇不服 | 站立 | 2.2s | `defiant.wav` | 昂头挑衅 + 短促不服叫声 |
| `curious` | 好奇探头 | 站立 | 3.0s | `curious.wav` | 左顾右盼探头 + 好奇音调 |
| `laugh` | 开心大笑 | 站立 | 3.0s | `laugh.wav` | 仰头抖嘴连续哈哈笑 |
| `excited` | 兴奋激动 | 站立 | 3.4s | `excited.wav` | 高频欢快抬头摆动 + 兴奋鸭叫 |
| `angry` | 生气暴躁 | 站立 | 2.6s | `angry_a/b.wav` | 低头冲前瞪人 + 2 种发怒音色轮播 |
| `mock` | 嘲笑调侃 | 站立 | 2.6s | `mock.wav` | 歪头得意抖嘴嘲笑 |
| `impatient` | 不耐烦 | 站立 | 2.6s | `impatient.wav` | 烦躁晃头催促 |
| `sad` | 委屈难过 | 站立 | 8.2s | `sad.wav` | 缓缓低头垂颈 + 委屈长叹 |
| `devastated` | 伤心大哭 | **坐姿** | 10.2s | `devastated.wav` | 自动切入坐姿后低头张嘴哭泣，播完保持坐姿 |

> **未纳入项说明**：原版 `play_dead`（装死）需要双足整机向后仰躺并起身，实机摔碰风险较高，故本仓库未纳入。

---

## 日常使用与参数微调

- **网页控制页**：打开 `http://<BOARD_IP>:9527/`，在模式区下方即可看到 **「情绪表情（原厂音色）」** 卡片，一键触发全部 13 项表情，随时可点 **「停止表情」** 或推摇杆打断。
- **卸力试听**：在 **仅推理（Inference only）** 且舵机卸力状态下点击按钮，仅播放声音并预览目标角，**绝不会自动给舵机上力**。
- **坐姿表情 `devastated`**：站立（`policy`）或已坐姿下均可触发；站立触发会自动坐下并开始哭泣，播完保持坐姿，点击 **「站起（Stand）」** 即可起身。
- **语音 / MCP 触发**：接入后自动向语音助手注册 `PlayEmotion` 工具，可直接通过语音对话调用。
- **微调音画对齐延时**：如需调整嘴部动作相对声音的提前/滞后，可在板端修改 `<AppRoot>/data/custom_emotions/manifest.json` 顶部的 `codec_motion_delay_ms`（默认 `500` ms，语音在线 Codec）或 `offline_motion_delay_ms`（默认 `80` ms，离线 ALSA），修改后在舵机卸力态调用 `POST http://<BOARD_IP>:9527/api/emotions/reload` 即可热重载生效。

---

## 安全提醒

1. 任何刷入代码或重启 App 操作前，请务必**扶稳小鸭并确认舵机处于卸力状态**（`off` 或 `shadow` 且 `enabled=false`）。
2. 首次测试任何站立/坐姿表情时，请在平坦桌面/地面上近身看护，并随时准备点击 **「舵机卸力（Torque off）」**。
3. 本仓库不包含任何密码、Token 或设备私有配置；接入时请勿将 SSH 密码或 Wi-Fi 密码提交到公开仓库。

---

## 开源致谢与协议

- 情绪关键帧原型与原厂音色 WAV 改编自 [**pollen-robotics/microduck_emotions**](https://github.com/pollen-robotics/microduck_emotions)，遵循 **Apache License 2.0**（详见 [LICENSE](./LICENSE)）。
- 适配目标平台为官方开源运行时 [**LuwuDynamics/xgoduck_runtime_arduino**](https://github.com/LuwuDynamics/xgoduck_runtime_arduino)（基于 `v0.3.9` 验证通过）。

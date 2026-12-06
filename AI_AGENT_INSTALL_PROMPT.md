# 给 AI Agent 的一键接入提示词（GitHub 版，直接复制发送）

> **使用方式**：把下方分隔线内的内容复制发给你的 AI Agent（Antigravity / Claude Code / Codex / Cursor / OpenCode 等），将 `<你的小鸭 IP>` 换成实机的局域网 IP。如果已克隆仓库，也可以直接告诉 Agent 本地目录路径。

---

请帮我把 `https://github.com/mmluankoko/xgoduck-microduck-emotions` 中的 **16 项情绪表情包（12 项站立、1 项坐姿 `devastated`、3 个装死变体，共 19 份 WAV）** 完整接入我的 **XGO-Duck（Arduino UNO Q）** 板端 Runtime。

我的小鸭局域网 IP 是：`<你的小鸭 IP>`（如果还没告诉你 SSH 登录方式，请先问我）。

### 一、获取与查阅资源

- 如果我提供的是 GitHub 仓库链接，请先用 `git clone` 将其拉取到当前工作区的一个独立子目录（例如 `xgoduck-microduck-emotions/`）；如果我提供的是本地路径，直接读取即可。
- 核心文件清单：
  - `emotions_pack/`：已整理好的 16 项情绪素材（`manifest.json`、`keyframes/*.json`、`sounds/*.wav`）
  - `code/custom_emotions.py`：100% 独立的纯标准库情绪管理模块，可直接放入板端 `python/custom_emotions.py`
  - `code/play_dead.patch`：在已接入基础情绪逻辑的 Runtime 中合并三版装死控制与触发限制
  - `code/INTEGRATION_REFERENCE.md`：基于官方 `v0.3.9` 的逐文件纯净集成参考手册（含所有关键接口、状态机与防竞态要点）
  - `LICENSE`：上游 `pollen-robotics/microduck_emotions` 的 Apache-2.0 协议

### 二、必须严格遵守的安全红线

1. **绝不覆盖我已有的其他修改（Merge-first）**：
   - 先检查我本地/板端现有的 Runtime 代码与版本（默认板端路径通常为 `/var/lib/arduino-app-cli/releases/xgoduck-ai-0-3-9-unoq`，请先实测确认）。
   - 如果我已经改过其他功能（例如自定义动作、参数调整、前端改动等），**必须对照 `code/INTEGRATION_REFERENCE.md` 做最小增量合并**，严禁盲目覆盖我原本的功能！
2. **先备份再改动**：
   - 推送任何改动到板端前，必须先在板端（以及本机）备份当前的 `python/` 和 `assets/` 为 `.tar.gz` 并记录 SHA-256，确保随时可一键回滚。
3. **舵机与硬件安全红线**：
   - 任何部署、重启 App 或热重载前，必须先检查 `http://<BOARD_IP>:9527/api/status` 确认小鸭处于**卸力状态**（`mode` 为 `off` 或 `shadow` 且 `enabled == false`），并**先让我确认“已扶稳且舵机卸力”**后再执行重启！
   - 自动化验收阶段**只能发只读 GET 请求**（`/api/version`、`/api/status`、`/api/emotions`、`/api/voice/status`），**严禁**擅自发送任何上力、运动、标定或触发舵机的 POST 请求。
4. **凭据保密**：
   - 严禁把 SSH 密码、sudo 密码、Wi-Fi 密码或 Token 写入代码、日志文件或直接打印在聊天记录里。

### 三、请按以下 6 步执行

1. **探查现状**：
   - 阅读 `code/custom_emotions.py` 和 `code/INTEGRATION_REFERENCE.md`。
   - 确认我的小鸭 IP、SSH 连接方式、板端 Runtime 实际路径与当前版本，并检查板端现有代码是否已有其他自定义改动。
2. **拉取基线并做备份**：
   - 打包备份板端当前的 `python/` 和 `assets/`（保留日期与 SHA-256），确认备份完整可用。
3. **代码增量合并**：
   - 将 `code/custom_emotions.py` 加入板端 `python/custom_emotions.py`。
   - 严格参考 `code/INTEGRATION_REFERENCE.md`，将纯情绪逻辑逐文件合并到：
     - `python/duck_sound.py`
     - `python/voice_process.py`
     - `python/controller.py`
     - `python/motion_access.py`
     - `python/main.py`
     - `python/duck_thing.py`
     - `assets/index.html` 与 `assets/app.js`（记得刷新 `app.js?v=...` 查询参数避免浏览器旧缓存）
   - 基础动作合并后，按参考手册的「装死动作接入」检查并合并 `code/play_dead.patch`。已装旧版情绪包时从这一步升级。保留原有的定制功能和配置。
4. **本地静态检查与单元测试**：
   - 对所有修改后的 `.py` 文件运行 `py_compile` 检查语法零错误；
   - 校验 `emotions_pack/manifest.json` 与所有 `keyframes/*.json` 均为合法的无 BOM UTF-8 JSON；
   - 用 `CustomEmotionManager` 本地加载 `emotions_pack/`，确认加载出 **16 项表情、`errors == {}`**，`devastated.sit == True`，三个装死条目的 `has_fall_stages == True`，以及所有 WAV 均可正常解码为 16-bit mono PCM。
5. **确认卸力后推送部署并重启**：
   - 在推送与重启 App 前，先向我确认小鸭已扶稳且处于舵机卸力状态；
   - 原子推送 `emotions_pack/` 到板端 `<AppRoot>/data/custom_emotions/`，并同步合并后的 `python/` 与 `assets/` 文件；
   - 保持文件权限与属主为 `arduino:arduino`，重启 XGO-Duck App 容器/服务。
6. **只读验收与交付**：
   - 只读检查：
     - `GET http://<BOARD_IP>:9527/api/emotions`：确认返回 **16 个表情**，`errors == {}`，三个装死条目的 `push_knee_deg == 45.0`；
     - `GET http://<BOARD_IP>:9527/api/status`：确认包含 `custom_emotions`（16 项）、`custom_emotion`、`emotion_ready`、`seated_emotion_ready`；
     - `GET http://<BOARD_IP>/api/voice/status`：确认语音进程正常启动（无崩溃/报错）。
   - 验收完成后告诉我：
     1. 备份文件位置与回滚命令；
     2. 如何在控制页 `http://<BOARD_IP>:9527/` 用「仅推理（卸力）」试听全部表情，通过语音 `PlayEmotion` 触发基础 13 项，以及如何在软垫上从网页手动测试装死；
     3. 如果觉得音画对齐略早或略晚，如何微调 `data/custom_emotions/manifest.json` 中的 `codec_motion_delay_ms`（默认 `500` ms）并在卸力态热重载生效。

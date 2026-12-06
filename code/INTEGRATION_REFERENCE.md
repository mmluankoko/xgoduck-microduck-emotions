# XGO-Duck 原厂情绪表情（`microduck_emotions`）纯净集成参考手册

本手册面向 AI Agent 与开发者，说明如何在 `xgoduck_runtime_arduino` `v0.3.9` 接入 16 项情绪。第二节接入基础 13 项，第三节在同一套基础逻辑上接入三版装死。

> **设计原则**：
> - **完全独立**：不依赖任何自定义 ONNX 技能、策略覆写或额外插件。
> - **按需合并（Merge-first）**：若目标小鸭已有其他个性化修改，请对照下文逐文件合并，**严禁整文件覆盖**破坏用户已有功能。
> - **安全优先**：`shadow`（仅推理）模式可卸力试听与预览，绝不自动上力；`policy` 模式下自动校验反馈新鲜度、舵机在线掩码、倾角与站稳时长，且推摇杆/发运动指令可随时中断。

---

## 一、总体架构与文件清单

| 目标路径（板端 `<AppRoot>` 下） | 操作类型 | 核心职责 |
| --- | --- | --- |
| `data/custom_emotions/` | **新增或合并目录** | 复制或合并本包 `emotions_pack/`（`manifest.json`、16 个关键帧 JSON、19 个 WAV） |
| `python/custom_emotions.py` | **新增文件** | 直接复制本包 `code/custom_emotions.py`（纯标准库，负责清单解析、关键帧线性插值、零位映射、WAV 安全路径校验与 PCM 读取） |
| `python/duck_sound.py` | **局部合并** | 增加 `prepare_local_pcm`、`_enqueue_long_pcm_atomic`、`cancel_local_prefix`、`play_local_pcm`（复用语音通道 Codec 播放 48 kHz WAV 并支持即时打断） |
| `python/voice_process.py` | **局部合并** | 增加 `play_emotion_wav` / `stop_emotion_wav`（支持 Codec 与离线 ALSA `aplay` 双通道、单调 `instance_id` 防旧播覆盖）及内部 IPC `/play-wav`、`/stop-wav` |
| `python/controller.py` | **局部合并** | 挂载 `CustomEmotionManager`，在 50 Hz `step()` 驱动站立/坐姿头颈与 34 号嘴部关键帧、音画延时补偿、`sit=true` 自动切坐姿与运行时安全复核 |
| `python/motion_access.py` | **局部合并** | 接入 Web 按钮序列号防乱序（`client_id` + `seq`）、驾驶舱摇杆抢占打断、语音/MCP `custom_emotion` 动作调度与坐姿放行 |
| `python/main.py` | **局部合并** | 暴露内部 IPC `GET /emotions`、桥接语音进程 WAV 播放/停止回调、注册 HTTP API `/api/emotions`、`/api/emotion`、`/api/emotions/reload` |
| `python/duck_thing.py` | **局部合并** | 注册语音 / MCP 工具 `PlayEmotion`，并在 `GetStatus` 中返回 `custom_emotion` 与 `custom_emotions` |
| `assets/index.html` | **局部合并** | 控制页新增「情绪表情（原厂音色）」卡片区域、独立样式与 `app.js` 缓存版本号刷新 |
| `assets/app.js` | **局部合并** | 根据清单渲染表情按钮和「停止表情」按钮，区分站立与坐姿就绪态 |

---

## 二、逐文件合并说明与参考代码

### 1. `python/custom_emotions.py`（直接复制）

直接将本包 `code/custom_emotions.py` 放到 `<AppRoot>/python/custom_emotions.py`。该文件无任何第三方依赖（仅依赖 Python 标准库与可选的 `app_paths.DATA`）。

核心约定：
- 默认读取 `<AppRoot>/data/custom_emotions/manifest.json`（也可通过环境变量 `XGO_CUSTOM_EMOTIONS_DIR` 指定）。
- 音频同步默认补偿：`codec_motion_delay_ms=500`（蓝牙/USB 语音 Codec 缓冲延时），`offline_motion_delay_ms=80`（离线 ALSA `aplay` 延时）；单条表情可在 `manifest.json` 中覆写。
- `devastated` 和三版装死通过 `manifest.json` 中的 `"sit": true` 声明坐姿起手。

---

### 2. `python/duck_sound.py`

在 `amplify_sound()` 之后新增两个顶层辅助函数：`prepare_local_pcm()`（线性重采样到 Codec 采样率并应用 headroom 缩放）与 `_enqueue_long_pcm_atomic()`（在音频锁内原子校验空闲并入队，同时在 `commit_lock` 下二次确认未被取消）：

```python
def prepare_local_pcm(pcm, src_rate, dst_rate, headroom_db=0.):
    """Resample mono PCM16 if needed and apply output headroom scaling."""
    if not isinstance(pcm, bytes) or not pcm or len(pcm) % 2:
        raise ValueError('Local PCM must be non-empty 16-bit mono bytes')
    if src_rate <= 0 or dst_rate <= 0:
        raise ValueError('Invalid sample rate')
    scale = 10 ** (-max(0., float(headroom_db)) / 20.)
    if src_rate == dst_rate and abs(scale - 1.0) < 1e-6:
        return pcm
    samples = array.array('h')
    samples.frombytes(pcm)
    if sys.byteorder != 'little':
        samples.byteswap()
    n_in = len(samples)
    if src_rate == dst_rate:
        out = array.array('h', (max(-32768, min(32767, round(x * scale))) for x in samples))
    else:
        n_out = max(1, int(round(dst_rate * n_in / src_rate)))
        ratio = (n_in - 1) / max(1, n_out - 1) if n_out > 1 else 0.0
        out_vals = []
        for i in range(n_out):
            pos = i * ratio
            idx = int(pos)
            frac = pos - idx
            s0 = samples[idx]
            s1 = samples[idx + 1] if idx + 1 < n_in else s0
            val = (s0 + (s1 - s0) * frac) * scale
            out_vals.append(max(-32768, min(32767, round(val))))
        out = array.array('h', out_vals)
    if sys.byteorder != 'little':
        out.byteswap()
    return out.tobytes()


def _enqueue_long_pcm_atomic(audio, pcm, max_duration_s, *, should_cancel=None,
                             commit_lock=None, should_cancel_locked=None):
    """Atomically verify active/idle stream and enqueue bounded local PCM."""
    max_bytes = int(audio.output_rate * 2 * max_duration_s)
    if not isinstance(pcm, bytes) or len(pcm) % 2 or not 0 < len(pcm) <= max_bytes:
        raise ValueError('Local PCM exceeds allowed duration bounds')
    custom_hook = getattr(audio, 'queue_long_local_pcm', None)
    if callable(custom_hook):
        if commit_lock is not None:
            with commit_lock:
                check = should_cancel_locked if callable(should_cancel_locked) else should_cancel
                if callable(check) and check():
                    return None
                return custom_hook(pcm)
        if callable(should_cancel) and should_cancel():
            return None
        return custom_hook(pcm)
    state_lock = getattr(audio, '_play_state_lock', None)
    pcm_lock = getattr(audio, '_play_pcm_lock', None)
    append_fn = getattr(audio, '_append_local_pcm_locked', None)
    if state_lock is None or pcm_lock is None or not callable(append_fn):
        raise ValueError('Audio codec does not support atomic long PCM enqueue')
    with state_lock:
        if callable(should_cancel) and should_cancel():
            return None
        if not getattr(audio, '_running', False) or not getattr(audio, 'output_stream', None) or not getattr(audio.output_stream, 'active', False):
            raise ValueError('USB speaker output stream unavailable')
        if not audio.is_playback_idle():
            raise ValueError('Chat speaker busy')
        with pcm_lock:
            if commit_lock is not None:
                with commit_lock:
                    check = should_cancel_locked if callable(should_cancel_locked) else should_cancel
                    if callable(check) and check():
                        return None
                    append_fn(pcm)
                    return audio._pcm_generation
            if callable(should_cancel) and should_cancel():
                return None
            append_fn(pcm)
            return audio._pcm_generation
```

在 `DuckSoundPlayer` 中：
1. `__init__` 增加 `self._cancelling_task = None` 与 `self._yield_on_tts = False`。
2. `defer()` 开头若 `self._yield_on_tts` 为真，立即调用 `self.cancel('preempted by incoming speech', replay=False)` 并返回 `False`，让实时语音回复立即抢占本地长音频。
3. `_release()` 中复位 `self._yield_on_tts = False`。
4. 新增 `cancel_local_prefix(self, prefix='emotion:', reason='emotion sound preempted')` 与 `async def play_local_pcm(...)`：
   - `play_local_pcm` 必须在 `wake.stop()` 完成后二次检查 `app.state` / `is_playback_idle()` / `should_cancel()`；
   - 入队成功后立即触发 `on_enqueued()` 通知运动侧开始倒计时补偿；
   - `finally:` 中必须循环 `await asyncio.shield(wake_stop_fut)` 等 `wake.stop()` 彻底退出再调用 `wake.start()`，避免取消竞态导致唤醒词线程卡死。

```python
    def cancel_local_prefix(self, prefix='emotion:', reason='emotion sound preempted'):
        if self.task is not None and not self.task.done():
            kind = str((self.last or {}).get('kind') or '')
            if kind.startswith(prefix):
                if self._cancelling_task is self.task:
                    return True
                self._cancelling_task = self.task
                self.cancel(reason=reason, replay=False)
                return True
        return False

    async def play_local_pcm(self, pcm, sample_rate=16000, *, label='emotion', max_duration_s=15.0,
                             on_enqueued=None, should_cancel=None,
                             commit_lock=None, should_cancel_locked=None):
        """Play a bounded in-memory mono PCM16 clip atomically on the active chat codec."""
        if not isinstance(pcm, bytes) or not pcm or len(pcm) % 2:
            raise ValueError('Local PCM cue must be non-empty 16-bit mono bytes')
        if self.task is not None and not self.task.done():
            return False
        app, audio = self.app, self.app.audio
        if app._closing or not app.config.get('audio_available', True) or not audio:
            return False
        self.task = asyncio.current_task()
        self._cancelling_task = None
        started = time.monotonic()
        capture = bool(getattr(audio, '_capture_enabled', False))
        play_state = None
        wake = getattr(app, 'wakeword', None)
        wake_stop_fut = None
        wake_stopped = False
        ticket = None
        completed = False
        self.last = dict(state='preparing', kind=label)
        try:
            gain_db = self.settings.get()['output_gain_db'] if self.settings is not None else 0
            pcm_out = await asyncio.to_thread(prepare_local_pcm, pcm, sample_rate, audio.output_rate, gain_db)
            duration_s = len(pcm_out) / (2 * audio.output_rate)
            if not 0 < duration_s <= max_duration_s:
                raise ValueError('Local PCM cue duration out of bounds')
            until = time.monotonic() + 1.0
            while not audio.is_playback_idle() and time.monotonic() < until:
                await asyncio.sleep(.02)
            if app._closing or app.state not in ('idle', 'listening') or not audio.is_playback_idle():
                self.last = dict(state='idle')
                return False
            if wake and getattr(wake, '_running', False):
                wake_stop_fut = asyncio.ensure_future(asyncio.to_thread(wake.stop))
                await asyncio.shield(wake_stop_fut)
                wake_stopped = True
            if (app._closing or app.state not in ('idle', 'listening') or not audio.is_playback_idle()
                    or (callable(should_cancel) and should_cancel())):
                self.last = dict(state='idle')
                return False
            capture = bool(getattr(audio, '_capture_enabled', False))
            play_state = app.state
            audio.set_capture_enabled(False)
            self._yield_on_tts = True
            self.playing = True
            try:
                ticket = _enqueue_long_pcm_atomic(
                    audio, pcm_out, max_duration_s,
                    should_cancel=should_cancel,
                    commit_lock=commit_lock,
                    should_cancel_locked=should_cancel_locked,
                )
            except ValueError as exc:
                if 'busy' in str(exc).lower():
                    self.last = dict(state='idle')
                    return False
                raise
            if ticket is None:
                self.last = dict(state='idle')
                return False
            self.last = dict(state='playing', kind=label, duration_s=round(duration_s, 3))
            if callable(on_enqueued):
                try:
                    on_enqueued()
                except Exception:
                    pass
            deadline = time.monotonic() + min(float(max_duration_s), duration_s) + 3.0
            while True:
                if not audio.local_pcm_current(ticket):
                    raise ValueError('Local PCM cue interrupted by audio reset')
                if audio.is_playback_idle():
                    break
                if time.monotonic() > deadline:
                    raise ValueError('USB speaker did not finish local PCM playback')
                await asyncio.sleep(.02)
            completed = True
            self.last = dict(self.last, state='completed', elapsed_s=round(time.monotonic() - started, 3))
            print('[duck-sound]', json.dumps(self.last), flush=True)
            return True
        except asyncio.CancelledError:
            if self.last['state'] != 'cancelled':
                self.last = dict(self.last, state='cancelled', reason='chat stopped or playback interrupted')
            raise
        except Exception as exc:
            self.last = dict(self.last, state='error', reason=str(exc))
            raise
        finally:
            cancelled_in_cleanup = False
            try:
                if ticket is not None and not completed and self.playing and audio.local_pcm_current(ticket):
                    audio.clear_play_queue()
            except Exception:
                pass
            self._release(replay=False)
            while wake_stop_fut is not None and not wake_stop_fut.done():
                try:
                    await asyncio.shield(wake_stop_fut)
                    wake_stopped = True
                except asyncio.CancelledError:
                    cancelled_in_cleanup = True
                except Exception:
                    break
            if wake_stop_fut is not None and wake_stop_fut.done() and not wake_stop_fut.cancelled():
                if wake_stop_fut.exception() is None:
                    wake_stopped = True
            try:
                if not app._closing:
                    try:
                        if play_state is not None and app.state == play_state:
                            audio.set_capture_enabled(capture)
                    finally:
                        if wake_stopped and (app.state == 'idle' or getattr(app, '_wake_interrupt_enabled', False)):
                            wake.start()
            finally:
                if self._cancelling_task is self.task:
                    self._cancelling_task = None
                self.task = None
            if cancelled_in_cleanup:
                raise asyncio.CancelledError()
```

---

### 3. `python/voice_process.py`

1. 顶部导入：
   ```python
   from custom_emotions import default_emotions_dir, load_wav_pcm16_mono, resolve_emotion_wav_path
   ```
2. `Runtime.__init__` 增加情绪音频状态字段：
   ```python
   self._emotion_state_lock = threading.Lock()
   self._emotion_audio_lock = None
   self._emotion_wav_task = None
   self._emotion_wav_task_id = 0
   self._emotion_active_id = 0
   self._emotion_cancelled_upto_id = 0
   self._emotion_offline_session = None
   self._emotion_offline_active = 0
   ```
3. 新增情绪音频控制方法（关键设计点）：
   - `_get_emotion_audio_lock()`：惰性创建 `asyncio.Lock()` 串行化音频启停；
   - `_cancel_emotion_offline(upto_instance_id)` / `_mark_emotion_cancelled(upto_instance_id)`：线程安全地推进 `_emotion_cancelled_upto_id` 高水位，并立刻 `terminate()` 正在跑的 `aplay`；
   - `_cancel_active_emotion_task_locked(upto_instance_id)`：取消旧的 `_emotion_wav_task` 并使用 `await asyncio.gather(task, return_exceptions=True)` 等待其彻底清理（吸收子任务异常而不吞掉外层调用者自身的取消）；
   - `stop_emotion_wav(upto_instance_id=None)`；
   - `play_emotion_wav(wav_path, label='emotion:unknown', instance_id=None)`：
     - 用单调递增 `instance_id` 拦截乱序迟到的旧请求（`<= _emotion_cancelled_upto_id` 或 `<= _emotion_active_id` 直接返回 `{'ok': False, 'reason': 'stale_instance'}`）；
     - 若语音会话在线且 `self.audio_ready` 为真，走 `cur_player.play_local_pcm(..., commit_lock=self._emotion_state_lock, should_cancel_locked=...)`，入队瞬间回调 `_signal(True, mode='codec')`；
     - 否则走离线 ALSA `aplay -q -D plughw:<card>,0 -t raw -f S16_LE -r <rate> -c 1 -`：获取 `self.bench.lock`（**注意**：不要在 `NoAudio` 模式下调用 `self.gate.acquire()`，以免触发 `pause_for_media` 关闭会话），先喂入约 20 ms 探测块并等待 50 ms 确认 `aplay` 未异常退出后，再回调 `_signal(True, mode='offline')`；在 `finally:` 中释放未启动的离线会话计数，防止泄露；
     - 等待 `started_ev` 最长 `1.5s`，超时则主动 `stop_emotion_wav(inst_id)` 并返回 `enqueue_timeout`。
4. `pause_for_media()` 开头增加 `await self.stop_emotion_wav()`。
5. `dispatch()` 增加两个内部 IPC 路由：
   - `POST /play-wav`：校验 `path`（经 `resolve_emotion_wav_path(default_emotions_dir(), rel_path)` 防目录穿越）、`label`（强制 `emotion:` 前缀）和正整数 `instance_id`，提交 `play_emotion_wav`，`timeout=2.5s`；
   - `POST /stop-wav`：校验可选正整数 `upto_instance_id`，立刻 `_mark_emotion_cancelled(upto_id)` 并异步调度 `stop_emotion_wav(upto_id)`。
6. `run()` 主循环中：
   - 计算 `emotion_offline_busy`（离线会话或 `_emotion_wav_task` 未结束），在 `ready` 条件中加上 `and not (self.app is None and emotion_offline_busy)`，防止在离线播放期间拉起 `chat_session` 抢占声卡；
   - `finally:` 开头增加 `await self.stop_emotion_wav()`。

---

### 4. `python/controller.py`

1. 顶部导入：
   ```python
   from custom_emotions import CustomEmotionManager
   ```
2. `Controller.__init__`（可选参数 `custom_emotions_dir=None`）新增初始化：
   ```python
   self.custom_emotions = CustomEmotionManager(custom_emotions_dir)
   self.custom_emotions.load_all()
   self._active_emotion = None
   self._emotion_instance_seq = 0
   self._last_emotion_audio_id = 0
   self._emotion_upright_since = None
   self._emotion_reload_lock = threading.Lock()
   self._emotion_reloading = False
   self.emotion_sound = None
   self.emotion_sound_stop = None
   self._emotion_sound_lock = threading.Lock()
   self._emotion_sound_timer = None
   self._emotion_sound_token = 0
   ```
3. 新增声音调度与停止方法：
   - `cancel_emotion_sound(stop_playback=False, upto_instance_id=None)`：递增 `_emotion_sound_token`、取消未触发 Timer，并在需要时于守护线程回调 `self.emotion_sound_stop(upto_instance_id)`；
   - `_schedule_emotion_sound(rel_path, delay_s, *, instance_id, label)`：触发 `self.emotion_sound(rel_path, label, instance_id)`；返回成功时按 `audio_mode`（`codec` 用 `spec.codec_motion_delay_ms`，`offline` 用 `spec.offline_motion_delay_ms`）设定 `cur['motion_start_at'] = now_done + delay_ms / 1000.0`（且只从 `None` 向前赋值，绝不倒退已运行的时间轴）；失败时立即设为 `now_done` 静音兜底继续播动作；
   - `_stop_custom_emotion_locked(reset_pose=True, cancel_sound=True, bump_generation=True)`：清空 `_active_emotion`，按需停止音频、归零 `twist`/`head`/`mouth` 并递增 `self.generation`。
4. 在所有互斥/打断入口调用 `self._stop_custom_emotion_locked()`：
   - `_cancel_actions_locked()`（进入 `off`/`hold`/`calibrate`/摔倒/急停时自动停止）
   - `start_kick()`、`set_sitstand()`、`start_pick()`、`start_roulade()`
   - `command()`：仅当**非零 `twist`** 或显式传入 `head` / `mouth` 时停止当前表情（注意：网页 50 ms 的 `[0,0,0]` 空闲心跳绝不能打断表情！）：
     ```python
     if self._active_emotion is not None and ((t is not None and any(t)) or h is not None or m is not None):
         self._stop_custom_emotion_locked(reset_pose=True, cancel_sound=True, bump_generation=True)
     ```
5. 新增运行时校验、采样与对外接口：
   - `_motion_mask_locked(fb, now)`：复用与 `status()` 一致的舵机宽限历史窗口计算在线掩码；
   - `_command_link_ok_locked(fb)`：检查无 bridge recovery、无 watchdog 标志且 `command_age_us <= 150000`；
   - `_emotion_required_mask(spec=None)`：基础 14 关节（`LEG_FEEDBACK_MASK | 0x3c00`），若 `spec.uses_mouth` 为真追加 34 号嘴部掩码 `0x4000`；
   - `_emotion_runtime_ok_locked(now, em, fb, filt, valid, phase, mode)`：
     - `shadow` 模式要求 `not fb.enabled`（仅允许卸力预览）；
     - `policy` 模式要求 `fb.enabled`、无 `arm_pending`、链路健康、舵机掩码齐全；站立表情要求 `sitstand_phase == 'idle'` 且倾角 `< Recovery.STAND_DEG`；坐姿表情（`spec.sit=True`）要求 `sitstand_phase == 'sit'` 且倾角 `< Recovery.FALL_DEG`；
   - `_sample_active_emotion_locked(now, fb, filt, valid, phase, mode, generation)`：
     - 校验失败则立刻停止并递增 `generation`；
     - 若还在等待音频入队且到达 `audio_wait_deadline`（1.5 s）则超时放行动作；
     - `spec.sample(now - m_start)` 返回 `None` 表示自然播完，归零头嘴但不强行掐断音频尾音（`cancel_sound=False`）；
   - `_emotion_ready_locked(now, spec=None)`：区分站立与坐姿就绪条件（站立模式首次进入要求 `_emotion_upright_since` 稳定 ≥ `Recovery.STAND_SECONDS`；已处于坐姿启动坐姿表情时无需站立等待）；
   - `start_custom_emotion(name)`：
     - 若 `spec.sit and self.mode == 'policy' and self.sitstand_phase == 'idle'`，自动置 `self.sitstand_phase = 'sit'`、`self.sitstand_until = 0.0`、`self._action_first_target = 'sit'`、`self.policy_needs_reset = True`（绝不在 `shadow` 模式下上力）；
     - 抽选 WAV 变体（轮播），递增 `_emotion_instance_seq`，初始化 `_active_emotion` 并调用 `_schedule_emotion_sound()`；
   - `stop_custom_emotion()`、`reload_custom_emotions()`（仅在 `off`/`shadow` 且 `enabled=False` 时允许重载，重载失败保留旧清单）。
6. `step()` 主循环 3 处关键改动：
   - **坐姿分支（`elif sitting:`）**：在 `self.sitstand_phase == 'sit'` 且 `self._active_emotion['spec'].sit` 时调用 `_sample_active_emotion_locked()` 驱动坐姿表情；若为站立表情或正在站起，则立刻停止表情；
   - **行走分支（`else:`）**：维护 `_emotion_upright_since` 稳定站立计时；若 `_active_emotion` 活跃则调用 `_sample_active_emotion_locked()` 并固定 `twist = [0.0]*3`；
   - **推理后置锁内复核（`with self.lock:`）**：**切记使用独立变量 `fb_latest = self.feedback` 复核**，不要覆写传给 `_send_motion_locked(fb, ...)` 的原始 `fb`（保留原始 `fb.sample_us`）！若推理期间 `sampled_emotion_id` 已失效或 `_emotion_runtime_ok_locked` 失败，停止表情、置 `self.policy_needs_reset = True` 并直接 `return` 丢弃过时推理帧。
7. `status()` 增加 6 个只读字段：
   ```python
   result['custom_emotion'] = self.custom_emotions.active_status(self._active_emotion, now)
   result['custom_emotions'] = self.custom_emotions.list_metadata()
   em_ready, em_reason = self._emotion_ready_locked(now)
   result['emotion_ready'] = em_ready
   result['emotion_block_reason'] = em_reason
   sit_specs = [s for s in self.custom_emotions.specs.values() if s.sit]
   if sit_specs:
       seated_ready, seated_reason = self._emotion_ready_locked(now, spec=sit_specs[0])
   else:
       seated_ready, seated_reason = em_ready, em_reason
   result['seated_emotion_ready'] = seated_ready
   result['seated_emotion_block_reason'] = seated_reason
   ```

---

### 5. `python/motion_access.py`

1. 常量：`WALK_ACTIONS` 与 `TIMED_MODEL_ACTIONS` 均加入 `'custom_emotion'`。
2. `__init__` 增加 `self._emotion_web_seq = {}`。
3. `movement_state(..., preempt_emotion=False)`：
   - 当 `(status.get('custom_emotion') or {}).get('active')` 且 `not local_action and not preempt_emotion` 时阻塞并标记 `emotion_only_block = True`；
   - **关键细节**：仅因情绪表情阻塞时（`emotion_only_block=True`）**不要清零 `self.standing_since`**，避免推摇杆抢占时多等 1 秒站稳判定。
4. `_required_ids(kind, payload)`：当 `kind == 'custom_emotion'` 时按 `spec.uses_mouth` 决定是否追加 `MOUTH_ID`。
5. 新增 Web 序列号控制方法：`_accept_web_emotion_seq_locked(client_id, seq)`、`web_start_emotion(name, *, client_id=None, seq=None)`、`web_stop_emotion(*, client_id=None, seq=None)`（忽略乱序到达的旧请求，避免快速点停止后被延迟到达的启动包复活）。
6. `cockpit_motion()`（驾驶舱摇杆抢占）：
   - `begin([0,0,0])` 仅拿租约，不打断表情；
   - 推非零摇杆（`nonzero_drive`）时：若语音侧正在跑 `custom_emotion`，先取消该语音动作及队列；若控制器有 `_active_emotion`，调用 `c._stop_custom_emotion_locked(...)` 立即让位给行走；
   - `movement_state(..., preempt_emotion=drive)` 与 `tick()` 中的 `preempt_emotion=cockpit` 同步放行。
7. 语音动作链路（`start_action` / `_begin_action` / `_apply_action` / `_tick_speech_locked` / `_model_active` / `_action_done` / `cancel` / `tick`）：
   - `start_action` 允许 `kind == 'custom_emotion'`，校验非滚轮模式，估算时长 `em_spec.duration_s + em_spec.codec_motion_delay_ms/1000.0 + 1.5`，记录 `emotion_name`、`emotion_fingerprint`、`emotion_sit`、`awaiting_model=False`；
   - `_begin_action` 中 `allow_seated=(kind == 'head' or (kind == 'custom_emotion' and bool(job.get('emotion_sit'))))`；
   - `_apply_action` 在已是坐姿且执行 `emotion_sit` 时跳过 `c.set_mode('policy')`，校核 `emotion_fingerprint` 后调用 `c.start_custom_emotion(payload['emotion_name'])`；
   - `_tick_speech_locked` 在 `custom_emotion` 活跃期间禁止 TTS 嘴部动画抢占 34 号舵机；
   - `cancel()`、`stand` 与 `tick()` 结束收尾时同步调用 `c._stop_custom_emotion_locked(...)`。

---

### 6. `python/main.py`

1. `voice_dispatch()` 新增内部只读路由：
   ```python
   if method == 'GET' and path == '/emotions':
       with access.lock:
           return {
               'emotions': controller.custom_emotions.list_metadata(),
               'active': controller.custom_emotions.active_status(controller._active_emotion, time.monotonic()),
           }
   ```
2. 音频回调桥接并挂载到 `controller`：
   ```python
   def play_emotion_sound(rel_path, label='emotion', instance_id=None):
       payload = {'path': rel_path, 'label': label}
       if instance_id is not None:
           payload['instance_id'] = instance_id
       try:
           return request(voice_port, token, '/play-wav', payload, timeout=3.5)
       except (OSError, ValueError) as exc:
           print(f'[custom-emotions] Emotion sound unavailable ({label}): {exc}', flush=True)
           return {'ok': False, 'reason': 'ipc_error'}

   def stop_emotion_sound(upto_instance_id=None):
       payload = {} if upto_instance_id is None else {'upto_instance_id': upto_instance_id}
       try:
           return request(voice_port, token, '/stop-wav', payload, timeout=2)
       except (OSError, ValueError) as exc:
           print(f'[custom-emotions] Emotion sound stop unavailable: {exc}', flush=True)
           return False

   controller.emotion_sound = play_emotion_sound
   controller.emotion_sound_stop = stop_emotion_sound
   ```
3. 新增 3 个 Web API 处理函数并注册到 `ui.expose_api`：
   - `GET /api/emotions` -> `custom_emotions_list()`（返回 `emotions`、`active`、`errors`、`registry_version`）
   - `POST /api/emotion` -> `custom_emotion_run(body)`（严格校验仅允许 `action`/`name`/`client_id`/`seq`，`client_id` 与 `seq` 必须成对出现；支持 `{"name": "yes"}` 与 `{"action": "stop"}`）
   - `POST /api/emotions/reload` -> `custom_emotions_reload()`（仅卸力态可重载）

---

### 7. `python/duck_thing.py`

1. 顶部导入：`from custom_emotions import EMOTION_NAME_RE, read_emotion_specs`
2. `__init__` 中注册 `PlayEmotion` 工具：
   ```python
   emotion_items = self._load_emotion_catalog()
   if emotion_items:
       em_names = [item['name'] for item in emotion_items]
       em_desc = '、'.join(f"{item['name']}({item.get('label_zh') or item['name']})" for item in emotion_items)
       self.add_method('PlayEmotion',
                       f'执行带原厂合成音色与对口型头颈动作的情绪表情；若处于坐姿会先起立（坐姿表情可直接执行）。可选名称：{em_desc}',
                       [p('name', f'情绪表情名称，可选：{", ".join(em_names)}', ValueType.STRING)],
                       lambda a: self.play_emotion(a['name'].get_value()))
   ```
3. `state()` 返回字典增加 `custom_emotion=motion.get('custom_emotion', {})` 与 `custom_emotions=motion.get('custom_emotions', [])`。
4. 新增 `_load_emotion_catalog(self)`（先查 IPC `/emotions`，降级读本地 `read_emotion_specs()`）与 `play_emotion(self, name)`（正则校验后调用 `self.action(kind='custom_emotion', emotion_name=name.strip())`）。

---

### 8. `assets/index.html` 与 `assets/app.js`

#### `assets/index.html`
1. 在 `<head>` 中加入最小独立样式：
   ```html
   <style>
   .custom-emotions-header{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;margin-bottom:14px}
   .custom-emotions-header h2{margin:0}
   .emotion-group-head{display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:10px}
   .emotion-group-title{display:inline-flex;align-items:center;gap:8px;font-size:14px;font-weight:600}
   .emotion-badge{display:inline-block;padding:2px 8px;border-radius:999px;font-size:12px;font-weight:600;background:#1d2b4d;color:#b8d4ff;border:1px solid #41629e}
   .emotion-group-note{font-size:12px;color:#9cafc3}
   .emotion-card{border:1px solid #35476e;border-radius:10px;padding:12px 14px;background:#10192b}
   .emotion-card button[data-custom-emotion]{background:#1e3050;border-color:#4267a3;color:#edf4ff}
   .emotion-card button[data-custom-emotion]:hover{background:#28416c}
   .emotion-card button[data-custom-emotion].active-emotion{background:#315896;border-color:#84b6ff;box-shadow:0 0 0 1px #84b6ff inset}
   </style>
   ```
2. 在「模式（Mode）」`<section>` 之后插入情绪卡片：
   ```html
   <section id="custom-emotions-section" hidden>
     <div class="custom-emotions-header">
       <h2><span data-zh="情绪表情（原厂音色）">Emotions (stock synth)</span></h2>
       <button type="button" class="stop" id="custom-emotion-stop" hidden data-zh="停止表情">Stop emotion</button>
     </div>
     <div class="emotion-card">
       <div class="emotion-group-head">
         <span class="emotion-group-title"><span class="emotion-badge" id="custom-emotions-badge">Emotions</span></span>
         <span class="emotion-group-note" id="custom-emotions-note" data-zh="站姿或坐姿下同步头颈关键帧、34 号嘴巴对口型与原厂合成鸭叫；推摇杆移动可随时打断。">Synchronized head/neck keyframes, beak lip-sync &amp; stock duck synth; move joystick anytime to interrupt.</span>
       </div>
       <div class="buttons" id="custom-emotions-buttons"></div>
     </div>
   </section>
   ```
3. 刷新底部 `<script src="app.js?v=emotions-1"></script>` 避免浏览器命中旧缓存。

#### `assets/app.js`
1. `serverMessages` 补齐 10 条情绪错误原因的中文翻译（`shadow/policy` 模式、舵机使能、普通行走模式、无其他动作、腿/头/嘴舵机在线、站正、等待 1 秒、控制链路超时、仅推理需卸力）。
2. `updateControlsForImuCalibration()` 中在 IMU 标定时同步禁用 `#custom-emotions-buttons button`。
3. 新增 `emotionClientId`、`emotionReqSeq`、`lastEmotionStopSeq`、`postWithTimeout()`、`refreshCustomEmotionLabels()`、`#custom-emotion-stop` 点击事件与 `renderCustomEmotions(emotions, activeEmotion, emotionReady, blockReason, seatedEmotionReady, seatedBlockReason)`：
   - 坐姿表情（`em.sit === true`）按 `emotionReady || seatedEmotionReady` 判断可用态，站立表情按 `emotionReady`；
   - 语言切换时同步刷新按钮中英文标签与计数徽章；
   - 点击前校验 `window.xgoHardwareCheck.isConfirmed()`；
   - 请求超时（`AbortError`）时自动补发一次递增 `seq` 的 `{action: 'stop'}` 避免迟到包意外触发。
4. 在 250 ms `/api/status` 轮询中调用 `renderCustomEmotions(s.custom_emotions, s.custom_emotion, !!s.emotion_ready, s.emotion_block_reason || '', !!s.seated_emotion_ready, s.seated_emotion_block_reason || '')`，并在 `phaseLabel` 中优先显示正在播放的表情名称。

---

## 三、装死动作接入

[`play_dead.patch`](./play_dead.patch) 包含 `controller.py`、`motion_access.py` 和 `duck_thing.py` 的装死增量。已有旧版 13 项情绪包可直接从本节开始。纯净 Runtime 先按第二节接好基础情绪模块、声音链路和网页入口。

1. 在本机的 Runtime 副本根目录用 `git apply --check --ignore-space-change /path/to/code/play_dead.patch` 预检。通过后用同样的参数去掉 `--check` 应用。如果目标文件已有其他定制导致补丁上下文不匹配，按补丁中的函数和调用点逐项合并；已有装死逻辑时对照差异更新。
2. 同步本包的 `custom_emotions.py`，并把 `play_dead_v1`、`play_dead_v2`、`play_dead_v2_soft` 及各自的关键帧、WAV 合入目标情绪包。保留目标清单中自定义的其他条目和音频延时设置。发布包中的三版设为 `push_knee_deg=45.0`，共用最长 `0.70s` 的蹬地窗口。
3. 部署前复核以下接入点：

   | 文件 | 改动与行为 |
   | --- | --- |
   | `python/controller.py` | 在 `step()` 的锁内、普通策略推理和跌倒恢复之前执行有时序的倒地阶段。`shadow` 沿用卸力试听。起蹬使用实测的坐姿髋膝踝角，机身明显后倒或窗口结束时卸力。v1 结束保持卸力，v2 两版只有收到卸力回执且确认仰躺稳定才重新上力回默认关节角。停止或反馈故障会取消后续上力。可通过 `data/servo-feedback.log` 的 `play_dead_release` 事件查看卸力原因、实测膝角和俯仰角。 |
   | `python/motion_access.py` | 网页表情按钮沿用已有入口。语音与远程动作在入队前拒绝 `has_fall_stages` 表情。 |
   | `python/duck_thing.py` | IPC 与本地降级目录均过滤 `has_fall_stages`，语音工具仍展示基础表情。 |

---

## 四、推荐验收清单

1. **本地离线验证**（部署前）：
   - 对修改的所有 `.py` 执行 `python -m py_compile` 零报错；
   - 使用 `CustomEmotionManager(Path('emotions_pack'))` 加载校验。完整包应返回 16 项和 `errors == {}`，`devastated.sit is True`，三版装死 `has_fall_stages is True`。每条表情 `sample(0.0)` 应正常返回 4 轴头颈与嘴部角度。
2. **板端只读验收**（重启 App 后，严禁自动发运动/上力请求）：
   - `GET http://<BOARD_IP>:9527/api/emotions`：完整包应有 16 项，`errors == {}`，三版装死的 `push_knee_deg == 45.0`；
   - `GET http://<BOARD_IP>:9527/api/status`：确认清单与部署内容一致，`emotion_ready` 在反馈正常的 `shadow` 卸力态下为 `true`；
   - `GET http://<BOARD_IP>/api/voice/status`：`state` 正常（如 `idle`），无异常报错。
3. **人工实机体验**：
   - 先在 **仅推理（Inference only）** 卸力模式下点任意表情按钮，确认扬声器清晰播放原厂合成鸭叫且舵机保持卸力；
   - 扶稳上力进入 **行走 / 起身（Walk / get up）**，站稳 1 秒后测试站立表情（如 `yes`、`laugh`、`sad`）；
   - 点击 `devastated`（伤心大哭），确认小鸭先坐下再低头张嘴哭泣，播完保持坐姿；若需起立，手动点击「站起（Stand）」。
   - 在软垫上从网页手动测试装死，给机身后方留出空间。检查 v1 结束保持卸力，v2 两版在确认仰躺后回正关节。可按 `play_dead_release` 日志区分检测到后倒与发力时间到期两种卸力路径。

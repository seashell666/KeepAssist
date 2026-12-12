# 更新日志

`versionName` 与 `versionCode` 以 `AndroidManifest.xml` 为准。每个版本的详细设计说明见 [完整文档](./README.md) 对应章节。

> 说明：v1.8 起才有明确的 `versionCode` 记录（9），之后的 10 / 11 / 12 / 13 / 14 / 15 依次对应 v1.9 / v2.0 / v2.1 / v2.2 / v2.3 / v2.4。
> v1.3 ~ v1.7 属于早期开发阶段，未保留独立的版本号记录，下面按功能章节归并列出。

## v2.7.3 · versionCode 21 · 2026-12-12（当前版本）

把「Keep 没在用也反复拿 root、Magisk 一次次弹授权通知」从根上收掉：正常冷启动不再无条件恢复，只有上次留下尾巴时才动手。

**优化**

- **正常冷启动零 root 调用**：以前每次 `handleLoadPackage` 都无条件执行 `Cfg.refresh()`（su cat 配置）+ `recoverEpsIdle()` + `recoverPanel()`；而 Keep 会被网易云信推送、七鱼客服等 SDK 反复从后台拉起，一天加载上百次进程，每次都刷一串 su，Magisk 就排队弹「Keep 已被授予超级用户权限」。15 天日志统计：161 次进程加载里只有 39 次是用户真正打开，432 次 su 调用大多来自这些恢复逻辑。现在改成标记文件驱动——只有真正改过 EPS 配置（`markPending("eps")`）或压过面板亮度（`markPending("panel")`）才写 `ka_pending_eps` / `ka_pending_panel`，恢复命令返回 rc=0 后立刻删标记；启动时 `hasPending()` 为假就整段跳过，日志记 `skip (clean boot)`。
- **Magisk 授权通知默认关闭**：`customize.sh` 写入授权表时 `notification` 位从 1 改为 0，重刷模块不会再把「Keep 已被授予超级用户权限」提示打开。root 权限本身不变（`policy=2, until=0` 永久授权），只是不再弹回执。
- **异常场景仍能自愈**：断电、被系统杀死、恢复中途失败时标记文件会留着（读不到也按 true 处理），下次启动照样执行恢复，不会留下半截 EPS 配置或一直亮着的屏幕。

**实测（f2cf833f 小米 11 / Android 13 / MIUI 14）**

- `force-stop` 后冷启动：日志两条 `=== loaded ===` 后都是 `eps-recover skip (clean boot)` / `panel-recover skip (clean boot)`，整轮 0 次 su，无授权弹条。
- 手动造 `ka_pending_eps` / `ka_pending_panel`（属主 10467）后冷启动：出现 `eps-recover su rc=0`，第二个进程 `skip`，两个标记文件均被清除，异常恢复路径有效。
- 已装 APK：`dumpsys package` 显示 `versionCode=21`、`versionName=2.7.3`。

## v2.7.2 · versionCode 20 · 2026-12-02（历史版本）

把新手机真机实测剩下的 5 个问题修到可验收：练过退出后换课仍被拦回详情、训练开头按电源键会暂停、真离线下载课每个动作都报资源未加载、自动加想练仍弹底栏、手动唤醒后又一次自动黑屏。

**修复**

- **「练过」退出后马上点另一门课，不再进详情页、不再等**：根因是 `onDetail()` 的“刚练完保护”对所有课都生效（8 秒），拦截后把快车道关掉并把隐藏的详情页还原。现在只保留“同一门课刚练完 60 秒”的保护；换课直接继续快车道。自动下载页判定也加上 `sPumping`，避免把普通详情误判成队列自动页。实测退出引体后 20 秒点俯卧撑：`fast lane armed <- 练过 click`、`detail: different course after training (20s) -> keep fast lane`、约 4 秒进训练页。
- **训练开头 2~3 秒按电源键，动作和倒计时继续**：根因是灭屏时 `TrainingScene.onPause` 会调 `TrainingSession.y()` 暂停引擎。Activity / Fragment 的 `onPause` 不能吞（会触发系统 `Activity pause timeout` 并把训练页移除）；现在只 hook `TrainingSession.y()`，仅当“正在训练且屏幕灭”时返回空，让 Keep 的生命周期照常走。实测训练 1/14、00:02 按电源键 5 秒再亮，恢复到 13/20、00:24，未出现 `training ended`。
- **真离线「下载课程」不再报“当前动作资源未加载成功”**：根因是以前把 `download.db status=1` 当成已下载，实际动作视频在 `files/Movies` 顶层扁平 mp4，db 只代表 Keep 收过任务。现在解析 `course_<cid>` 里每个 `"video"`，取唯一 token，逐个核对 Movies 顶层文件存在且 ≥20KB；全部命中才算完整。`armVerify` 也从“db 有记录”改为“实际文件完整”，缺文件会重新入队，不再假成功。实测断网从「下载课程」进引体，连跳 13/13、总时长 00:43，每个动作视频都正常，没有官方资源弹窗；最终版断网再连跳 4 个动作到 5/13 仍正常。
- **自动加想练后不再弹「已加入想练」底栏**：这个底栏不是 Toast，是详情页里的 `Detail8FavoriteSuccessView`（黑色自定义底栏，含“已添加至「想练」/可在「我的」-「我的课程」查看/加入合集”）。`TextView.setText` 时它还没挂到窗口（parent=null、0x0），所以之前只把标题文字藏了，底栏还在。现在在 TextView attach 那一刻找到 `Detail8FavoriteSuccessView` 整条设为 `GONE`，不等绘制，不闪一下。只在模块自己点「想练」时生效（`sAutoWantClicking`），用户手动点仍保留官方提示。实测自动加想练：`auto-want: confirmed -> 已想练`，底栏完全不出现；手动加想练不触发隐藏。
- **训练中手动点过假息屏后，本场不再自动黑屏**：旧逻辑在 `ACTION_DOWN && sSleeping` 时恢复亮度后又 `armIdle`，7 秒后继续黑。现在触摸发生在训练假息屏时置 `sTrainingSleepCancelled=true` 并取消 idle；用 `sTrainingActRef` 区分“同一次训练的 onResume”和“新训练页”，只有新训练实例才重置。实测自动黑屏后点屏幕：`training: auto-sleep cancelled for this session`，再等 10 秒屏幕保持常亮，训练到 2/13、01:01。

**实测（新测试机 32ae2fcf，小米 11 / Android 13 / MIUI 14 / Keep 9.1.110）**

- 练过退出引体 → 20 秒内点俯卧撑：快车道直达训练，约 4 秒。
- 训练 00:02 按电源键 5 秒再亮：训练继续，00:24、13/20。
- 断网冷启动「下载课程」→ 引体：13/13 全跳完，00:43，无资源弹窗；最终版再验 5/13、00:25。
- 自动加想练：详情页直接变「已想练」，底部黑栏不出现；手动点不隐藏。
- 训练 7 秒自动黑屏 → 手动点屏幕 → 再等 10 秒：不再黑屏，训练 2/13、01:01。

## v2.7.1 · versionCode 19 · 2026-11-29（历史版本）

把 v2.7 在新手机上暴露的四个问题修到可用，并补回 v2.6 已有能力。

**修复**

- **点已下载课程不再露出详情页**：v2.7 虽然自动点了 GO，但详情页仍会整页显示约 0.6 秒。现在详情页在 `onCreate` 第一帧前就把窗口透明度设为 0、禁止触摸，让它在后台把训练数据和 GO 按钮准备好；训练页稳定后 1.2 秒才还原详情页，训练离开时才彻底恢复。实测关闭 Wi‑Fi 与移动数据、冷启动从「下载课程」点课：0.23 秒仍停在下载列表，0.5 秒已是 Keep 自己的训练启动画面（只有课程封面，没有详情页的 GO/评分/介绍，窗口焦点也已切到 `TrainingEngineActivity`），0.63 秒进入训练页。
- **训练中按电源键不再中断**：按电源键会让训练页 `onPause`，Keep 随即暂停教练音频。现在熄屏状态下的 `MediaPlayer.pause/stop` 会被拦下；`onPause` 也不再把假息屏和 EPS 关闭状态提前还原。实测 01:00 按电源键熄屏 5 秒，再亮屏为 01:03，计时和音频都没断；日志 `audio pause suppressed (training, screen off)`。
- **7 秒后真正全黑**：MIUI 14 只把窗口亮度设 0 时，背光节点仍是最低档（actual 58），看起来像“半息屏”。现在同时保存并下调系统亮度、直接写 `/sys/class/backlight/panel0-backlight/brightness` 为 0；普通 `su -c` 在 App 挂载命名空间里写不进 `/sys`，改用 `su -mm -c`。实测从触发假息屏到 `actual_brightness=0` 约 1 秒，亮屏后恢复原亮度。
- **超过 7 分 27 秒不再被自动超级省电顶回桌面**：电源键场景提前还原 EPS 是 v2.7 的根因之一。现在只有真正离开训练页才恢复 EPS 的 `idle=1`；熄屏暂停期间保持 `idle=0` 并每 120 秒复查。实测冷启动断网训练跨过 447 秒阈值，到 9 分 16 秒仍停在 `TrainingEngineActivity`，EPS 日志为 `screen off, not launcher -> no reset`。
- **删除已下载课程后不再复活**：根因是 Keep 的 `download.db` 删了，但模块的 `need_download` 待下载队列还留着；联网回到下载页时自动补下又把它拉回来。现在进入下载页 600ms 后核对队列：只要“以前确认下过、现在 db 里没有”就从队列移除；`dequeueCid` 改为按 cid 前 20 位前缀匹配，能清掉同课前缀不同尾号的残留项。实测删除课程后联网重启、断网重启，`download.db` 行数都没有回升。

**实测（新测试机 32ae2fcf，小米 11 / Android 13 / MIUI 14 / Keep 9.1.110）**

- 关闭 Wi‑Fi 与移动数据、冷启动 →「下载课程」→ 点「引体向上」：0.23 秒仍在列表，0.5 秒训练启动画面（只有课程封面，无详情页），0.63 秒进训练。
- 训练 7 秒：`actual_brightness=0`，真正全黑；再触摸/亮屏恢复。
- 训练中按电源键 5 秒再亮屏：训练 01:00 → 01:03，音频未暂停。
- 连续训练到 9 分 16 秒（超过 EPS 447 秒阈值）：仍在训练页，未回桌面、未断声音。
- 删除课程后联网/断网各重启一次：被删课程未回到下载列表；三门下好课已恢复。

## v2.7 · versionCode 18 · 2026-11-29（历史版本）

让训练不再被「自动超级省电」的闲置息屏掐断，并把点课开练缩到约 1 秒。

**新增**

- **训练期间临时关闭自动超级省电的闲置息屏**：KeepAssist 只在训练页处于前台时
  备份 EPS 配置（`eps_charge_watch.cfg`），把 `idle` 改成 0，再重启 EPS 守护进程；
  离开训练页（暂停 / 返回 / 切走）立刻把配置原样还原并重启守护。EPS 代码一行不改，
  没装 EPS 的手机自动跳过；模块重新加载时会自检补还，避免留下半截配置。
- **「练过 / 已下载课程」点课快车道**：点课程那一刻开始计时，跳过「加想练」、
  跳过预派发下载，详情页只等 0.6 秒让 GO 按钮画出来就自动点，约 1 秒进训练页。
  「想练」页第一次点进去仍保留完整慢流程（元数据、下载、加想练都等齐）。

**修复**

- 快车道兜底识别：Keep 有些入口是用 Adapter/Fragment 的 Context 起 Activity，
  拦不到 Activity 的 `startActivity`；新增读取详情页 Intent 来源标记
  （`my_practiced_courses` / `page_course_download`），保证两个入口都走快车道。

**实测（老测试机 f2cf833f，Android 13 / Keep 9.1.110）**

- 连续训练 8 分 29 秒（超过 EPS 的 447 秒阈值）始终留在 `TrainingEngineActivity`，
  EPS 日志无闲置触发；退出训练后 `idle=1`、闲置 watcher 恢复、备份文件删除。
- 飞行模式冷启动直达「下载课程」页，点课程约 1 秒进入训练页，日志只点一次 GO。
- 「练过」页点课同样走快车道，GO 点击约在点击后 0.6 秒，不再等原来的 1~2 秒设置。

## v2.6 · versionCode 17 · 2026-11-27

训练中主动停止不再弹确认框：点停止/按返回就直接结束。

**新增**

- **点停止直接结束训练**：训练页点红色「停止」或按返回时，Keep 会弹
  「训练时间过短，无法保存记录，再坚持一下吧？」（结束训练 / 再练一会）
  或「确定结束本次训练并保存记录吗？」（确定 / 取消）。新增 `handleStopConfirm()`，
  在 `Dialog.show()` 返回的同一帧内同步找到并点「结束训练 / 确定」，
  弹窗来不及绘制，视觉上完全不出现（不是模拟点屏幕，是直接调按钮 listener）；
  只对训练页的这两类确认框生效，权限框、引导框一律不碰。

**实测**

- 跳绳课训练 4 秒按返回 → `training stop -> auto-confirm (dialog suppressed)` →
  直接回详情页，全程无弹窗。

## v2.5 · versionCode 16 · 2026-11-27

修训练中「息屏就中断」的老大难，并给「下载课程」页补上长按进设置入口。

**修复**

- **训练中息屏不再中断（假息屏）**：根因是 v2.4 及以前用 `KEYCODE_SLEEP` 真息屏，
  屏幕一灭 Keep 训练引擎收到 `Activity.onPause` 就把训练暂停（实测计时停在 00:08、
  `media.audio_flinger` 0 个 active track），亮屏才从暂停处继续。
  现在改为「假息屏」：给训练页 `Window` 加 `FLAG_KEEP_SCREEN_ON` 并设
  `LayoutParams.screenBrightness=0.0f`，Activity 保持前台，训练/计时/音频全部继续，
  视觉全黑；触摸（`ACTION_DOWN`）即恢复亮度并重新 `armIdle`。
  训练页 `onPause`（离开）时也恢复亮度。实测假息屏后计时 00:16 → 00:53 持续推进、
  动作正常切换，`mWakefulness=Awake`。

**新增**

- **「下载课程」页长按入口**：`CourseDownloadActivity` 接入 `installTouchSpy`，
  新增 `onDownloads()` 与 `handleTitleOnlyTouch()`；左右空白处按住 0.7 秒标题变红
  `#D2525E` 并打开设置页（只做标题长按，不做列表项长按移除）。
  实测断网冷启动自动进下载页后，左（x=100）/右（x=980）空白长按均成功。

**调整**

- 设置页「训练中自动息屏」文案改为「到时间没操作就屏幕变黑，训练和音频继续；拉到底关闭」。

## v2.4 · versionCode 15 · 2026-11-26

设置页改成改一下自动保存、下载面板彻底不再出现，另修退出后音量不还原等 9 项。

**修复**

- **设置页全面自动保存**：以前所有改动必须点最下面的「保存」才落盘（音量拖到 67%，
  退出再进又变回 0%）。现在 Pill / SeekBar / etDays 任何改动 → `autoSave()`（420ms 合并）
  → 写 conf，音量同时立即生效；`Pill` 新增 `onChange` 回调（`setChecked` 不触发，回填不误存）；
  `sLoaded` 门闩防回填期写半成品。保存按钮保留可手动确认。
- **下载面板真正不可见**：`hookDialog` 的 after 不再立刻用 findViewById 判断（那一刻内容未
  inflate，判定必败 → 紧跟 `showPanel` 恢复可见 → 屏幕闪一下）。改为 520ms 后复判：
  `sDlBusy || isDownloadPanel(d)` → 继续 `hidePanel`，否则才恢复。
- **退出 Keep 还原音量**：新增 `static int sVolRestore`，`startVolSession` 记进入前真实音量，
  `stopVolSession` 还回去（实测 75 → 0 → 回桌面 75）。
- **隐藏课程整体停用**：`Cfg.hideCourse` 默认 false，`applyHidden`/`syncCountLabel` 提前 return；
  设备 prefs 里 5 条 `hidden_courses` 已清空；设置页「长按课程移除」默认关，保存不再写 `hide_course=1`。
- **自动开练提速**：`armIdle` 的 auto-GO hold 上限 3→1 秒；`tryWant` 的「已想练，skip」分支补
  `sWantBusy=false`。实测 armed → try#1 间隔 2014ms。
- **下载判定只认 `download.db`**：本地碎片不算已下载（只打 `partial cache`）；
  `checkedFresh` 分支不再阻断重试。
- **下载泵屏幕灭不放弃**：训练优先判断；屏幕灭前 3 次 4 秒快试，之后每 20 秒等亮屏。
- **音量接管（保险）**：新增 `hookVolume()` 拦 `AudioManager.setStreamVolume/adjustStreamVolume`，
  当前 Keep 9.1.110 不抢音量（`vol: keep asked` 未出现）。
- **设置页音量卡可感知**：新增「系统当前音量：X%（cur/max）」，onResume 与保存后刷新。

**兼容**

- 签名不变（`5c74c435…`），v2.3 可直接覆盖升级，无需清数据。

## v2.3 · versionCode 14 · 2026-11-23

修掉三个列表相关的真 bug，并新增三个开关（放在设置页最底部）。

**修复**

- **课程页按返回不再退出 App**：冷启动 `CLEAR_TASK` 后任务栈里只有课程页，按返回/左滑
  会把唯一页面 finish 掉 → 退回桌面。现在拦 `Activity.finish()` 和 `onBackPressed` 两条路，
  课程页是任务栈根时先顶起 MainActivity；同时给冷启动的「防顶替」逻辑加例外
  （之前它会把刚拉起的首页 250ms 内 finish 掉，表现成"按返回没反应"）。
- **长按删除删对那一门**：Keep 的 `PullRecyclerView` 把所有课程行装在同一个直接子 View 里
  （实测高 2376px / 5 门课），旧逻辑取直接子 View 永远拿到整个列表 → 标题恒为第一门。
  改为按行识别：递归找「可点击 + 含 `textName` + 高度不像整个列表」的最小 View。
- **隐藏不再污染复用的 item**：旧实现把 item 压成 `height=0` 后不还原，LayoutParams 跟着
  被复用的 View 走，导致"删 A 结果 B 消失"、删完还显示旧数量。现在每轮扫描会主动还原
  未移除行的高度与可见性。
- **「练过」和「想练」互不影响**：隐藏记录改为 `tab|课程标题`，只作用于当前标签页。

**新增**

- 顶部「N 节课程 / N 节想练的课程」跟随实际剩余数同步（`sync_count`）
- 设置页底部三个开关：长按课程移除（`hide_course`）、移除后同步课程数量（`sync_count`）、
  打开课程时自动加入「想练」（`auto_want`，默认开）
- 旧版隐藏记录（无 tab 前缀）自动迁移为「练过」作用域

## v2.2 · versionCode 13 · 2026-11-22

当前版本。入口与外观收尾，不涉及自动化逻辑改动。

**新增 / 改动**

- 长按「我的课程」**整条标题栏**（含左右留白）0.7 秒打开设置页；按下瞬间标题变红 `#D2525E`，松手恢复
- 命中范围按标题父容器高度自适应：向上找 2 层、取高度 < 12% 屏高的容器，硬夹在 18% 屏高内，不吃到列表第一项
- 短按（< 700ms）、提前松手、手指滑走都不触发；与列表项长按移除（550ms）是两套独立判断
- 从 Keep 进程拉起设置页改走 root `am start`，绕开 MIUI「应用链式启动」确认框；1.6 秒未切前台则用普通 `startActivity` 兜底
- **移除桌面图标**：不再声明 `MAIN` / `LAUNCHER`，Vector / LSPosed 仍靠 `xposedmodule` meta-data 识别模块
- 图标白色 K 由 `#FF3B30` 改为 `#D2525E`；深紫渐变底与右上蓝星保持不变

**文档修正**

- 修正 v1.8 章节「桌面会多一个图标」「保持打开时的音量」「改完需强制停止 Keep」等与当前版本冲突的旧表述
- 安装步骤改为长按标题栏入口
- 新增常见问题：连不上已保存 Wi-Fi 是否与模块有关、Vector 模块列表图标缓存

## v2.1 · versionCode 12

- 复用 Keep 应用图标作为模块图标，白色 K 改红 `#FF3B30`，Vector / LSPosed 模块列表可显示
- 初版长按「我的课程」标题文字打开设置页

## v2.0 · versionCode 11

把「会打扰你」的行为全部按住。

- **音量重做**：进入 Keep 默认把媒体音量设为 0（静音），不再「保持进入时的音量」；支持固定百分比或 `vol_target=-1` 跟随进入时音量；息屏期间继续锁
- 删除详情页 prewarm，2 秒直接 GO；下载移到练完之后的队列泵
- 切后台不再被拉回 Keep（`keepInForeground`，后台停止 `wrapTick` / `pump`）
- 权限弹窗不再被误点（`isPermissionLike`：权限 / 允许 / 拒绝 / 授权 / 后台运行 / 隐私一律留给用户）
- 透明面板只作用于下载面板，非下载弹窗正常显示
- 已下载的课直接跳过，一个 UI 都不点；后台线程查 `download.db` 的 `workoutId` 前 20 位 + 本地文件
- 读数据库移出主线程，避免 ANR

## v1.9 · versionCode 10

- 设置页视觉重做：淡紫渐变背景、白色圆角卡片、自绘 `Pill` 开关、紫色保存按钮
- 下载过程全程隐形（`Dialog.show()` before/after 处理）
- 真正 2 秒开练；详情页「为你推荐」不再打断开练
- 长按课程从「练过」移除

## v1.8 · versionCode 9

- 新增设置界面，全部行为可配置（`/data/adb/keepassist.conf`）
- 修掉三个「抢你」的 bug：`onDetail` re-resume 复活自动开练、课程 id 丢失、训练结束被拉回前台
- 下载可靠性加固；权限弹窗误点、付费课跳购买页等边界处理
- 记录「练过却不在下载课程页」的历史课无法补回的限制

## v1.7

- 把「下载」真正做成：点 GO 后一边训练一边下载
- 断网时练的课联网后自动补；下载状态检查去重
- 澄清「下载课程」页显示 0 M 不代表没下载

## v1.6

- 自动开练改成「一碰就作废」三条规则
- 练完立刻下载，不再等下次进详情页

## v1.5

- 离线可练：无网络时启动直接去「下载课程」纯本地页
- 练过一次就自动下载
- 修掉点「…」时被自动开练抢走

## v1.4

- 训练结束自动亮屏
- 媒体音量锁（初版：保持打开 Keep 时的音量）

## v1.3

- 课程详情页 2 秒无操作自动开练
- 训练中 7 秒无操作自动息屏

## v1.0 ~ v1.2

基础能力：开屏广告秒跳过、启动直达「我的课程 → 练过」、弹窗与广告自动处理、训练完成收尾链路。

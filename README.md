<h1 align="center">RealCats2-Emberfall</h1>
<p align="center">这是一个临时中转仓库，用于存放tyn所需的编译库与测试情况</p>
目前引擎以热门作品+多年代抽样进行测试，年份从2010开始到2023年。但是这并不代表所有的游戏都已经完美运行。即使是测试列表内作品也肯会有意想不到的bug以及尚未补充的问题。虽然我们对其进行了至少一次的通关测试，但这并不代表你会在其他结局能够顺利通关或者出现异常。

<p align="center"></p>

<p align="center">为什么不开源？我们需要对自己的作品负责，需要将其兼容性更新维护到支持大部分游戏才会正式发布仓库。避免有心人使用残次品违反协议进行游戏直装的分发。</p>
<p align="center">我们不提倡这种行为，也明确禁止。并且这对一个发展初期的项目并不有益，直装作者们通常不会向上游提供任何帮助与支持，并且会减少其他人对项目的贡献与关注度。</p>
<p align="center">当然，你硬要使用我们发行的编译库进行直装我们也没辙，但是希望你能够积极反馈</p>

<p align="center"></p>

| 作品 | 日文原版首发日期 | 测试与进展 | 主要边界 |
| --- | --- | --- | --- |
| 《魔界天使ジブリール４》 | 2010-04-23 | 目标 Android 平板真机（联想 TB375FC，旧主题 pre-FES 扁平窗口、无 `meswnd.fes`）：真实触摸完成标题、環境設定全页签（サウンド/テキスト・他/ダイアログ表示/ショートカット/システム情報）、剧情触屏菜单（履历/环境设置→存读档/标题返回/结束游戏）、确认框等 UI，按键验证 F1/F2 快速存读档；并显式加速通关一个 BAD END 返回标题（`title_reentries=1`、`fatal=false`、`warnings=0`、`fes_unsupported_distinct=0`、5 处选择支）；逐项修复并复验 ISSUE-142/143/147/148/150/151/152；2026-12-28 按用户选定方案补做并真机复验 ISSUE-149 旧 `meswnd.hg3` 工具栏/`hist.xml`+`hist.hg3` 旧履历原图（提交 `bdd5e37`，构建 APK `c44a6749...6b67148caa`，`m149`～`m154` 无 fatal/warnings）（记录 09） | 通关轮使用 `--read-skip`/全メッセージスキップ与键盘选择支等显式加速，非原版逐帧时序/音频验收；触屏选择第二项由独立 `n0` 验证；只跑一条 BAD END 路线；ISSUE-153 F4/F5/F9/F11/F12 等系统键延后；旧工具栏 400..405 倍率显示/500 标记与 `<SE>` 未接线、选择按钮中点命中拆分为兼容推断，此补丁未重跑完整通关；`config_open`/`saveapend_str` 为既有 MissingCapability；`wndcolor` 原生窗口不透明度未做像素级对照 |
| 《灰色的果实》（中文补丁） | 2011-02-25 | 目标 Android 平板真机（旧主题）：标题、環境設定、读档、履历、原生菜单与触摸推进等 UI 已验证；显式加速从「はじめから」完整推进并返回标题（菜单新增「おまけ」），多次 `novelwnd`/`meswnd` 切换通过；修复 startup 旧式注释、XOR zlib CST、按钮命中 PRI、脸图 `1g`、空图像名等（记录） | 原版缺失 `bg19n_mc` 保留 warning；结局长等待与影片跳过使用显式加速参数（非原版时序/播放）；ISSUE-128 修复后最终构建未重跑完整流程；多项非原版视觉近似 |
| 《グリザイアの迷宮》 | 2012-02-24 | 与原版逐项对照；全部 215 个场景（约 2.87 万句）用自动阅读跑过；模拟器从头走到大结局 | 真机只走过开头小段（60 帧）；一个没有入口的开发场景缺影片；System 独立设置程序没有对应 |
| 《フツウノファンタジー 初回版》 | 2012-06-29 | 目标 Android 平板真机：标题、消息窗工具栏、SYSTEM SETTING 等 UI 已触摸验证；旧主题兼容 + 调试存档分段/加速推进到结局 `ed_ff`（10,257 条消息、58 个场景、3 次选择支）并标题重入，新档推进到 `FF005` | `PREV` 上一选择支回溯未实现；`forcemesdel` 隐藏消息窗状态未入检查点 |
| 《グリザイアの楽園》 | 2013-05-24 | 汉化剧本与日文剧本都能读；与原版逐页对照（开头 24 页）及设置、菜单、转场对照；全部 136 个场景（约 2.4 万句）用自动阅读跑过；模拟器从头走到结局并经过两处选项 | 真机只走过开头小段（60 帧）；一个没有入口的场景缺影片；`rwmos` 以淡化代替 |
| 《ガールズ be アンビシャス！》 | 2013-08-30 | 目标 Android 平板真机：标题、システム設定、ロード、ゲーム終了确认、消息窗工具栏等 UI 已验证；显式加速推进到路线结局（`final_state=finished`，13,757 条消息、135 个场景、16 次选择支） | 5 条警告均为原版缺失 SE；结局脚本清理后停在黑屏，无返回标题指令 |
| 《春風センセーション！ 初回限定版》 | 2014-11-28 | 目标 Android 平板真机：标题、SYSTEM 设定、BACK、LOAD、正文/立绘已验证；调试存档分段 + 显式加速推进到 `03_12` 并进入 FES `staffroll` 结束（`final_state=finished`） | 分多次调试存档续跑，非单次连续；末段 19 条警告均为缺失 `attpos` 的旧主题空槽；含多项非原版视觉近似 |
| 《雪恋交融》 | 2015-03-27 | 目标 Android 平板真机：标题、语言选择、環境設定各页、LOAD 槽位、ゲーム終了确认等 UI 已验证；调试存档分段推进到 `tarEND` 结局并返回标题（`title_reentries=1`） | 1 条警告为原版缺失音频成员 `vol30`；影片跳过；部分混合/遮罩为显式近似 |
| 《灰色的残光》 | 2015-12-25 | 目标 Android 平板真机（旧主题，中文补丁数据）：标题、游戏设置、Sound、Load、CG Gallery、退出确认等 UI 已验证；推进到结局 `EDMOVIE` 并标题重入（`title_reentries=1`） | 3 条警告均为原版缺失 `bg15_d` 的旧主题空槽；影片跳过；未做原版逐像素/全 UI 对照 |
| 《アマカノ～Second Season～》（SS） | 2015-12-25 | 上游：桌面普查 3,365/3,365（85,895 句，试存 0 拒），桌面存读档，MuMu 主流程与基础系统，荣耀 GT Pro 真机小段（约 40 句）；与原版 2.6.1.70 录屏对照（含 382 处整页翻转） | 未走完整路线结局；整页翻转仅桌面与原版对照 |
| 《ISLAND》 | 2016-04-28 | 目标 Android 平板真机（联想 TB375FC，`--fes-boot` 中文 FES/CST）：真实触摸完成通用 UI 矩阵（标题/INFO/AWARD/退出确认、Menu 面板 Save/Load/Sound/Dialog/Shortcut/Touch/Flowchart/System、存读档、快速存读档、履历、工具栏、选择支、冷启动/后台恢复）与一个完整结局 `BAD_02` 并返回标题（`title_reentries=1`、`fatal=false`、`warnings=0`、`unsupported=0`）；阶段 C 逐项修复并真机复验 9 项 ISSUE（GBK 容器脚本、叠加层子脚本失败隔离/提示、`MES_SHOW` 初始化竞态、影片失败显式跳过提示、履历裁剪/姓名/语音回放、`opensite` 提示、`BUTTON noact` 默认焦点），随后默认参数重跑 `RUN-ISLAND-20261227-D1` 仅点 ISSUE-141 提示 OK 跳过 OP 即完成 `BAD_02` 并返回标题（`title_reentries=1`、`fatal=false`、`warnings=1`），记录 08 | 默认参数下 `opmovie.webm` 因无 `ffprobe` 失败并弹确认跳过提示（D1 已复验可通关）；首轮 `B2` 使用显式 `--compat-movie-skip`；`cnimage.int`（`FUYINPAK` 非 KIF + 8 位哈希名）未支持，458 张中文覆盖图回退日文基座图；EXTRA（おまけ）页面在独立标注辅助轮以注入 `$525=8` 非真实解锁验证；未做原版逐帧/逐像素对照；各修复以独立隔离进程 `v134`–`v141b` 复验 |
| 《アマカノ ～Perfect Edition～》（PE） | 2016-10-28 | 上游：桌面普查 1,013/1,013（43,132 句，试存 0 拒；仅无入口开发场景 `test` 跑不了），桌面存读档，MuMu 主流程与基础系统，荣耀 GT Pro 真机小段（约 80 句）；与原版 2.6.1.73 录屏对照 | 未走完整路线结局；缺音乐文件单行按静音处理（推断） |
| 《初恋サンカイメ》 | 2016-12-22 | 目标 Android 平板真机：标题、CONFIG TEXT/SOUND、主音量、LOAD、EXIT、正文/立绘已验证；全新流程推进到结局 `02_55`，`staffroll1` 后标题重入（17,342 条消息、164 次场景加载） | 16 条警告（未接入事件/原版缺失 SE）；m2att、particle3、mosaic、MPL 优先级等为显式非原版近似/加速 |
| 《ニュートンと林檎の樹》（《牛顿与苹果树》，中文补丁） | 2017-05-26 | 桌面普查 800 条（49,068 句，0 致命、0 拒存），走完四五线并返回标题；鉴赏、TIPS、设置、存读档已验证；MuMu 真实触摸通过主要功能与 OP 播放（记录 10） | 其他角色线只经普查；无原版对照与真机；数据缺少年修二语音 |
| 《恋ニ、甘味ヲソエテ２》（《尚有佳蜜伴恋心2》，中文补丁） | 2018-12-31 | 桌面普查 76 条（11,450 句，0 致命、0 拒存、无跳过命令），走完莉良线并返回标题；设置、存读档、履历、选择支、鉴赏已验证；MuMu 真实触摸通过主要功能、OP、结局与退出，荣耀 GT Pro 真机走过开头与鉴赏页（记录 11） | 其他三条线只经普查；无原版对照；雪花密度与速度未对照 |
| 《アイコトバ》（《密语》） | 2019-12-20 | 桌面普查 131 条（9,618 句，0 致命、0 拒存），标题、设置、存档、履历、选择支与结局返回标题已验证；MuMu 真实触摸通过剧情、存档与选择支（记录 10） | 未连续走完整条路线；无原版对照；真机只走过标题、附赠页与开头 |
| 《甜蜜女友2》（《アマカノ2》） | 2020-04-24 | 上游：桌面普查 4,458/4,458（49,227 句，试存 0 拒；2,069 个有台词场景全部播出），桌面存读档，MuMu 主流程与基础系统，荣耀 GT Pro 真机小段（约 50 句）；与原版 2.6.1.90 录屏对照 | 本轮目标 Android 平板未重测（按要求清理）；未走完整路线结局 |
| 《工口倫子シリーズVol2 人類最強性欲の嫁の実家》 | 2021-06-24 | 目标 Android 平板真机（联想 TB375FC，`--fes-boot`）：真实触摸完成标题、環境設定三页签（SYSTEM/TEXT/SOUND）、确认框、FULL/WINDOW 持久化、声音 RESET 等 UI；最终构建 13 个 UI/剧情用例通过（标题退出/配置结束 `exited`、消息窗 log/config/save/load/auto/hide/qsave，`story-qsave` `saves_written=1`）；`--read-skip`/`fullskip` 加速 `long2`/`long3` 各返回标题（`title_reentries=1`、`fatal=false`，`long3` 真实触摸 NEWGAME + `--compat-screen-rewrite-noop`）；逐项修复 ISSUE-154～167（含姓名/姓名背景遮罩对齐，记录 01） | 长跑显式加速且 `--silent-audio`，非原版逐帧/听感；`long2`/`long3` 运行于中间构建 `55d5...`，最终构建 `5b772...` 为 13 个 UI/剧情用例补验；`se.int/sys0.ogg`、`sys_config_sound` 1000/1100、`cc2_*`/`evh11a_0a.hg3` 等原数据缺件按警告保留；`story-return-yes` 的 `meswnd:btn[4]` 因 `sys_meswnd.hg3` 缺帧不可按；拖拽/滚轮/多指手势、后台恢复/检查点恢复与原版逐帧对照未验 |
| 《工口倫子シリーズVol3 人類最強性欲の嫁の姉》 | 2022-05-26 | 目标 Android 平板真机（联想 TB375FC，`--fes-boot`）：设备端 42 个 UI/剧情/EXTRA 用例全部 `fatal=false`（标题三页签配置、8 开关/14 确认位、文本/声音滑条与重置、字体选择、退出/返回、EXTRA seed 菜单/CG/SCENE/MUSIC、消息窗 log/config/auto/hide/save/qsave）；最终构建 `long1` 真实触摸 NEWGAME 长跑 `--read-skip`/`fullskip` 返回标题（`title_reentries=1`、`fatal=false`、`fes_unsupported_distinct=0`、`skip_advances=5150`，标题 EXTRA 入口解锁）；逐项修复 ISSUE-154～167（含姓名/姓名背景遮罩对齐，记录 01） | 长跑显式加速且 `--silent-audio`，非原版逐帧/听感；42 用例运行于中间构建 `55d5...`，最终构建 `5b772...` 补验 `config-system`/`config-end-yes`/`long1`；4 条警告为 `sys0.ogg`、单条窗口辅助提示、`ccm_01.hg3`、`I_h_06_999` 原数据缺件；`sys_config_text` 帧 30、`sys_config_sound` 1000/1100、EXTRA 缺帧/`attach`/回收率/重复标签与 `sys_meswnd` 按钮缺帧按警告保留；拖拽/滚轮/多指手势、未解锁 EXTRA 全量浏览与原版逐帧对照未验 |
| 《アマカノ2+》（《2+》） | 2023-04-28 | 上游：桌面普查 2,470/2,835（按要求提前停止，36,704 句，试存 0 拒；运动场景仅重跑 115/367），桌面存读档，MuMu 主流程与基础系统，荣耀 GT Pro 真机小段（约 60 句，含口型/眨眼）；与原版 2.6.1.92 录屏对照 | 最新一轮剩 365 个场景未跑（更早一轮曾跑完 2,835/2,835，仅开发用 `Z_debug_CG_FULL` 致命）；真机动作时约 25 fps；未走完整路线结局 |
| 《真・恋姫†英雄譚外伝 －白月の灯火－》 | 2023-12-22 | 目标 Android 平板真机：标题、環境設定 4 页签、重置确认、LOAD、ゲーム終了、web 确认、鑑賞/恋姫絵巻/楽曲夢想（调试清标志）等 UI 已验证；1920×1080 动态画布；已真机复验关闭 ISSUE-004/047；`RUN-KOIHIME-20261227-03` 以显式加速沿默认 `s_06a` 线从标题推进到终点 `s_06a_04_07` 并执行 `title` 返回标题（`title_reentries=1`、累计消息推进 9,941 次、`fatal=false`，记录 07） | 达成的是一条默认线的加速结局，非原版逐帧/时序/视听通关：`read-skip`/`fullskip`、画面重写/影片/音频等待跳过兼容参数全开，`movie ed` 等 6 段影片跳过（0 解码帧）、`--silent-audio`；已在同步 PR #20 后的构建（含 ISSUE-131 修复，`RUN-04`）重跑全程，同样到达 `s_06a_04_07` 返回标题（`title_reentries=1`、`audio_failures=0`、FES `unsupported_distinct=0`，`warnings=1` 仅 `line`）；其它路线（`s_06b`/`s_06c`/`s_06d`）与分支未覆盖；ISSUE-049 遮罩近似；`line` 常驻脚本数据未附带告警（ISSUE-130）；`bgm302` Ogg 尾页截断拒播已修复并真机复验（ISSUE-131，完整页播放、不完整尾页略过并计数）；EXTRA 回放/追加页未验 |

## 编译库发布契约

`.github/workflows/build-android-so.yml` 在构建与门禁通过后通过 GitHub Release 提供 Android `arm64-v8a` 编译库（以下为工作流契约，实际发布结果以 Actions 运行记录为准）：

- Release tag：`native-arm64-<7 位小写 ocs2_commit>-<GITHUB_RUN_NUMBER>`（正则 `native-arm64-[0-9a-f]{7}-[0-9]+`），正式 Release（`draft=false`、`prerelease=false`），tag 指向中转仓库本次工作流 commit（`GITHUB_SHA`），构建来源 ocs2 完整 40 位 commit SHA 写入 `BUILD_INFO.txt`。
- Release 标题：语义版本号 `v<major>.<minor>.<patch>`。新建 Release 时读取最新正式 Release 标题并递增 patch，仓库尚无正式 Release 时从 `v1.0.0` 开始；若最新正式 Release 标题不符合该格式则显式失败，避免重号。原有两条正式 Release 标题已迁移为 `v1.0.0`、`v1.0.1`；tag 与资产契约保持不变。
- 固定 4 个资产：`libcs2_player_android.so`、`libc++_shared.so`、`SHA256SUMS`（仅两库的 `sha256sum` 格式行）、`BUILD_INFO.txt`（保留 `ocs2_commit` 完整 40 位提交及 rust/cargo_ndk/ndk/target/tag/run 等来源字段）。
- 发布前门禁：导出 `ANativeActivity_onCreate` 与 `android_main`；引擎 `NEEDED` 含 `libc++_shared.so`；两库 ELF `LOAD` 段 `Align >= 0x4000`（16 KB 对齐）；`SHA256SUMS` 与实际 SHA-256 一致；`BUILD_INFO.txt` 的 `ocs2_commit` 与 checkout 的 `HEAD` 一致；产物目录恰含上述 4 个文件。
- 发布条件：`schedule`、`repository_dispatch`（`client_payload.ref` 为空/`main`），或 `workflow_dispatch` 的 `ocs2_ref` 为空/`main`。指定其他 ref 时只构建并上传 Actions artifact，不创建 Release（避免污染 latest）。
- 幂等/防覆盖：目标 tag 或 Release 已存在时不覆盖；仅当已有正式 Release 的 4 个资产与本次构建逐字节一致时视为幂等成功，否则显式失败（`refusing to overwrite`）。
- 令牌：`OCS2_TOKEN` 仅用于只读 checkout 私仓 `SIRENA-Core/ocs2`，不用于发布，不写入日志或仓库文件；发布 job 仅使用内置 `github.token`，权限只授予该 job `contents: write`，顶层保持 `contents: read`。
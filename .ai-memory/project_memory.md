# 项目记忆：机甲大战怪兽

## 项目概况
- 单文件 HTML5 Canvas 2D 竖版飞机射击游戏，入口 `index.html`（约 1.9 万行），Vite 构建，GitHub Pages 部署。
- 14 关、25 种小怪、14 个 Boss，4 枚勋章（通关/精准/无伤/救援），救援、地面目标、武器、僚机、磁极、冲刺、合金成长、8 条永久升级、3 台战机。
- 存档：`localStorage` 键 `mecha_vs_monsters_save_v1`；续玩快照 `mecha_vs_monsters_run_v1`；最近一次词缀记录 `mecha_vs_monsters_mutators_v1`。

## 当前阶段
- Sprint 1 已完成并验证：冲刺全端可用、炸弹库存/手动、难度分层（普通/困难/噩梦）、结算星级。
- Sprint 2 已完成并验证：波次清场门禁、救援战术回报、第 3 波精英事件、连击过载与 ACE 条件。
- Sprint 3 已完成并验证：合金经济、8 条永久升级、三选一模块、第 13 关「日冕矿带」与赫利俄斯。
- Sprint 2/3 已提交并推送（`3325d89`）。
- Sprint 5A 已完成、提交并推送（`d4e0efb`）：确定性攻击语法库 + 预警渲染、voidlord/dragon/helios 剧本化、10/18 小怪改为纯撞击、编队齐射与真实安全柱。
- Sprint 5B 已完成：14/14 个 Boss 全部使用 `BOSS_SCRIPTS` 确定性剧本；新增 fan/path/cloud 预警与 `BOSS_SPECIALS`，保留各 Boss 独有机制。
- 视觉差异化 Sprint 已完成：三战机外观/机制/武器形态三分；14 Boss 专属弹型 + 移动签名 + `sideSweep` 安全走廊；14 关近景剪影 + 空气层。
- 以上全部已提交并推送（`ed620e9`）；P0 之后工作区由 P1-A 改动接管。
- 2026-11-29 端到端回归验证：14 关 / 14 Boss / 25 种小怪 / 102 个 Boss 招式全部通过（详见 `.ai-memory/20261129/daily.md`）。
- 2026-11-29 P0 重玩性增强批次已实现、提交并推送（`b1fffbc`）：8 种编队图案 + `dir` 侧向进场、按波次抽取的词缀（Mutator）系统、Juice 三件套（zoom punch / 分级 hitStop + Boss 慢镜 / 连击音阶 + 救援僚机）。
- 2026-11-29 P1-A 已实现（工作区未提交）：玩家精确受击点 `PLAYER_HIT_R=3.5` + per-ship `hitRadius` + 核心光点；亲子难度档（第 4 档、排第一）与难度字符串 id 存档迁移。
- 下一步：把 P1-A 提交；随后按需推进 P1-B（DDA）/ P1-C（规则型模块）/ P2（每日种子、无尽、Boss 双 deck）。

## 关键决策
- 移动端性能：DPR 上限、60fps 调度、画质档位、微信内置浏览器运行时自适应降画质（已提交 `b780a84`）。
- 移动端操作按钮：拖动模式沿右边缘纵向排布（炸弹最低、冲刺其上、磁极最高），避开居中血条与机体活动区；摇杆模式排在射击键上方；按钮直径 60px。
- 游戏设计方向：参考《傲气雄鹰》的短关卡、救援、多阶段 Boss、永久成长；但不照抄重度刷取经济，保持轻量。
- Boss 改造原则：一个 Boss 一个规则；部位破坏有取舍；核心暴露做成 6 秒窗口；狂暴不清屏白送。
- 弹幕可读性：所有伤害弹道从固定几何发射（环形缺口/纵向轨道/固定落点），预告先于伤害，禁止随机散弹。
- Boss 剧本：`move → tele → fire → recover` 单招式串行，按血量阶段切换固定 deck；普通攻击与特殊攻击不重叠。
- 小怪攻击：多数小怪纯撞击；少数炮手按编队同步齐射，同时只允许 1 组蓄力，并保证一条真实无弹安全柱。
- 波次节奏：时间下限 + 清场门禁 + 6 秒宽限，兼顾高手与新手。
- 成长经济：合金只做轻量永久成长（8 线永久升级），不做随机抽取与重度刷取。
- 场外机制：日珥横扫使用固定阴影掩体，Boss 战期间抑制，保证读招空间。
- 存档向后兼容：新增字段一律给默认值，旧存档可直接读取。
- 战机差异化：同一拾取物在不同机体上形态与数值不同（激光宽度/数量、霰弹 5/7/3、火箭 3/3/2），护盾交互也按机体分派；不只做换色。
- Boss 差异化：弹型/颜色/旋臂参数/移动缺口由 `BOSS_SIGNATURES` 驱动，每个 Boss 至少 3 招签名；新增招式必须先有预警与真实缺口。
- 背景层次：远景（既有）+ 空气层（色雾/体积光/尘埃/暗角）+ 近景边缘剪影三层；剪影不进入战斗判定区。
- 编队图案与进场方向解耦：`pattern` 只决定出生坐标/进场速度，`dir` 决定从 `top` / `left` / `right` / `both` 入场；8 种图案 `line/v/wave/column/cross/spiral/scatter/pincer`，旧数据缺 `dir` 时行为不变。
- 侧向入场必须先预警：`standby` 阶段在左右边缘画光带 + 向内箭头 ≥0.9 秒，之后才 `sideEnter`；这段时间敌人不移动、不开火。
- 词缀（Mutator）按「波次」投放而不是单只怪：同一波共享外观与属性；词缀只改敌人属性/死亡行为/掉落，绝不改弹幕几何。`magnetic` 只牵引同类敌人位置，不弯折玩家子弹。
- 词缀种子：`seed = hashSeed(levelIndex+1, levelRuns[level]+1)`，`levelRuns` 入存档；前 3 关固定 0 个，最多 2 个，普通难度双词缀率 ≤25%。
- 手感参数：`punchZoom(amp)` 使 `game.zoom` 在 0.15s 内 1.0→1.03→1.0；小型击杀 hitStop 0.04s、精英 0.15s；Boss 死亡 0.4s hitStop + `timeScale=0.25` 持续 1.2s。`timeScale` 只乘到 `update(dt)` 与 `game.time`，不影响 DOM HUD 与音频。
- 玩家精确受击点与视觉体量解耦：`PLAYER_HIT_R=3.5`，`SHIP_TYPES[].hitRadius` 覆盖（天狼 3.5 / 壁垒 4.5 / 游隼 3.0）；与敌弹阈值 = `hitRadius + bullet.radius`。改 `visual.scale` 或亲子档 `visualScaleMod` 都不影响受击范围。最终仍为起始值 3.5（调整 0 次）：像素验证确认光点可见、判定不随缩放；人工擦弹手感仍待在实机第 3 关复核。
- 核心光点：半径 `hitRadius × 1.2`，白核 + 青色外发光，无敌期 8Hz alpha 闪烁，在弹幕/特效/机体之后绘制；不随任何视觉缩放变化。
- 亲子档固定 `DIFFICULTIES[0]`，显示「👨‍👧 亲子」；只降压不降血：`bulletSpeed 0.75`、`enemySpeed 0.90`、护盾上限 +2、无敌 1.5s、`bulletCap 90`、波次宽限 10s、救援 30s（下落 ×0.6）、`visualScaleMod 0.7`；Boss 血量倍率 1.0、关卡/Boss 剧本不变。
- 难度存档改为稳定字符串 id（`family/normal/hard/nightmare`）；旧数字 0/1/2 在 `loadSave`/旧快照里迁移为 normal/hard/nightmare。进度键保持旧格式：普通 `idx`、困难 `idx_1`、噩梦 `idx_2`，亲子 `idx_family`。

## 待办（Sprint 4 摘要）
- Sprint 4：相位机制通用化 + 第 14 关「相位回廊」双核 Boss（已完成，随 `ed620e9` 上线）。
- 旧 Boss 随机攻击分支已成为不可达死代码（`if (!scriptedBoss)` 三条路径全部不可达），后续可单独清理（低优先级，避免大范围删除风险）。
- 详细波次、数值、Boss 阶段见 `.ai-memory/20261108/daily.md`。

## Glossary
| 术语 | 规范名称 | 定义 | 记录日期 |
|---|---|---|---|
| 观测链接 | Observation Link | 第 14 关双核 Boss 的同步伤害机制：4 秒内两侧伤害差 < 15%，否则低血侧回血并反击 | 2026-11-08 |
| 日珥横扫 | Solar Flare Sweep | 第 13 关的横向扫场事件，玩家需进入矿船残骸阴影躲避 | 2026-11-08 |
| 日冕矿带 | Coronal Belt | 第 13 关关卡名，日冕主题，含 solaris / flarejet / cinder 与赫利俄斯 Boss | 2026-11-08 |
| 赫利俄斯 | Helios | 第 13 关 Boss「日冕铸炉·赫利俄斯」，排气口破坏后核心暴露 6 秒 | 2026-11-08 |
| 合金 | Alloy | 关卡结算获得的永久升级货币 | 2026-11-08 |
| 过载 | Overload | 每 10 连击触发的 6 秒射速强化状态 | 2026-11-08 |
| 相位匹配 | Phase Matching | 第 14 关核心机制：同色子弹穿透、异色伤害；同色敌人全额伤害 | 2026-11-08 |
| 输出窗口 | Damage Window | 破部位后核心短暂暴露（如 6 秒 ×2 伤害），替代永久增伤 | 2026-11-08 |
| 攻击语法库 | Attack Library | `ATTACK_LIB`：环形缺口 / 纵向轨道 / 固定扇形 / 提前落点四种确定性弹道生成器 | 2026-11-08 |
| 剧本 deck | Boss Script Deck | 每个 Boss 按血量阶段维护固定招式序列，`move → tele → fire → recover` 串行执行 | 2026-11-08 |
| 编队齐射 | Formation Volley | 同波次炮手由 FireDirector 统一蓄力同步发射，同时只允许 1 组，并保留真实无弹安全柱 | 2026-11-08 |
| 安全柱 | Safe Column | 预警阶段用蓝色高亮标出的纵向无弹通道，宽度与位置在发射前固定 | 2026-11-08 |
| 纯撞击单位 | Collision-only Unit | `fireRole: 'none'` 的小怪，不发射子弹，只通过移动/俯冲碰撞施压 | 2026-11-08 |
| 极性弹幕 | Polarity Bullet | `pol` / `polFromBoss` 生成的磁极颜色子弹，预警颜色跟随 Boss 当前极性 | 2026-11-08 |
| 特殊机制注册表 | Boss Specials | `BOSS_SPECIALS`：无法用纯几何表达的招式实现（墨云、冲锋、重力井、EMP、召唤等） | 2026-11-08 |
| 冲锋路径预警 | Charge Path | `path` 预警类型：从 Boss 到锁定终点的粗虚线 + 落点十字，伤害发生前完整可见 | 2026-11-08 |
| Boss 视觉签名 | Boss Signature | `BOSS_SIGNATURES`：每个 Boss 的弹型、主色、移动轴、缺口位置与旋臂参数的统一配置 | 2026-11-14 |
| 侧向弹墙 | Side Sweep | 从左右边缘推出纵向弹列，只留一条横向安全走廊；与纵向压墙 `sweep` 互补 | 2026-11-14 |
| 安全走廊 | Safe Corridor | `hsafe` 预警高亮的整条横向无弹带，用于侧向弹墙的读招 | 2026-11-14 |
| 生态框景 | Biome Frame | 每关两侧的近景剪影层，类型由 `BIOME_FRAMES` 指定 | 2026-11-14 |
| 空气层 | Ambient Overlay | 关卡色雾、体积光、尘埃/余烬、速度线与暗角的合成层 | 2026-11-14 |
| 编队图案 | Pattern | `LINE/v/wave/column/cross/spiral/scatter/pincer` 8 种出生队形；只决定出生几何，不做随机弹道 | 2026-11-29 |
| 进场方向 | Entry Dir | `dir` 字段：`top`（默认）/`left`/`right`/`both`；侧向入场有 ≥0.9s 边缘预警 | 2026-11-29 |
| 词缀 | Mutator | 按波次施加的敌人属性变体（swift/armored/splitter/golden/magnetic/swarm/silent），只改属性与外观 | 2026-11-29 |
| 词缀种子 | Mutator Seed | `hashSeed(关卡, 该关累计游玩次数)`；同一 seed 必得同一组词缀，可复现 | 2026-11-29 |
| 镜头冲击 | Zoom Punch | 大型敌人击杀时 `game.zoom` 0.15s 内 1.0→1.03→1.0，与 shake 叠加 | 2026-11-29 |
| 时间膨胀 | Time Scale | Boss 死亡慢镜：0.4s hitStop 后 `timeScale=0.25` 持续 1.2s，只作用于 update dt | 2026-11-29 |
| 连击音阶 | Combo Pitch | `sfx(type, pitch)` 的 `pitch` 为半音；每 5 连击 +1，上限 +12，断连归零 | 2026-11-29 |
| 救援僚机 | Rescue Wingman | 救回幸存者后跟随 20s 的临时僚机，绿色救援舱 + 小人剪影，复用 wingmen 管道 | 2026-11-29 |
| 精确受击点 | Hit Core | 玩家唯一会被敌弹命中的小圆，半径 `hitRadius`（默认 3.5px），与视觉缩放解耦 | 2026-11-29 |
| 核心光点 | Hit Core Dot | 精确受击点的可视化：白色内核 + 青色外发光，半径 1.2×hitRadius，无敌期 8Hz 闪烁 | 2026-11-29 |
| 亲子档 | Family Difficulty | 排在第一位的第四档：慢弹、厚盾、长无敌、低弹量、长宽限、慢救援；不降 Boss 血量 | 2026-11-29 |
| 视觉缩放倍率 | Visual Scale Mod | `DIFFICULTIES[].visualScaleMod` 只作用于玩家/僚机绘制，不影响碰撞与核心光点 | 2026-11-29 |

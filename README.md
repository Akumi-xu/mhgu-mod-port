# MHGU 武器移植与验收技能 · MHGU weapon porting skill

**v1.1.0 · Codex skill · 中文 / English**

[下载技能 ZIP / Download the skill ZIP](https://github.com/Akumi-xu/mhgu-mod-port/releases/download/v1.1.0/mhgu-mod-port-v1.1.0.zip) · [发布说明 / Release notes](https://github.com/Akumi-xu/mhgu-mod-port/releases/tag/v1.1.0)

## 中文

这套 Codex 技能用于将其他作品的武器招式移植到《怪物猎人 XX / Generations Ultimate》时，组织原作取证、派生实按和逐招音画验收。技能正文与三份参考手册均提供中文和英文。适合已有 MHGU 移植工程、源动作资料和可运行测试环境的制作者。

### 安装和使用

1. 下载 ZIP 并解压，把整个 `mhgu-mod-port` 文件夹复制到用户的 `~/.codex/skills/`。检查最终路径为 `~/.codex/skills/mhgu-mod-port/SKILL.md`。
2. 在 Codex 中打开自己的 MOD 工程并开始新对话。例如：“使用 `$mhgu-mod-port` 验收太刀。先实按气刃Ⅰ接突刺再接上挑，检查刀与鞘到回待机，再核对反击成功音。”
3. 指明游戏与工具版本、底包、目标变体、源资料及副本测试目录。项目有自己的入口脚本、动作表和录制工具时使用项目配置。更新时替换技能目录，卸载时删除该目录。技能由 Markdown 和 YAML 构成，安装无需编译。

### 特效版本选择

可只做普通特效版、只做全特效版，或同时交付两版。普通版通过官方 Recomp 与 Forge 加载，沿用游戏入口和 GU 绘制能力。全特效版通过匹配的自定义 Recomp 宿主绘制已选的专用网格、光带、遮挡及折射层。两版共用动作、判定和音效。[双版制作与验收步骤](mhgu-mod-port/references/audio-and-effects.md#普通特效版与全特效版怎么做)

v1.1.0 已同步本机的武器与刀鞘缩放、摇杆响应、肩键布局及 Android APK 启动载荷验证流程。 [动作与输入回归](mhgu-mod-port/references/motion-and-input.md#移动缩放与输入专项回归)

### 优点与局限

| 优点 | 使用条件与局限 |
| --- | --- |
| 同一招按前招、按键和成立条件分开测。能查出动作号正确、刀却短暂挂背，以及移动抢走合法短按等问题。 | 每种书页、形态和支持的入口都会增加实机用例。间歇吞键还需要重复输入、同步取样。 |
| 从待机、动作混合、换手到收势一起检查猎人、武器和鞘。先平地，再台阶，最后空中与落地。 | 案例来自太刀和盾斧。其他武器、平台、骨架或游戏版本要重新核对轨道、握点、窗口和坐标。 |
| 按招式事件区分共有挥刀、成功提示和实际追击。实战录音可找出漏层、怪物声遮蔽及多段叠加削波。 | 需要原作素材或录像、可运行的 GU 环境、输入与音画取证工具。技能本身提供流程，游戏、提取器、自动实按工具和实录由使用者准备。 |

案例来自 Windows Recomp／Forge 的 60 fps 测试和部分 Android RP5 专项实测，其中太刀派生回归使用 Recomp 0.21.7 和 Forge 2.0.0。本版核验了技能格式、包内引用和示例配置。其他平台及新项目的兼容性需要各自实测。音画范围是武器和猎人自身的招式，环境反馈沿用目标游戏。

[技能正文](mhgu-mod-port/SKILL.md) · [范围与精度](mhgu-mod-port/references/scope.md) · [动作与输入](mhgu-mod-port/references/motion-and-input.md) · [音画验收](mhgu-mod-port/references/audio-and-effects.md)

## English

A bilingual Chinese/English Codex skill for porting weapon moves to Monster Hunter Generations Ultimate (MHXX / MHGU). It guides source-game research, controller tests and per-move audio and effects checks. It is intended for mod authors with an existing project and a runnable test environment.

### Install and use

1. Download and extract the ZIP linked above. Copy the entire `mhgu-mod-port` folder to `~/.codex/skills/`. The resulting path should be `~/.codex/skills/mhgu-mod-port/SKILL.md`.
2. Open the mod project in a new Codex chat and invoke `$mhgu-mod-port`. For example, ask it to test Spirit Blade I into a thrust and rising slash, track the weapon and sheath through recovery, then verify the successful counter cue.
3. Supply the game and tool versions, base build, target variants, source references and a separate test installation. Use your project's own setup, motion tables and capture tools. Replace the skill folder to update, or remove it to uninstall. The Markdown and YAML files need no build step.

### Choosing an effects edition

Build standard effects, full effects, or both. The standard edition uses stock Recomp, Forge, GU rendering and the existing game entry. The full edition uses a matching custom Recomp host for selected meshes, ribbons, occlusion and refraction. Both share motion, combat resolution and sound. [Edition comparison, build steps and verification](mhgu-mod-port/references/audio-and-effects.en.md#building-the-standard-effects-and-full-effects-editions)

v1.1.0 also covers weapon and sheath scale, stick response, shoulder layouts, and verification of the plugin and assets loaded by a custom Android APK. [Motion and input regressions](mhgu-mod-port/references/motion-and-input.en.md#movement-scale-and-input-regressions)

### Strengths and limitations

| Strength | Practical limitation |
| --- | --- |
| Tests each predecessor, input and condition. A correct action ID can still hide a sword snapping to the back or movement consuming a buffered tap. | Scrolls, weapon forms and alternate entries increase the number of in-game trials. Intermittent failures need repeated inputs and synchronized observations. |
| Tracks the hunter, weapon and sheath from idle through blending, hand-off and recovery. Ground routes come first, then ledges, aerial routes and landing. | The examples come from Long Sword and Charge Blade. Recheck attachment bones, timing windows and coordinates for each weapon, platform and version. |
| Separates swing sounds, counter confirmation and delayed hits. Capturing the battle mix helps find missing layers, masked cues and clipping. | You supply source material or footage, a working GU environment, input instrumentation and capture tools. The distribution contains the workflow. |

The cases draw on 60 fps Windows Recomp and Forge testing and targeted Android tests on a Retroid Pocket 5. The Long Sword route regression used Recomp 0.21.7 and Forge 2.0.0. The release checks cover skill format, bundled references and interface metadata. Other platforms and new projects require their own gameplay tests. Imported audio and effects are limited to moves belonging to the weapon or hunter. Environmental feedback comes from the target game.

[Skill guide](mhgu-mod-port/SKILL.en.md) · [Scope and fidelity](mhgu-mod-port/references/scope.en.md) · [Motion and input](mhgu-mod-port/references/motion-and-input.en.md) · [Audio and effects](mhgu-mod-port/references/audio-and-effects.en.md)

# Start-Up Alarm 项目设计日志 / Project Design Journal

> **记录说明 / Record note**  
> 本文件根据前期头脑风暴、资料调查与方案讨论整理而成。由于原始活动日期尚未提供，各条目如实标记为“活动日期未知”，并注明回溯整理日期；如果之后能够从会议记录、文件历史或实验照片中恢复真实日期，应以可追溯证据更新，不应虚构日期或测试结果。  
> This journal has been reconstructed from early brainstorming, research, and design discussions. Because the original activity dates were not provided, each entry is honestly marked “activity date unknown” and includes the reconstruction date. If the actual dates can later be recovered from meeting records, file history, or experiment photographs, update them using that traceable evidence; do not invent dates or test results.

**项目 / Project:** Start-Up Alarm — Gentle-Wake Alarm Clock  
**记录整理日期 / Compilation date:** 21 July 2026  
**作者 / Author(s):** [填写姓名 / Insert name(s)]  
**当前阶段 / Current phase:** 原型材料确认、到货等待与测试准备 / Prototype material confirmation, awaiting delivery, and test preparation

## 证据状态 / Evidence-status key

| 状态 / Status | 含义 / Meaning |
| --- | --- |
| `confirmed-primary` | 已由制造商数据手册、官方原理图或其他一手资料确认 / Confirmed by a manufacturer datasheet, official schematic, or other primary source |
| `confirmed-inspection` | 已通过项目文件、实物检查或测量确认 / Confirmed by project-file review, physical inspection, or measurement |
| `user-stated` | 来自团队陈述，尚未由独立证据验证 / Stated by the team but not yet independently verified |
| `inferred` | 基于现有信息作出的工程推断 / Engineering inference based on available information |
| `unknown` | 信息不足，尚不能作出结论 / Insufficient information to reach a conclusion |
| `conflict` | 当前记录中存在互相矛盾的信息 / Conflicting information exists in the current record |

---

# 中文版

## 条目 01：初始头脑风暴与功能构想

**活动日期：** 未知；本条于 2026 年 7 月 21 日回溯整理  
**记录类型：** 回溯整理  
**设计阶段：** 初始构想  
**参与者：** [填写姓名]

### 本次目标

定义一款床头闹钟的核心使用体验。产品希望同时支持睡前音频播放和渐进式唤醒，并通过底座交互减少用户在半睡眠状态下直接关闭闹钟后继续入睡的可能性。

### 初始功能需求

| ID | 功能 | 初始定义 | 当前状态 |
| --- | --- | --- | --- |
| F-01 | 睡前音频播放 | 用户可在睡前从设备提供的音频库中选择并播放歌曲。 | `user-stated` |
| F-02 | 渐进式唤醒 | 在设定的叫醒时间前 10 分钟启动预配置的自然声音唤醒音频与灯光，并逐步提高音量和亮度，以实现较柔和的唤醒过程。 | `user-stated`；渐变曲线、起始值和最大值尚未定义 |
| F-03 | 底座确认关闭 | 用户必须将闹钟放回底座，才能彻底终止正在进行的闹铃。 | `user-stated`；暂停、贪睡及已在底座时的行为尚未定义 |
| F-04 | 本地参数设置 | 用户可在设备上调节当前时间、闹钟时间、闹铃选择和音量。 | `user-stated`；参数范围、保存方式和交互流程尚未定义 |

### 设计意图

初始构想将“舒缓入睡”和“主动起床”结合在同一产品中。渐进的声光输出用于降低突然响铃带来的刺激；底座则既是物理交互点，也可能承担设备检测与充电功能。

### 反思与局限

这一阶段建立了清晰的体验方向，但功能仍主要以定性语言描述。“轻柔”“逐步提高”和“彻底关闭”等表述尚不能直接测试，需要在后续阶段转换为可测量的时间、亮度、声压级、状态转换和容错要求。此外，必须明确闹钟在入睡前是否应离开底座，以及当设备在闹铃开始时已经位于底座上时，系统应如何响应。

### 下一步

1. 将各项用户体验转化为可测量的验收条件。
2. 比较显示、音频、灯光、输入、存储、底座检测与供电的实现方案。
3. 明确正常关闭、贪睡、断电重启和外设故障时的系统行为。

---

## 条目 02：可行性调查与设计权衡

**活动日期：** 未知；本条于 2026 年 7 月 21 日回溯整理  
**记录类型：** 回溯整理  
**设计阶段：** 技术探索  
**参与者：** [填写姓名]

### 本次目标

提出第一版电子系统方案，并调查可能影响照明舒适度、音频质量、产品尺寸和续航能力的关键因素。

### 初始实现方案

团队计划以 ESP32-S3 开发板作为控制平台，并使用 SD 读卡器、LCD 显示模块、旋钮输入、功放模块与扬声器、RGB 灯带等模块搭建早期原型。此时的清单用于探索可行性，并不代表已经完成具体型号选择或电气兼容性验证。

### 调查结果与工程影响

| 主题 | 调查与分析 | 对设计的影响 | 资料/证据状态 |
| --- | --- | --- | --- |
| 白光质量 | 前期调查曾考虑使用带独立白光通道的 RGBW 灯带，以获得更适合床头使用的白光。 | 在当前原型阶段，RGB 或 RGBW 均可按现有材料使用，只要其电气接口和供电条件与原型兼容；本阶段不安排两者的专项对比实验。 | `user-stated`；最终使用型号以实际到货材料为准 |
| 音频播放 | 由于唤醒内容以自然声音为主，扬声器与功放需要提供清晰、稳定且音量足够的播放效果。 | 进一步的声学优化不是当前阶段重点；材料到货后先验证基本播放质量和可用音量。 | `user-stated`；物理测试尚未执行 |
| 功耗与充电 | MCU、SD 卡、显示、音频功放和灯带可能在唤醒阶段同时工作；其峰值电流、平均能耗和发热会影响电源架构、储能容量、续航及充电时间。 | 在确定电源管理模块和充电底座之前，需要按工作模式建立功耗预算，并检查最坏情况下的峰值负载。 | `inferred`；原始调查来源未附，计算与实测均未完成 |

### 阶段性决定

- 原型照明不再以 RGB 与 RGBW 的比较作为阶段目标，优先使用现有且电气兼容的灯光模块。
- 音频阶段目标收敛为验证自然声音能够清晰、稳定地播放，并达到可用音量。
- 在锁定电源管理方案之前，先建立待机、播放、渐进唤醒、最大声光输出及充电状态下的功耗预算。

### 反思与局限

本次调查帮助团队识别了照明、音频和功耗之间的基本关系。为了避免在非核心问题上投入过多时间，原型阶段将优先验证各功能是否能够稳定实现，再根据实际测试结果决定是否需要进一步优化。

### 下一步

1. 等待材料到货，并核对实物型号、接口和供电要求。
2. 依次验证显示、音频、灯光、存储、微动开关、底座检测和供电等基础功能。
3. 将测试结果及时反馈到同步进行的电路设计中。

---

## 条目 03：功能范围修订

**活动日期：** 未知；本条于 2026 年 7 月 21 日回溯整理  
**记录类型：** 回溯整理  
**设计阶段：** 方案收敛  
**参与者：** [填写姓名]

### 本次目标

根据前期讨论降低不必要的产品复杂度，明确原型需要验证的核心体验，并更新显示、音频内容和底座充电相关要求。

### 设计变更记录

原始记录没有逐项保存讨论理由；下表中的理由属于基于功能变化作出的工程推断，仍需由参与讨论的团队成员确认。

| 决策 ID | 原方案 | 修订方案 | 预期理由（`inferred`，待团队确认） | 新增限制或风险 |
| --- | --- | --- | --- | --- |
| D-01 | 原 LCD 显示模块（具体类型未记录） | 改用更简洁的 LCD 断码屏 | 当前交互主要围绕时间、闹钟状态和少量图标，不需要复杂图形界面；简化视觉信息层级和软件范围。 | 可显示内容受段码布局限制；具体屏幕、驱动方式、可读性和功耗尚待验证。 |
| D-02 | 音频库的更新权限尚未定义 | SD 卡保存预先配置的固定音频库；用户可从库中选择，但产品界面不提供新增、删除或替换音频的功能。 | 减少文件管理、格式兼容和异常文件处理的范围，并提高原型测试的一致性。 | “固定”是产品范围决定，不是 SD 卡本身不可修改；是否允许维护人员更新内容仍需定义。 |
| D-03 | 底座主要用于彻底关闭闹铃 | 底座同时承担彻底关闭闹铃的确认交互和充电功能。 | 将每日归位行为与补充电量结合，降低用户单独充电的操作负担。 | 具体充电方式和电气实现需要与最终采用的电源管理硬件保持一致。 |
| D-04 | 使用旋钮完成本地设置 | 改用微动开关完成全部本地输入操作。 | 使用离散按键简化原型输入结构，并使每项操作具有明确的触发动作。 | 按键数量、功能分配和长按/短按逻辑需要在固件与界面中统一。 |

### 阶段性结果

经过功能收敛，原型的目标不再是提供开放的媒体播放器或复杂图形界面，而是验证一组受控的睡前音频、渐进声光唤醒、底座确认关闭和充电体验。原型材料已经在独立的 Notion 笔记中进一步确定，输入方式也已从旋钮统一调整为微动开关。

### 已确认的范围调整

- 原型阶段不专门比较 RGB 与 RGBW；使用现有且兼容的灯光模块。
- 所有本地输入均使用微动开关，不再使用旋钮。
- 详细材料及型号以项目的 Notion 材料笔记为准；本日志仅保存本阶段的材料快照，不作为另一份独立采购清单。

### 下一步

1. 等待材料到货并完成实物核对。
2. 准备分模块测试记录，同时根据已选材料继续推进电路设计。

---

## 条目 04：原型材料确认与测试准备

**活动日期：** 未知；本条于 2026 年 7 月 21 日回溯整理  
**记录类型：** 回溯整理  
**设计阶段：** 材料确认与测试准备  
**参与者：** [填写姓名]

### 本次目标

记录原型材料已经完成详细规划，并将项目重点转入材料到货后的功能测试和同步电路设计。

### 材料记录

完整材料与采购信息统一维护在 Notion 笔记 [test — Prototype Material List](https://app.notion.com/p/test-a3ccf7d6e97983b7afd501ef2e84e181?source=copy_link) 中。以下内容是本次记录所对应的材料快照。除另有标注外，所有选型目前均为 `user-stated`；到货后通过实物核对的项目才能更新为 `confirmed-inspection`。

#### 电子元件

- ESP32-S3-WROOM-1-N8R2 模组；该订购型号包含 8 MB Flash 和 2 MB PSRAM，型号信息已由 [Espressif 官方数据手册](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)确认。
- 定制 LCD 断码屏；原型阶段暂用 50963 LCD 断码屏替代，具体制造商、型号后缀和引脚资料尚未记录。
- SD3078 实时时钟模块。
- BQ25628E Power Path 充电方案；原型阶段暂用 BQ24133 方案替代。
- 3.3 V 升降压转换器，具体型号尚未记录。
- Qi 无线充电接收与发射模块，具体型号尚未记录。
- 锂电池 PCM 保护板，具体型号和保护阈值尚未记录。
- 3000 mAh、3.7 V、18650 锂离子电池；具体电芯制造商和型号尚未记录。
- 16 GB SD 卡。
- 6 × 6 × 5 mm 开关；团队暂称为微动开关，具体器件类型需到货后根据实物确认。
- SS12D10G5 开关；具体制造商与开关类型需由实物或数据手册确认。
- microSD 读卡器。
- NS4168 数字音频功放模块。
- 50 mm、4 Ω、3 W 全频扬声器。
- 侧发光 LED，具体型号和数量尚未记录。
- PWM LED 驱动器，具体型号尚未记录。
- 霍尔效应传感器，具体型号尚未记录。

#### 其他材料

- PMMA 导光板。
- 光扩散膜。
- 背光反射膜。
- 磁铁。

采购价格和数量尚未填写，本日志不作推定。材料到货后，应以实物标签、版本、接口和制造商资料核对上述记录，并在每份测试记录中注明实际使用的器件。

需要特别说明的是，BQ25628E 与 BQ24133 只能视为不同充电方案之间的原型阶段临时替代，而不是直接兼容的器件替换。根据 TI 官方资料，[BQ25628E](https://www.ti.com/lit/ds/symlink/bq25628e.pdf) 是 I²C 控制的单节电池充电器并集成 NVDC Power Path；[BQ24133](https://www.ti.com/lit/ds/symlink/bq24133.pdf) 是独立控制的 1–3 节充电器，并采用不同的配置和功率路径实现。电池、PCM、Qi 接收模块与充电方案的电压、电流、温度检测和保护关系必须在上电前分别核对。

### 当前开发重点

当前正在等待材料到货。到货后，项目将从单个模块开始进行基本功能测试，再逐步验证模块之间的配合。每次测试应记录器件型号、连接方式、固件版本、预期结果、实际结果以及发现的问题。

电路设计与硬件测试同步推进。电路中的供电、接口和连接方案以已选材料的制造商资料为初始依据，并根据实物测试结果持续修正。这样可以避免电路设计长期停留在假设上，也能及时发现材料与预期不一致的问题。

### AI 协助方式

AI 用于整理资料、协助检查电路与代码、记录测试结果和追踪设计变更。AI 输出不作为最终验证证据；具体器件参数需要以制造商资料和实物测试为准。

### 当前结论

原型材料规划已经完成，项目当前处于等待到货和准备测试的阶段。实物测试尚未开始，电路设计正在同步推进；测试结果将用于确认或修正电路连接及后续固件实现。

当前 PlatformIO 项目仍以 `esp32-s3-devkitc-1` 为构建目标，而材料清单选择的是 ESP32-S3-WROOM-1-N8R2 模组。前者可继续服务于早期固件验证，但不能代替后者在定制电路中所需的供电、启动、下载、天线净空和外围支持设计。

---

# English Version

## Entry 01: Initial Brainstorming and Functional Concept

**Activity date:** Unknown; retrospectively reconstructed on 21 July 2026  
**Entry type:** Retrospective reconstruction  
**Design stage:** Initial concept development  
**Participants:** [Insert name(s)]

### Objective

Define the core user experience for a bedside alarm clock. The product is intended to support both bedtime audio playback and a gradual wake-up routine. A docking interaction is also intended to reduce the likelihood of a user dismissing the alarm while half asleep and immediately returning to bed.

### Initial Functional Requirements

| ID | Function | Initial definition | Current status |
| --- | --- | --- | --- |
| F-01 | Bedtime audio playback | The user can select and play a song from the audio library provided by the device before going to sleep. | `user-stated` |
| F-02 | Gradual wake-up sequence | Preconfigured nature-sound audio and lighting begin 10 minutes before the set wake time. Volume and brightness then increase progressively to provide a gentler transition into wakefulness. | `user-stated`; ramp shape, starting levels, and maximum levels remain undefined |
| F-03 | Dock-to-dismiss interaction | The user must return the alarm clock to its dock to dismiss an active alarm completely. | `user-stated`; pause, snooze, and already-docked behaviour remain undefined |
| F-04 | Local parameter adjustment | The user can adjust the current time, alarm time, alarm selection, and volume on the device. | `user-stated`; ranges, persistence, and interaction flow remain undefined |

### Design Intent

The initial concept combines a calming bedtime routine with an interaction that encourages the user to get up in the morning. Gradual audio and light output are intended to avoid an abrupt wake-up experience. The dock acts as a physical interaction point and may also provide device detection and charging.

### Reflection and Limitations

This stage established a clear experience direction, but the functions were still expressed mainly in qualitative terms. Words such as “gentle,” “progressively,” and “completely dismiss” are not directly testable. They must later be translated into measurable timing, brightness, sound-pressure, state-transition, and fault-response requirements. The team must also establish whether the clock is expected to be off the dock before sleep and what should happen if it is already docked when the alarm sequence begins.

### Next Steps

1. Convert each user experience into measurable acceptance criteria.
2. Compare implementation options for display, audio, lighting, input, storage, dock detection, and power.
3. Define system behaviour for normal dismissal, snooze, restart after power loss, and peripheral failure.

---

## Entry 02: Feasibility Investigation and Design Trade-offs

**Activity date:** Unknown; retrospectively reconstructed on 21 July 2026  
**Entry type:** Retrospective reconstruction  
**Design stage:** Technical exploration  
**Participants:** [Insert name(s)]

### Objective

Develop an initial electronic system concept and investigate the main factors that could affect lighting comfort, audio quality, product size, and operating time.

### Initial Implementation Concept

The team proposed an ESP32-S3 development board as the control platform, together with an SD-card reader, an LCD module, a rotary input, an amplifier and loudspeaker, and an RGB light strip. At this stage, the list supported feasibility exploration only; it did not represent confirmed part numbers or verified electrical compatibility.

### Findings and Engineering Impact

| Topic | Investigation and analysis | Design impact | Source/evidence status |
| --- | --- | --- | --- |
| White-light quality | Early research considered an RGBW strip with a dedicated white channel as a potentially better option for bedside white light. | At the current prototype stage, either RGB or RGBW may be used according to material availability, provided that its electrical interface and supply requirements are compatible. No dedicated RGB-versus-RGBW comparison is planned. | `user-stated`; the final type depends on the material available for the prototype |
| Audio playback | Because the alarm content is based on nature sounds, the loudspeaker and amplifier need to provide clear, stable playback at a usable volume. | Enclosure optimisation and advanced acoustic work are not a current priority. Basic playback quality and usable volume will be checked after the materials arrive. | `user-stated`; physical testing has not yet been performed |
| Power and charging | The MCU, SD card, display, audio amplifier, and light strip may operate simultaneously during wake-up. Peak current, average energy use, and heat generation will affect the power architecture, energy-storage capacity, operating time, and charging time. | Establish a mode-based power budget and check worst-case peak load before selecting the power-management and dock-charging solution. | `inferred`; original research source not attached; calculation and physical measurement not yet performed |

### Interim Decisions

- Do not treat an RGB-versus-RGBW comparison as a prototype milestone; use an available and electrically compatible lighting module.
- Limit the current audio goal to clear and stable reproduction of nature sounds at a usable volume.
- Establish power budgets for standby, playback, gradual wake-up, maximum light-and-audio output, and charging before fixing the power-management architecture.

### Reflection and Limitations

The investigation clarified the basic relationships among lighting, audio, and power consumption. To avoid spending excessive time on secondary questions, the prototype will first determine whether each function can operate reliably. Further optimisation will be considered only if the test results show that it is necessary.

### Next Steps

1. Wait for the materials to arrive and confirm their physical models, interfaces, and supply requirements.
2. Test the basic functions of the display, audio, lighting, storage, microswitches, dock detection, and power subsystems.
3. Feed the test results into the circuit design being developed in parallel.

---

## Entry 03: Functional Scope Revision

**Activity date:** Unknown; retrospectively reconstructed on 21 July 2026  
**Entry type:** Retrospective reconstruction  
**Design stage:** Concept convergence  
**Participants:** [Insert name(s)]

### Objective

Reduce unnecessary product complexity, clarify the core experience to be tested by the prototype, and revise the display, audio content, and dock-charging requirements.

### Design-Change Record

The original record did not preserve the rationale for each discussion item. Rationales in the table below are engineering inferences based on the functional changes and still require confirmation by the team members involved.

| Decision ID | Previous concept | Revised concept | Proposed rationale (`inferred`; to be confirmed) | New constraint or risk |
| --- | --- | --- | --- | --- |
| D-01 | Original LCD module (exact type not recorded) | Replace it with a simpler segment LCD | The current interaction focuses on time, alarm status, and a limited set of indicators rather than a graphical interface. This reduces visual and software scope. | Displayable information is constrained by the segment layout. Exact display, driver, readability, and power use remain to be verified. |
| D-02 | Audio-library update permissions had not yet been defined | Store a fixed, preconfigured audio library on the SD card. Users may choose from the library, but the product interface will not support adding, deleting, or replacing files. | Reduces the scope of file management, format compatibility, and invalid-file handling, while making prototype testing more repeatable. | “Fixed” is a product-scope decision, not a physical limitation of an SD card. Maintenance access and authorised content updates remain to be defined. |
| D-03 | Dock mainly used to dismiss the alarm fully | Use the dock both as the required interaction for fully dismissing the alarm and as the charging point. | Combines the daily return-to-dock behaviour with energy replenishment, reducing the need for a separate charging action. | The charging method and electrical implementation must match the power-management hardware ultimately selected. |
| D-04 | Use a rotary control for local settings | Use microswitches for all local input operations. | Discrete buttons simplify the prototype input structure and give each operation an explicit trigger. | Button count, function mapping, and short-press/long-press behaviour must be consistent across the firmware and interface. |

### Interim Outcome

After scope convergence, the prototype is no longer intended to act as an open media player or provide a complex graphical interface. Its purpose is to test a controlled set of bedtime audio, gradual light-and-sound wake-up, dock-to-dismiss interaction, and charging behaviours. The prototype materials have been specified further in a separate Notion note, and the local input method has been changed from a rotary control to microswitches.

### Confirmed Scope Updates

- The prototype will not include a dedicated RGB-versus-RGBW comparison; an available and compatible lighting module will be used.
- All local inputs will use microswitches; the rotary control has been removed from the final prototype direction.
- Detailed materials and part numbers remain controlled by the project’s Notion material note; this journal keeps only a dated snapshot for the current stage rather than a separate purchasing list.

### Next Steps

1. Wait for the materials to arrive and complete physical identification.
2. Prepare subsystem test records while continuing the circuit design using the selected materials.

---

## Entry 04: Prototype Material Confirmation and Test Preparation

**Activity date:** Unknown; retrospectively reconstructed on 21 July 2026  
**Entry type:** Retrospective reconstruction  
**Design stage:** Material confirmation and test preparation  
**Participants:** [Insert name(s)]

### Objective

Record that the prototype materials have been planned in detail and shift the project focus to functional testing after delivery, with circuit design continuing in parallel.

### Material Record

The complete material and purchasing record is maintained in the Notion note [test — Prototype Material List](https://app.notion.com/p/test-a3ccf7d6e97983b7afd501ef2e84e181?source=copy_link). The following list is the material snapshot associated with this journal entry. Unless otherwise stated, all selections currently have `user-stated` status; an item can be updated to `confirmed-inspection` only after the delivered hardware has been checked.

#### Electrical Components

- ESP32-S3-WROOM-1-N8R2 module. This ordering code contains 8 MB Flash and 2 MB PSRAM, as confirmed by the [official Espressif datasheet](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf).
- Custom segment LCD; a 50963 segment LCD will be used as the prototype substitute. Its manufacturer, full model suffix, and pin documentation have not yet been recorded.
- SD3078 real-time clock module.
- BQ25628E power-path charging solution; a BQ24133-based solution will be used temporarily during prototyping.
- 3.3 V buck-boost converter; exact part number not yet recorded.
- Qi wireless-charging receiver and transmitter modules; exact models not yet recorded.
- Lithium-battery PCM protection board; exact model and protection thresholds not yet recorded.
- 3000 mAh, 3.7 V, 18650 lithium-ion cell; manufacturer and exact cell model not yet recorded.
- 16 GB SD card.
- 6 × 6 × 5 mm switch, currently referred to by the team as a microswitch; the exact switch type will be confirmed from the delivered part.
- SS12D10G5 switch; manufacturer and exact switch type require confirmation from the physical part or datasheet.
- microSD-card reader.
- NS4168 digital-audio amplifier module.
- 50 mm, 4 Ω, 3 W full-range loudspeaker.
- Side-emitting LED; exact model and quantity not yet recorded.
- PWM LED driver; exact model not yet recorded.
- Hall-effect sensor; exact model not yet recorded.

#### Other Materials

- PMMA light-guide plate.
- Light-diffuser film.
- Backlight reflector film.
- Magnet.

Prices and quantities have not yet been entered and are not inferred in this journal. After delivery, the physical labels, revisions, interfaces, and manufacturer documentation should be checked against this record, and the exact items used should be identified in every test record.

The BQ25628E and BQ24133 must be treated as different charging implementations used as a temporary prototype substitution, not as directly compatible replacement parts. According to the official TI documentation, the [BQ25628E](https://www.ti.com/lit/ds/symlink/bq25628e.pdf) is an I²C-controlled single-cell charger with integrated NVDC power-path management, whereas the [BQ24133](https://www.ti.com/lit/ds/symlink/bq24133.pdf) is a stand-alone charger for one to three cells with a different configuration and power-path implementation. The voltage, current, temperature-sensing, and protection relationships among the cell, PCM board, Qi receiver, and charger must be checked individually before power is applied.

### Current Development Focus

The project is currently waiting for the materials to arrive. Testing will begin with basic checks of individual modules and will then progress to interactions between subsystems. Each test should record the component model, connection method, firmware version, expected result, actual result, and any issue observed.

Circuit design and hardware testing will proceed in parallel. Initial power, interface, and connection decisions will be based on the selected components’ manufacturer documentation and will be revised using evidence from the physical tests. This prevents the circuit design from remaining dependent on assumptions and makes discrepancies between the ordered materials and the expected hardware visible early.

### Use of AI Assistance

AI will support research organisation, circuit and code review, test documentation, and design-change tracking. AI output is not final verification evidence; component parameters must be checked against manufacturer documentation and physical test results.

### Current Conclusion

Prototype material planning is complete, and the project is now awaiting delivery and preparing for testing. Physical testing has not yet begun, while circuit design is progressing in parallel. Test results will be used to confirm or revise circuit connections and the subsequent firmware implementation.

The current PlatformIO project still targets `esp32-s3-devkitc-1`, whereas the material list specifies an ESP32-S3-WROOM-1-N8R2 module. The development-board target can continue to support early firmware testing, but it does not replace the power, boot, programming, antenna-clearance, and peripheral-support design required when the module is integrated into a custom circuit.

---

## 工程阶段说明 / Engineering Stage Note

| 项目 / Item | 当前判断 / Current assessment |
| --- | --- |
| 产品画像 / Product profile | 室内床头使用的可重复原型；整体采用标准强度流程，充电与储能子系统需要加强审查 / Reusable indoor bedside prototype; standard workflow overall, with heightened review for charging and energy storage |
| 需求置信度 / Requirement confidence | 当前信息足以开始探索性模块测试，但尚不足以发布最终产品设计 / Current information is sufficient to begin exploratory module testing, but not to release a final product design |
| 电路信息门 / Circuit information gate | 面向生产的连接设计为 `fail`；当前资料仅足以支持带明确假设的概念与可逆探索性原型 / `fail` for production-intent connectivity; current information supports only explicitly assumed concepts and reversible feasibility prototypes |
| 已获得证据 / Evidence obtained | 已检查 PlatformIO 配置与当前固件框架；功能变更已经记录；详细材料由 Notion 笔记集中维护 / PlatformIO configuration and the current firmware scaffold were inspected; functional changes were recorded; detailed materials are maintained in the Notion note |
| 未执行事项 / Not run | 到货核对、单模块功能测试、模块集成测试及整机测试 / Incoming inspection, individual module tests, subsystem integration tests, and complete-system tests |
| 下一项最小行动 / Next smallest action | 材料到货后完成实物核对并开始分模块测试，同时依据实物资料继续推进电路设计 / After delivery, identify the physical items and begin module-by-module testing while continuing circuit design from the verified hardware information |

## 格式依据 / Basis for This Format

工程设计日志没有全球统一的强制模板；不同机构的要求会有所差异。本文件采用多项权威工程教育指南中一致的原则：及时或明确标注为回溯记录、按日期形成可理解的设计轨迹、为每条记录写明目标与完成的工作、保留资料来源和正负结果、记录决定及其理由，并在每轮原型后反思和规划验证。

There is no single mandatory global template for an engineering design journal. This document follows the recurring principles across authoritative engineering-education guidance: create contemporaneous records or label reconstructions honestly; maintain a dated and comprehensible design trail; state the objective and work completed; preserve sources and both favourable and unfavourable results; record decisions with rationale; and reflect and plan verification after each iteration.

- [MIT 2.009 — Design Notebook](https://2009.mit.edu/design-notebook/)
- [University of Illinois ECE 445 — Lab Notebook](https://courses.grainger.illinois.edu/ece445zjui/guidelines/lab-notebook.asp)
- [University of Georgia — Engineering Design Notebook Guidelines](https://www.cmbe.engr.uga.edu/bche4920/Eng%20Design%20Notebook%20Guidelines.pdf)
- [Georgia Tech / NSF AMP-IT-UP — The Engineering Design Log](https://ampitup.gatech.edu/sites/default/files/publications/engineering_design_log_final_20161.pdf)
- [NASA/JPL — Engineering Design Process](https://www.jpl.nasa.gov/edu/resources/image/engineering-design-process-flow-chart/)

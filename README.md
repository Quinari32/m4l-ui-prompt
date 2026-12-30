# M4L UI Prompt

**Native-style device design for Ableton Live** · **Max for Live 设备界面设计指南**

[English prompt](#english-prompt) · [中文提示词](#中文提示词) · [References / 参考资料](#references)

Describe the device and the deliverable, then append **one** of the prompts below. Both cover the same design decisions and checks. No installation or external files are required to use the prompt.

先写清设备功能和交付形式，再复制下方任一语言的提示词，粘贴到功能描述末尾。两版内容相同，使用提示词无需安装扩展或提供参考工程。

> **Example brief** · Build a working stereo delay and deliver the `.amxd` file. Let each channel switch independently between milliseconds and note divisions. Keep Feedback and Mix in place.
>
> **需求示例** · 制作一个能运行的立体声延迟器，交付 `.amxd` 文件。左右声道可以分别在毫秒和音符时值之间切换。切换时，Feedback 和 Mix 保持原位。

> **Example check** · Switch only the left channel to note divisions and back. The right channel must keep its value and unit. Feedback and Mix must stay put and follow their automation.
>
> **验收示例** · 只把左声道切到音符时值，再切回毫秒。右声道的数值和单位保持不变。Feedback 和 Mix 的位置固定，参数值仍跟随各自的自动化。

## English prompt

```text
Design the Max for Live device described above to feel at home in Ableton
Live's Device View. Use short English labels unless the brief specifies
another language. Preserve the requested behavior and parameter ranges.
Match the brief's deliverable. For a design only, specify the panel width,
control positions and visible states. For a working device, implement the
interface and verify it in the host when possible.

1. Start with the musician's task
- Identify the action used most often and the feedback needed to judge it.
  Place them together. Keep occasional setup controls out of that path.
- Compare two layout sketches. Choose the one that makes the main action
  easiest to find and operate at actual size. If a graph is central to the
  task, give it the largest continuous area and group its controls nearby.
- Keep mode switches and shared controls fixed. When a mode changes, replace
  only the controls specific to that mode. Reserve room for the widest
  combination of value and unit.

2. Fit the device chain
- Fit the embedded panel within 169 px of height at 100% Live zoom.
  Compare its width with a built-in device of similar complexity.
  Avoid empty columns and unnecessary horizontal scrolling.
- In Max, add visible objects to Presentation and enable Open in Presentation
  on the device patcher. Keep patch wiring separate from the panel layout.
- Start with 3 px gaps between groups, 3–5 px inner padding, 1 px borders
  and 14–16 px button heights. Treat these as adjustable design choices.
  Enlarge controls when a label clips or a target is hard to hit.
- Use whole pixels for Presentation rectangles. Align label baselines, column
  edges and shared dividers. Match heights within a row of similar controls.
  Give a button group one outer frame with subtly rounded corners.
  Draw each divider between adjacent buttons only once.
- Use a flat background, compact panels and a distinct display area for
  graphs or meters. Avoid shadows, gradients and decorative badges. Live
  already displays the device name in its title bar.

3. Follow the active Live theme
- Keep the dynamic colors of native live.* controls. For custom graphics,
  read the theme colors at initialization and refresh them before redrawing
  on a theme change. With live.colors, query the colors again when its
  right outlet sends a bang.
- For custom controls, try a filled accent for the selected mode, an outline
  for a toggle that's on, and a second accent for values or traces. Orange
  and cyan are examples in a dark theme. Let the theme determine the hues.
- Pair color with a readable cue such as a check mark, a pointer or a text
  label. Distinguish available, selected, disabled and pressed states.
  Place errors beside the control that can resolve them.

4. Make controls readable and predictable
- Prefer Ableton Sans when available. For compact labels, try 9–11 pt in
  the Max Inspector and adjust for legibility in Live. Use consistent music
  terms. Show units when needed. Put longer explanations in Info View.
- Match the height and text alignment of menus, number fields and buttons.
  Keep menu arrows clear of the longest option. On a dial, align the value,
  indicator and ticks at both ends and at intermediate steps.
- For continuous parameters, follow Live's conventions for fine adjustment
  and reset where supported. When a momentary button is released, return
  it to its resting appearance.
  Keep Live shortcuts available outside active text editing.
- Give automatable parameters meaningful names. Keep the displayed value
  synchronized with dragging, automation, undo and Set recall.

5. Verify and refine
- If the device and Live are available, use a separate test Set.
  Check a light and a dark theme, 100% zoom and a second zoom level.
  Inspect the longest labels, extreme values, disabled states and every
  mode change. Look for clipped units, double borders and moving controls.
- Try the main action, fine adjustment, reset and undo where applicable.
  For parameters that support automation, play back an automation curve.
  To check stored values, save, close and reopen the test Set.
  Feed a steady signal then silence to audio meters. For MIDI monitors,
  play notes and release them. Check for flicker or stuck indicators.
  Correct issues and repeat the affected checks.
- Report what was tested and what remains unverified. Include a cropped
  device screenshot if available. Label mockups and offline previews
  explicitly. Only claim a Live test when it ran in Live.
```

## 中文提示词

```text
请为上文描述的 Max for Live 设备设计界面，让它自然融入 Ableton Live 的设备链。
除非需求另有说明，设备使用简短的英文标签。保留指定的功能和参数范围。
按需求交付。只需设计稿时，标明面板宽度、控件位置和各状态的外观。
需要可运行设备时，完成界面实现，并在条件允许时用 Live 验证。

1. 从演奏和制作时的操作出发
- 找出最常用的操作，以及用户判断操作结果时需要看到的信息，把两者放在一起。
  不常用的设置放在次要位置。
- 比较两种布局草图，按实际尺寸判断哪种更容易找到并操作主要控件。
  如果图形是操作核心，给它最大的连续显示区域，把相关控件集中在旁边。
- 模式开关和共用控件保持原位。切换时，只替换当前模式专属的控件。
  按最宽的数值和单位组合预留空间。

2. 适应设备链
- 按 Live 缩放 100% 时 Device View 的 169 px 内容高度设计嵌入式主面板。
  参照复杂度相近的内置设备确定宽度，避免空列和多余的横向滚动。
- 在 Max 中把可见对象加入 Presentation，并为设备补丁启用 Open in Presentation。
  将补丁的布线布局和用户操作的面板布局分开。
- 可从 3 px 的分区间隙、3–5 px 的内边距、1 px 的边框和 14–16 px 的按钮高度开始。
  这些尺寸可调。文字放不下或难以点中时，优先扩大控件。
- Presentation Rectangle 的位置和尺寸使用整数像素。对齐文字基线、列边界和
  相邻分区的接缝。同排同类控件等高。成组按钮共用外框，只在外角使用小圆角。
  相邻按钮之间只画一条分隔线。
- 使用平整的底板和紧凑的分区，给图形和电平表独立的显示区域。
  避免阴影、渐变和装饰性徽章。Live 标题栏已经显示设备名称。

3. 跟随 Live 当前主题
- 保留原生 live.* 控件的动态颜色。自绘界面在初始化时获取主题颜色，
  主题变化时重新取色再重绘。使用 live.colors 时，收到右侧出口的 bang 消息后，
  重新查询所需的颜色。
- 自绘控件可用实心高亮表示当前模式，用描边表示开关已开启，另一种强调色用于
  参数值或图形轨迹。深色主题下可参考橙色和青蓝色，实际色相跟随主题。
- 用勾选标记、指针或文字辅助颜色表达状态。区分可用、选中、禁用和按下。
  报错紧邻能解决问题的控件。

4. 让控件易读、操作可预期
- 优先使用 Ableton Sans。紧凑标签可在 Max Inspector 中先设为 9–11 pt，
  再按 Live 中的可读性调整。
  同一概念使用统一的音乐术语。数值含义容易混淆时保留单位。长说明放入 Info View。
- 统一菜单、数值框和按钮的高度与文字对齐方式。下拉箭头与最长选项之间留出间距。
  旋钮的最小值、最大值和中间档位都要核对数值、指针与刻度是否对应。
- 连续参数在支持时沿用 Live 的微调和复位手势。瞬时按钮松手后恢复原来的外观。
  除文字编辑期间外，保留 Live 的键盘快捷键。
- 为可自动化的参数设置易懂的名称。拖拽、播放自动化、撤销和重开 Set 后，
  面板读数都要与实际参数一致。

5. 检查并迭代
- 有可运行设备和 Live 环境时，用独立测试 Set 验收。检查浅色和深色主题、
  100% 和另一档缩放。逐一查看最长标签、极值、禁用状态和各模式切换。
  检查单位截断、双重边框和控件位移。
- 实测主要操作以及适用的微调、复位和撤销。对支持自动化的参数播放自动化曲线。
  验证参数保存时，保存、关闭并重新打开测试 Set，核对参数值。
  测试音频电平表时先输入稳定信号，再切到静音。测试 MIDI 监视器时按键再松开。
  检查画面闪烁或指示灯卡住的问题，修正后复测。
- 说明实际测试了什么、哪些仍待验证。条件允许时附一张仅包含设备的截图。
  明确标注设计稿或离线预览。仅将实际在 Live 中测试过的项目标为“已在 Live 中验证”。
```

## References

Independent design guidance. The 169 px panel height comes from Cycling ’74. Spacing, button sizes and accent treatments are suggested starting points.

这是一份独立设计指南。169 px 的面板高度依据 Cycling ’74 文档。间距、按钮尺寸和高亮方式属于设计建议。

- [Cycling ’74 · User Interfaces in Max for Live](https://docs.cycling74.com/userguide/m4l/live_userinterfaces/)
- [Cycling ’74 · live.colors](https://docs.cycling74.com/reference/live.colors/)
- [Cycling ’74 · live.text](https://docs.cycling74.com/reference/live.text/) · [live.dial](https://docs.cycling74.com/reference/live.dial/)
- [Ableton · Max for Live Production Guidelines](https://github.com/Ableton/maxdevtools/blob/main/m4l-production-guidelines/m4l-production-guidelines.md)

## Contributors

- **Codex** — Writing, translation and technical review.
- **Anonymous contributor** — Design direction and editorial feedback.

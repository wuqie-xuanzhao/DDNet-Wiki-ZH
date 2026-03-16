# Mapping/zh

*来源: DDNet Wiki*
*原始标题: Mapping/zh*

---

**地图制作**是指构建与创建[地图](https://ddnet.org/releases/)的过程，这些地图构成了DDNet（及其他模式）游戏玩法的基础。只要有意愿和创造力，任何人都可以创作地图。

通过地图制作功能，用户还可以添加自定义设计、音效及美学风格，同样适用于实体背景、主界面主题等场景。

DDNet允许玩家在[DDNet Discord服务器](https://ddnet.org/discord)提交自制race地图，相关规则与指南也可在此查阅。

玩家可以通过点击主界面中的“编辑器”按钮来访问地图编辑器界面。

在任何游戏界面里，按{{key press|ctrl|shift|E}}也会直接进入地图编辑器。

## 编辑器界面概述
{{Todo|使用新版编辑器的界面效果更新界面板块的图文说明}}

[800x800px](File:Version_18.png)

编辑器界面中的按钮分别有以下功能：

## = [1] File（文件） =

[File下拉菜单内容](right|thumb|)(File:Editor file.png)

打开下拉菜单以创建、加载和保存地图文件。

- New（新建）{{key press|ctrl|N}}：新地图文件。
- Load（加载）{{key press|ctrl|I}}：加载地图文件。
- Load Current Map（加载当前地图）{{key press|ctrl|alt|I}}：加载当前地图，前提是玩家正在游戏中或正在查看回放。
- Append（附加）{{key press|ctrl|A}}：将所选地图文件的所有设计元素添加到当前地图中。
- Save（保存）{{key press|ctrl|S}}：以当前名称保存地图。
- Save As（另存为）{{key press|ctrl|shift|S}}：将当前地图以新文件名保存，并在该新文件下进行编辑。
- Save Copy {{key press|ctrl|shift|alt|S}}：将当前地图另存为新文件（若文件名已存在则将编辑对象切换至相同名称的现有文件），并继续编辑原始文件。
- Exit（退出）{{key press|ctrl|shift|E}}：退出编辑器界面。

## = [2] Tools（工具） =

打开工具下拉菜单

*删除未使用的导入：从地图中删除已导入但未使用的文件。
*放置边框：使用选定层的引索为2的贴图向当前层添加两层宽的边框。
*转到XY：将视图移动到地图的特定坐标。单击此按钮可在其下拉菜单中设置坐标，然后单击“Go”按钮可将视图中心移动到该坐标。
*添加tileart：生成tileart。

## = [3] Settings（设置） =

打开设置下拉菜单

- 实体层（Entities）：选择当前地图需要使用的实体层类别。应用于不同游戏模式的地图，在编辑器中选择的实体层类别也应该不同。
- 笔刷覆盖色（Brush coloring）：预览当前笔刷所选贴图图块设置的颜色，关闭后笔刷将显示原始颜色，但不会影响已放置的贴图图块设置的颜色。
- 允许未使用图块（Allow unused）：允许在地图中放置未被使用的图块，此功能在新一代地图中不常用。
- 显示信息（Show info）：预览实体或贴图的详细信息，包括但不限于实体或贴图的ID、贴图动画以及贴图的翻转信息。
- 对齐四边形（Align quads）：将当前选中的四边形吸附到其他四边形的锚点或顶点。
- 显示四边形边界（Show quads bounds）：在移动四边形时显示粉色的边框，表示包裹四边形的最小矩形。
- 自动重载地图（Auto map reload）：在本地服务器保存地图时自动热重载。仅在本地服务器且获取权限时有效。
- 按贴图图块选择图层（Select layers by tile）：使用 {{key press|ctrl|right click}} 选择所选贴图图块所属的图层。
- 渲染实体（Show ingame entities）：将武器、爱心、旗帜等显示为游戏内实体，就像你在游戏中一样。

## = [4] File name（文件名称） =

显示当前正在编辑的地图文件名称以及文件的保存路径。

## =[5] Editor state info（编辑器状态信息） =

显示当前地图编辑器的属性状态。

*X, Y：表示地图编辑器中鼠标指针所在的位置，(0, 0) 为左上角。
*Z：表示当前的缩放大小，首次加载时默认为200。 
*A：表示当前地图动画的播放速度，默认为1。
*G：表示当前地图的辅助网格线的大小，默认值为1。
*22:50：本地时间。

## = [6] 帮助 =

打开本页面。 {{Key press|F1}}

## = [7] 退出 =

退出编辑器界面。 {{Key press|ctrl|Shift|E}}

## = [8] 图层、图像、声音管理 =

在此区域，你可以管理包括实体图层在内的不同图层组。通过这三个按钮页面，你可以将图片和声音资源添加到地图中。图层管理区域负责管理地图的图层组和图层，以及调用地图素材、图片素材和声音素材。你也可以使用 {{Key press|Left}} 或 {{Key press|Right}} 切换管理界面。

## == Layers ==

- Layers (left click) {{Key press|Right}}: Switch to Image management
- Layers (right click) {{Key press|Left}}: Switch to Sound management
- Click "Add group" at the bottom to add a new group.
- Right-click a group to set the parameters of that group
- Right-click a layer to set the parameters of that layer
{{Todo|Explain right click menu in group and layer with images.}}

You can create and select your own [rules](automapping)(ddnet:Automapper).

## == Images ==

- Images (left click) {{Key press|Right}}: Switch to Sound management
- Images (right click) {{Key press|Left}}: Switch to Layer management
- Click the Add button to add image clips from the default clip folder to the map file.
- Embedded area means the clips of this series have been embedded in the map file, when downloading the map, this kind of file will be included in the map file volume.
- External area means that the material of this series is located outside the map, it is the default material in the game, when downloading the map, this kind of file will not be counted in the map file volume. When the map needs to call the image material of this area, it will directly call the file with the same name from the player's local default material library.
** Regardless of the location of the clip, when the clip file is white or red (selected), it means the clip is being used by the map; when the clip file is blue or purple (selected), it means the clip is not yet used by the map.
- Left-click on a file that has been added to preview the image in the right workspace, and right-click on the file to perform the following actions.
** Read: Overwrite the clip by calling a file with the same name directly from the default clip library.
** Replace: select a clip file to overwrite the clip.
** Remove: removes the clip file.
** When right-clicking on a file in the External area, an additional Embed option will appear to move the file into the Embedded area.

## == Sounds ==

- Sounds (left click) {{Key press|Right}}: Switch to Layer management
- Sounds (right click) {{Key press|Left}}: Switch to Image management
- Click the Add button to add sound clips from the default clip folder to the map file. Currently DDNet game editor only accepts opus format audio files.
- Right-click on a file to perform the following actions.
** Read: Overwrite a clip by calling a file with the same name directly from the default clip library.
** Replace: select a clip file to overwrite the clip.
** Remove: Remove the clip file.

## = [9] Display functions =

Changes how the map is displayed.

- HD (Show High Details) {{Key press|ctrl|H}}: preview the appearance of the current map in high quality mode.
- ▶ (Show animation) {{Key press|ctrl|M}}: previews the animation effect set by the current map.
- Proof (Show field of view boundary) {{Key press|ctrl|P}}: previews the maximum field of view of the player in the default zoom level.
** blue circle: indicates the player's actual position
** the red box line and green box line indicate the maximum range that can be observed at different resolutions
** the white box line indicates the maximum range that can be observed with dynamic view turned on.
- Zoom: preview what the player sees in the actual game.
- Grid {{Key press|ctrl|G}}: turns on grid lines.

## = [10] Context dependent actions =

Additional buttons that will change depending on the selected layer.

## == On all layers ==

When any layer is selected, the following buttons appear:

- Refocus {{Key press|home}}: immediately focuses the view to the upper left corner of the map.
- Destructive mode {{Key press|ctrl|D}}: When Destructive mode is enabled, the area the brush passes over will be completely covered and the texture of this area will be replaced; when Destructive mode is disabled, the area the brush passes over will only be filled with the location that is not filled with the texture.

## == On specific layers ==
- When Switch layer is selected: **Switch** {{Key press|ctrl|T}}: Set the number of the next placed switch layer entity. In the drop-down menu: Number is used to set the number, Delay is used to set the number of additional information, and F (shortcut: {{Key press|ctrl|F}}) is used to automatically set the unused number.
- When Speedup layer is selected: **Speedup** {{Key press|ctrl|T}}: Set the parameters for the next placement of the speedup entity. In the drop-down menu, Force is used to set how much speed the belt can provide, Max Speed is used to set the maximum speed you can have at the belt, and Angle is used to set the direction of the belt.
- When the Tele layer is selected: **Tele** {{Key press|ctrl|T}}: Sets the number of the next entity to be placed in the transmission area. The drop-down menu: Number is used to set the number, and F (shortcut: {{Key press|ctrl|F}}) is used to automatically set the unused number.
- When Tune layer is selected: **Tune** {{Key press|ctrl|T}}: Set the number of the next placed adjustment zone entity. In its drop-down menu, Zone is used to set the number.
- When the Quads layer is selected: **Add Quad** {{Key press|ctrl|Q}}: Adds a picture set by the current layer to the workspace. If no picture is set for that layer, a plain white square of 2*2 grid size is added by default.
- When the Sounds layer is selected. **Add Sound** {{Key press|ctrl|Q}}: Adds a sound set by the current layer to the workspace.

## = [11] Zoom =
Field of view adjustment functionality.

Expanding or scaling the field of view by clicking buttons or pressing shortcut keys has no maximum and minimum scale value, and the scale value can even reach negative values. When the scale value is negative, the map as a whole is upside down.
- - (Zoom out) {{Key press|numpad-}}: expands the field of view of the operation area by 50 points of scale value each time.
** Scrolling the mouse wheel down also expands the field of view by 20 scale points per scroll, expanding the field of view in this way up to a maximum of 2000 scale points.
- Zoom {{Key press|numpad*}}: restores the field of view to the default scale value.
- + (Zoom in) {{Key press|numpad+}}: reduces the field of view of the operation area by 50 points of scale value at a time.
** Roll the mouse wheel upward to also reduce the field of view by 20 scale points per scroll frame, and reduce the field of view in this way up to 10 scale points.

## = [12] Undo/Redo =
Undos or redos your actions. Also check [history](#%5B17%5D_History).

- ← (Undo) {{key press|ctrl|z}}: Undo last action.
- → (Redo) {{key press|ctrl|y}}: Redo last action.

## = [13] Brush functionality =
- ↔ (Horizontal flip) {{key press|N}}: flips the contents of the brush horizontally.
- ↓ (Vertical flip) {{key press|M}}: flips the contents of the brush vertically.
- ← (Counterclockwise rotation) {{key press|R}}: rotates the contents of the brush counterclockwise at an angle.
- 90° (Rotation angle): the angle at which the content in the brush is turned each time it is rotated, which can be modified by holding down this button and sliding the mouse left and right, holding down {{key press|Shift}} during the modification process for more precise modification.
** When a tile layer is selected, you can only choose from 90°, 180° and 270° angles.
- → (Clockwise rotation) {{key press|T}}: rotates the content in the brush clockwise at a certain angle.

## = [14] Color picker =

Temporarily saves colors, which can be accessed later.

- Color pipette {{key press|ctrl|shift|C}}: Picks a color from the screen by clicking on it and saves it to the color picker.
- Color picker: Click to edit the color.
** Copy color to clipboard {{key press|shift|right click}}
** Paste color from clipboard {{key press|shift|left click}}

## = [15] Mapping area =
Workspace, where all the components needed for the map are placed.

{{Todo|Explain in more detail.}}

## = [16] Hint area =
When the mouse hovers over a button, the hint area will appear with the function of the button and a keyboard shortcut for the button function.

## = [17] History =
Opens a resizable window that displays previous actions. Also check [undo/redo](#%5B12%5D_Undo/Redo).

- Editor: Displays changes made in the [area](mapping)(#%5B15%5D_Mapping_area).
- Envelope: Displays changes made in the [envelope](#%5B19%5D_Envelopes) window.
- Settings: Displays changes to the [settings](server)(#%5B18%5D_Server_settings).

Clicking on an action in the list will undo all actions above it.

## = [18] Server settings =
Opens a resizable window that can be used to change server and map behavior.

[The resizable window along with examples.](right|thumb|)(File:Server settings.png)

The text field accepts both [settings](map)(https://wiki.ddnet.org/wiki/Settings_and_Commands#Map_Settings) and [tunings](/https://wiki.ddnet.org/wiki/Settings_and_Commands#Tunings), which will for example set the map to a solo one, or invert the gravity in an area with a specific tune. Settings and their values will be highlighted the text field and their meanings revealed in the [area](hint)(#%5B16%5D_Hint_area). Current settings will be shown in a list below the text field. Comments can also be added at the end of a command or as a separate line using the # symbol.

## = [19] Envelopes =

[Example animation of a basic color change](right|thumb|)(File:The envelope editor.png)

Opens a resizable window that can be used to animate various things in your map.

{{Todo|Explain how to use the env. editor}}

[The animation ingame](right|thumb|)(File:Envelope example.gif)

To make an envelope, click on either the Pos+, Color+ or Sound+ buttons. On any envelope, going from left to right, you have:

- Envelope selection - Click either the - or + symbols to go back and forth. The left value shows you which envelope you're on and the right value shows you how many envelopes there are in total.
** The field is green or red, depending on if the envelope is in use or not.
- Name field - Use this to give a name to your envelope for better organization.
** The name is optional, and can be left blank.
- Envelope values - These values change depending on the envelope type (position, color, sound)
- Sync - Optionally synchronize this envelope to the server time, instead of the client time.
- Zoom - Zooms out the envelope editor. Holding {{key press|Shift}} zooms out vertically.
** You can also use the scroll wheel to zoom, or simply click the middle magnifying glass to automatically fit the entire curve in the editor.
- Envelope repositioning - Use either button to move the envelope in the list of envelopes, as seen in the envelope selection.
- X - Delete the current envelope
- Pos+ - Will create a position envelope
** Position envelopes have 3 values: The X-axis (X), the Y-axis (Y) and the rotation (R).
** Position envelopes can only be applied to quads, by right clicking their pivot, the green square, and selecting a Pos. Env.
- Color+ - Will create a color envelope
** Color envelopes have 4 values: Red (R), green (G), blue (B) and opacity or alpha (A).
** Color envelopes can be applied to tile layers and quads, but not quad layers. Either right click a tile layer in the [section](layer)(#%5B8%5D_Layers/Images/Sounds_management) or the pivot of a quad.
** By right clicking a point in the editor, you're able to use a color picker, instead of manually editing the individual values.
- Sound+ - Will create a sound envelope
** Sound envelopes have only one value: Volume (V)
** Sound envelopes can only be applied to individual sounds and not the layer, similar to quads.
- Undo/redo - Will undo or redo the last change in the envelope editor. Also see [history](#%5B17%5D_History)

##  The Basics of Mapping 

Moving around in the editor can be done with either {{key press|w}}{{key press|a}}{{key press|s}}{{key press|d}} or {{key press|middle click}}. Maps typically consist of quads and tiles, which separate into game tiles and visual tiles.

Explanations of the game tiles can be seen on [this site](https://ddnet.org/explain). As their names imply, game tiles are what your tee interacts with, while visual tiles serve as decoration, or as a way to mark game tiles in design.

To place tiles, first select a tile layer from the [section](layer)(#%5B8%5D_Layers/Images/Sounds_management) and hold down {{key press|space}} Pick a tile to place by {{key press|left clicking}} it and making a brush. Place tiles by releasing {{key press|space}} and holding down {{key press|left click}} and moving your mouse. Brushes can be cleared with {{key press|right click}}.

Quads can be placed on the map by selecting a quad layer, then clicking on Add quad at [top](the)(#%5B10%5D_Context_dependent_actions). Quads can be changed in multiple ways.

- Resizing the quad is done by holding down {{key press|left click}} on one of the red dots at the corners and dragging them around

- Recoloring the quad is done either trough color envelopes or trough {{key press|right clicking}} the red dots at the corners and using the color picker

- Moving the quad is done by holding down {{key press|left click}} on the green dot at the middle of the quad and dragging it around
** Holding {{key press|shift}} while doing so will move around the pivot point of the quad, which is useful for:

- Rotating the quad, which is done either trough position envelopes or by tapping {{key press|r}} after clicking the green pivot once.

Generally, quads should only be used when using tiles isn't viable, since quads are worse on performance and the map's file size than normal tiles. For example: the map background, the logo and credits of the map or decorations that can't be made with tiles.

See [Server](LAN)(LAN Server) or [Trashmap](Trashmap) for info about hosting and testing your map in game.

{{Todo|Explain in detail what is marked "to be explained in detail" above. Full explanation of the features in the editor. Discuss the similarities and differences between modern maps and traditional and classical maps, or discuss their backstories.

Write a short tutorial on mapping.}}

##  External Resources 

- [Mapping ABC](https://forum.ddnet.org/viewtopic.php?f=35&t=2419) by Index
- [Link list](https://forum.ddnet.org/viewtopic.php?f=16&t=2420) including lots of mapping resources by Index
- [DDRaceNetwork - How to Use the Map Editor](https://www.youtube.com/watch?v=t0ljtNtiijU) by Nick Joy
- [Teeworlds - How to map a DDRACE map. - Part 1](https://www.youtube.com/watch?v=UXZnF17TgEQ) by Aoe
- [Teeworlds - How to map a DDRACE map. - Part 2](https://www.youtube.com/watch?v=tKuv4nn3nIo) by Aoe
- [Maps Envelope Tutorial](https://www.teeworlds.com/forum/viewtopic.php?id=11094) by 2gethR